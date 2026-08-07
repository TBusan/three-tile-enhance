# 选型结论与技术路线：three-tile 加载自定义 mesh 与多坐标系矢量数据

> 本文是对比系列的第 4 篇，独立沉淀面向实际业务场景的**选型结论**与**坐标系接入技术路线**，不改动前 3 篇。
> 库级源码分析见 [three-tile.md](./three-tile.md) 与 [geo-three.md](./geo-three.md)，二者对比矩阵见 [geo-three-vs-three-tile.md](./geo-three-vs-three-tile.md)。
> 文中所引 `文件路径:行号` 均指向本仓库源码。

## 1. 结论摘要

- **选型结论**：`three-tile`（而非 `geo-three`）。
- **技术路线**：底图保持第三方 **3857 / 4326 XYZ 瓦片原生加载**；矢量数据（如 CGCS2000 中央经线 117°E，数十万个点）在**加载时一次性 CPU 批量坐标变换（bake）到 3857** 再送入渲染管线。
- **不做的事**：不把底图转换到 CGCS2000、不用 GPU 顶点着色器逐帧变换、不依赖"整 mesh 一次矩阵变换"。

一句话：**让数据去迁就底图的坐标系，用一次 CPU 变换解决，而不是让底图迁就数据、更不是每帧在 GPU 上重复变换。**

## 2. 需求清单与逐条选型依据

| # | 需求 | three-tile 如何满足 | 源码依据 |
|---|------|--------------------|----------|
| 1 | 加载各种自定义 mesh | 地图本体是 `TileMap extends Object3D`，场景里任何 three.js 对象（Mesh / Points / InstancedMesh / Group）都可直接 `scene.add` 或 `map.add` 叠加，矢量只是众多插件之一 | 演示 `demo/src/main.ts:106-108` 直接 `viewer.scene.add(map)` |
| 2 | 不同坐标系矢量数据**直接加入，无需转经纬度** | 全地图**只有一个** `map.projection`（`IProjection`），它同时决定**瓦片网格**与**矢量落点**（`geo2map` 底层即 `projection.project`）；矢量数据只需一次性换算到该投影的输入纬度/经度即可，换算只发生一次 | `map/TileMap.ts:116-118`（projection 入口）、`map/TileMap.ts:366-369`（geo2map）、`map/projection/IProjection.ts:13-26` |
| 3 | 无 z-fight 抖动 | `BaseViewer` 默认 `logarithmicDepthBuffer = true`；`TileMapControls` 随距离动态收紧 near/far，深缓冲精度不再被"地球级近远裁剪面"稀释 | `plugin/src/GLViewer/BaseViewer.ts:78`、`BaseViewer.ts:129-141`、`plugin/src/GLViewer/TileMapControls.ts:83-84` |
| 4 | 鼠标拾取 | 地图自带 `getLocalInfoFromScreen / World / Geo`（射线命中瓦片，返回经纬度+高度）；自定义 mesh 经 bake 后就是普通 three.js 几何，`THREE.Raycaster` 直接可用。**对照**：geo-three 的 `MapView.raycast` 直接 `return false` | `map/TileMap.ts:434-436`、`map/util.ts:56-59`；`geo-three/source/MapView.ts:283-286` |
| 5 | 顶视图 / 左视图 / 正视图 | 地图本地坐标系 `up=(0,0,1)`，相机可任意摆位；`viewer.flyTo` 飞行到位 + `TileMapControls` 提供 MAP/ORBIT 两种交互模式 | `map/TileMap.ts:234`、`plugin/src/GLViewer/TileMapControls.ts:25-40`、演示 `demo/src/gui/camera.ts:16` |

> 第 2 条是选型的分水岭：geo-three 的世界坐标写死为 EPSG:900913，矢量数据没有"不进经纬度就加入"的通道，且其拾取、事件、并发均为弱项（详见 [geo-three-vs-three-tile.md](./geo-three-vs-three-tile.md) 的对比表）。

## 3. 坐标系接入的核心决策

### 3.1 路线 A：把整图定义成自定义 CRS（"零转换"路线）

理论依据是投影抽象：`IProjection` 只暴露 `project / unProject / getProjBoundsFromXYZ ...` 等接口，原则上可以把整个地图放进任意 CRS，该 CRS 内的矢量数据即可原样加入。

但核对源码后发现，three-tile **当前版本并不支持开箱自定义整图 CRS**，存在三处硬限制：

1. **类型与工厂只认 3857 / 4326**
   `ProjectionType = "3857" | "4326"`（`map/projection/IProjection.ts:8`），`ProjectFactory.createFromID` 对其它 ID 直接抛错（`map/projection/ProjectFactory.ts:20-29`）。
2. **投影由数据源自动重建，且 setter 是私有的**
   `TileMap.projection` 只是读取 `loader.projection`（`map/TileMap.ts:116-118`），setter 为 `private`；一旦设置 `imgSource`，会用 `ProjectFactory.createFromID(sources[0].projectionID, ...)` **强制重建投影**（`map/TileMap.ts:152`）。第三方 3857 数据源会把投影拉回 3857。
3. **瓦片网格公式硬编码 3857**
   基类 `getProjBoundsFromXYZ` 直接使用 `worldSize = Math.PI * 6378137` 的 Web Mercator 瓦片尺寸公式（`map/projection/BaseProjection.ts:94-100`），自定义 CRS 的瓦片网格需自行重写该类。

**结论**：对"底图是第三方 3857/4326 瓦片"的场景，路线 A 不可行——这与最初讨论时"换基座"的直觉相反，原因是基座本身被瓦片数据源锁死。即便强行自定义投影，也会破坏瓦片下载/对齐逻辑，得不偿失。

### 3.2 路线 B（选定）：底图 3857/4326 原生 + 矢量一次性 bake

- **底图**：第三方 3857/4326 XYZ 瓦片，源声明 `projectionID`，地图投影随之建立（如 3857 即 `ProjMCT`，`map/projection/ProjMCT.ts:15-19`）。
- **矢量数据**：CGCS2000 中央经线 117°E 的 `(east, north)` →（高斯-克吕格反算）→ WGS84 经纬度 → `map.geo2map(new Vector3(lon, lat, h))` → 3857 地图本地坐标（`map/TileMap.ts:366-369`，底层即 `projection.project`）。
- **对齐原理**：瓦片边界由投影算出（`getProjBoundsFromXYZ`），矢量落点也由同一个 `projection.project` 算出，两条链路共用**同一个** `map.projection`，必然落到同一世界空间 → **天然对齐，无肉眼缝隙**。

```
底图瓦片链路:  XYZ(z,x,y) ──getProjBoundsFromXYZ──>  3857 世界坐标（瓦片网格）
矢量数据链路:  CGCS2000(east,north) ──GK反算──> lon/lat ──projection.project──> 3857 世界坐标（矢量点）
                                            └────── 共用同一个 map.projection ──────┘
```

### 3.3 为什么不把底图转换到 CGCS2000（路线 A 的"反向"版）

- **非线性**：Web Mercator ↔ GK CM117 的复合投影强非线性，转换只能逐点/逐像素做，无法用一次整体变换完成。
- **光栅重投影是重复且损失性的**：底图是图片，要转换只能对瓦片逐像素 canvas 扭曲；每浏览到一张**新瓦片**（平移/缩放时不断出现）都要重做一次，成本随浏览累积；远离中央经线处拉伸/模糊，是有损操作。而 three-tile 本身**没有内置光栅重投影**能力，等于要重写 OpenLayers 的 `ol/reproj`。
- **矢量 bake 是一次且精确的**：顶点数固定（50 万个点就是 50 万次换算），算一次就永久生效，且是精确的逐点投影，不是插值。

## 4. 为什么「整个 mesh 一次矩阵变换」不可行

直觉上"把整个 mesh 套一个 4×4 矩阵，让它自己变换过去"很诱人，但：

- 4×4 矩阵只能表达**仿射变换**（平移 / 旋转 / 缩放 / 剪切）。
- GK CM117 ↔ Web Mercator 是**复合非线性投影**（TM 正反算叠 Mercator 正反算），不存在任何常数矩阵能表达它。
- **例外**：若矢量数据本身就是**局部 ENU 笛卡尔坐标**（米制、有明确局部原点），从 ENU 到世界确实是仿射（平移 + 缩放 + 旋转），这时用 `Group.matrix` 是一次性且高效的捷径。

## 5. 三种实现方式对比

| 方式 | 可行性 | 成本 | 对拾取 / 视锥剔除的影响 | 结论 |
|------|--------|------|--------------------------|------|
| 整 mesh 矩阵变换 | **数学上不可行**（投影非线性） | — | — | ✗ |
| GPU 顶点着色器逐帧变换 | 可行 | 每帧对全部顶点重复变换，静态数据纯浪费 | **破坏**：拾取射线（world 空间）与几何（local CRS）错位；`boundingSphere` 用 local 坐标算，视锥剔除错误 | ✗ |
| **CPU 一次性 bake（Web Worker）** | 可行 | 一次性约 **几十毫秒**（50 万点量级），之后零成本 | 无影响：GPU 直接持有纯 3857 坐标，拾取 / 剔除照常 | ✓ **选定** |

- **拾取为何被 GPU 变换破坏**：three-tile 的拾取 `getLocalInfoFromScreen → getLocalInfoFromRay` 是对**世界空间几何**做射线求交（`map/util.ts:42-48`、`56-59`）。若几何仍持有 CGCS2000 本地坐标、只在顶点着色器里偏移，射线与包围盒/三角形全部对不上。
- **视锥剔除为何被破坏**：three.js 用几何的 `boundingSphere`（本地坐标）做视锥判定；本地 CRS 下算出的包围球在世界空间完全错位，瓦片会被错误剔除。

## 6. OpenLayers 机制对照

用户之前问到 OpenLayers 为何能"直接定义坐标系、直接加载该坐标系数据"。如实说明其机制：

- OL 有 **view projection**（视图投影）与 **per-source projection**（每个数据源自己的投影）两层。
- **source 投影 == view 投影**：零转换，数据原样使用。
- **source 投影 ≠ view 投影**：OL 自动重投影——
  - **矢量源**：在解析期对每个坐标逐点换算（`dataProjection` / `featureProjection`），一次性完成。
  - **光栅源**（XYZ 瓦片）：按**可见瓦片**逐瓦片 canvas 扭曲，并带重投影缓存。

**本质与我们的 CPU bake 相同**：都是逐顶点/逐像素的坐标换算。区别只在——OL 把"换算坐标"这件事封装进库里，你不用自己写转换；但它对光栅源的重投影会随浏览对新增可见瓦片**持续发生**，且同样是有损拉伸。在 three-tile 里我们自己写一次 bake，对矢量是精确且零重复成本的，反而更适合"固定坐标系、大批量矢量"的场景。

## 7. three-tile 落地要点

### 7.1 建立底图（3857 原生）

```ts
import * as tt from "three-tile";
import * as plugin from "three-tile-plugin";

const viewer = new plugin.GLViewer("#app");          // 默认相机 (0, 2.8e7, 0)，见 BaseViewer.ts:147-151
const map = new tt.TileMap({
  imgSource: [{ url: "https://<你的3857瓦片>/tiles/{z}/{x}/{y}.png", projectionID: "3857" }],
  lon0: 0,          // 3857 默认中央经线为 0
  minLevel: 2,
});
map.rotateX(-Math.PI / 2);                            // 演示将其旋转到 XZ 平面（main.ts:95）
viewer.scene.add(map);
```

### 7.2 矢量数据 bake（核心）

变换链路：**CGCS2000 CM117 `(east, north)` → GK 反算 → WGS84 `(lon, lat)` → 3857 世界坐标**。

```ts
// ① 在 Worker 内完成全部换算（不依赖 map 对象，纯函数）
//    建议用 proj4：
//    const gk117 = proj4("+proj=tmerc +lat_0=0 +lon_0=117 +k=1 +x_0=500000 +y_0=0 +ellps=GRS80 +datum=CGCS2000");
//    const wgs84 = proj4.WGS84;
//    for (i...) {
//      const [lon, lat] = proj4(gk117, wgs84, [east[i], north[i]]);
//      // 3857 平面投影（与 ProjMCT.project 等价，ProjMCT.ts:27-33）：
//      const lonRad = lon * Math.PI / 180;
//      const x = 6378137 * lonRad;
//      const y = 6378137 * Math.log(Math.tan(Math.PI / 4 + lat * Math.PI / 360));
//      out[i*3] = x; out[i*3+1] = y; out[i*3+2] = height[i];   // Z-up：Z 为高度
//    }
//    postMessage({ positions: out.buffer }, [out.buffer]);
```

```ts
// ② 主线程回填 BufferGeometry
const geo = new THREE.BufferGeometry();
geo.setAttribute("position", new THREE.BufferAttribute(new Float32Array(positions), 3));
geo.computeBoundingSphere();                            // 视锥剔除需要正确包围球
const points = new THREE.Points(geo, pointMaterial);    // 50 万点 = 单次 draw call
map.add(points);                                        // 挂到 map 下，自动跟随地图旋转
```

> 也可用 `map.geo2map(new THREE.Vector3(lon, lat, h))`（`TileMap.ts:366-369`）在主线程逐点换算——**与上面 ① 中手写的 3857 公式结果完全一致**（都是 `projection.project`）。需要 Worker 提速时，把 ① 的换算放进 worker，主线程只做数组回填。

### 7.3 渲染批次

- **几十万点** → 单个 `THREE.Points` + `BufferGeometry`（一次 draw call），或重复模型用 `InstancedMesh`。
- **严禁**逐点创建 Mesh —— 50 万次 draw call 会直接卡死。

### 7.4 消除 z-fight

- `BaseViewer` 默认 `logarithmicDepthBuffer = true`（`BaseViewer.ts:78`），配合 `TileMapControls` 动态 near/far（`TileMapControls.ts:83-84`），深缓冲精度已经大幅缓解抖动。
- 矢量面片与地形严格共面时，仍需在材质上开 `polygonOffset`：

```ts
material.polygonOffset = true;
material.polygonOffsetFactor = -2;    // 负数把矢量拉向相机
material.polygonOffsetUnits = 2;
```

### 7.5 鼠标拾取

- **底图**：`map.getLocalInfoFromScreen(camera, pointer)` 返回经纬度 + 高度（`TileMap.ts:434-436` → `map/util.ts:56-59`）。
- **矢量**：bake 后几何就是普通 3857 世界坐标，直接用 `THREE.Raycaster` 对 `points`/`mesh` 求交，用 `intersect.face`/index 反查要素。
- 拾取射线与几何都在同一世界空间，天然正确。

### 7.6 顶 / 左 / 正三视图

地图本地坐标系 `up=(0,0,1)`（`TileMap.ts:234`），三视图即相机沿三个本地轴向偏移后看向目标点；相机位置与目标都用地图本地坐标描述、经 `map.localToWorld` 转到世界，避免地图旋转带来的方向混乱：

```ts
const dirs = { top: new THREE.Vector3(0, 0, 1), front: new THREE.Vector3(0, 1, 0), left: new THREE.Vector3(1, 0, 0) };

function viewAt(localTarget: THREE.Vector3, which: keyof typeof dirs, dist: number) {
  const target = map.localToWorld(localTarget.clone());
  const cam = target.clone().add(dirs[which].clone().multiplyScalar(dist));
  return { target, cam };
}

const { target, cam } = viewAt(new THREE.Vector3(0, 0, 0), "top", 2e7);
viewer.flyTo(target, cam);          // 用法见 demo/src/gui/camera.ts:16
```

交互上 `TileMapControls` 提供 MAP / ORBIT 两种模式（`TileMapControls.ts:25-40`），ORBIT 适合三视图下的自由观察。

## 8. 注意事项

- **CGCS2000 ≈ WGS84**：两者在米级应用下差异可忽略，GK 反算直接用 WGS84 椭球参数即可；严谨场景用 proj4 的 `+datum=CGCS2000`。
- **GCJ-02 / BD-09 不是投影**：它们是加密坐标，与 3857/4326 不共享基准，只能查表/加密偏置（如高德、腾讯、百度坐标），不在本路线的"投影换算"范畴内。
- **动态数据例外**：若矢量每帧都在移动（实时点、动画），逐帧 CPU 或 GPU 变换才有意义；静态大数据一律 bake。
- **地图旋转注意**：`geo2map` 返回的是**地图本地坐标**。地图有旋转（如演示 `map.rotateX(-Math.PI/2)`）时，要么把矢量 `map.add` 挂到地图下，要么用 `geo2world`（`TileMap.ts:377-379`）取世界坐标再 `scene.add`，二者不可混用。
- **非零中央经线**：three-tile 支持 `lon0`（3857/4326 均可，`TileMap.ts:105-113`），但要求 `minLevel > 0`（瓦片网格需移位 `getTileXWithCenterLon`，`BaseProjection.ts:39-48`）。底图保持 3857 `lon0=0` 时无需关心；若底图本身用非零中央经线，记得相应设 `minLevel`。

## 附：本文引用源文件清单

- `three-tile/packages/lib/src/map/TileMap.ts`（projection 入口 116-118 / 私有 setter 121-135 / imgSource 重建投影 152 / geo2map 366-369 / geo2world 377-379 / map2geo 395-398 / world2geo 405-407 / getLocalInfoFrom* 414-436 / up 234 / lon0 105-113）
- `three-tile/packages/lib/src/map/projection/IProjection.ts`（ProjectionType 7-8 / 接口 13-26）
- `three-tile/packages/lib/src/map/projection/ProjectFactory.ts`（只支持 3857/4326，18-30）
- `three-tile/packages/lib/src/map/projection/ProjMCT.ts`（mapWidth 17 / project 27-33 / unProject 42-49）
- `three-tile/packages/lib/src/map/projection/ProjWGS.ts`（线性投影 20-25）
- `three-tile/packages/lib/src/map/projection/BaseProjection.ts`（getTileXWithCenterLon 39-48 / getProjBoundsFromXYZ 89-101）
- `three-tile/packages/lib/src/map/util.ts`（getLocalInfoFromWorld 42-48 / getLocalInfoFromScreen 56-59）
- `three-tile/packages/plugin/src/GLViewer/BaseViewer.ts`（logarithmicDepthBuffer 78 / createRenderer 129-141 / 相机 147-151）
- `three-tile/packages/plugin/src/GLViewer/TileMapControls.ts`（MAP/ORBIT 25-40 / near/far 83-84）
- `three-tile/packages/demo/src/main.ts`（TileMap 构造 77-92 / rotateX 95 / GLViewer 106-108）
- `three-tile/packages/demo/src/gui/camera.ts`（flyTo 用法 12-16）
- `geo-three/source/MapView.ts`（raycast 283-286）
