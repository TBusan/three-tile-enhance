# geo-three 源码分析

> 面向全尺寸三维地理可视化的 Three.js 瓦片地图库（Tentone，v0.1.15）
>
> 对应源码目录：`geo-three/`。本文所有结论均标注源码 `文件路径:行号`，可对照验证。

---

## 1. 概述

`geo-three` 是一个基于 [Three.js](https://threejs.org/) 的**瓦片地图图层库**，目标是"使用基于瓦片的块（tile-based chunks）实现全世界的全尺寸地理数据可视化"（见 `geo-three/README.md`）。它与 Cesium 或 Mapbox GL 的理念类似——把地球/地图切成四叉树瓦片，按视角加载、卸载不同层级的瓦片——但完全跑在 Three.js 的 `Mesh` 生态里，因而可以和其他 Three.js 场景对象无缝混编。

| 项目 | 内容 |
| --- | --- |
| 版本 | `0.1.15`（`geo-three/package.json`） |
| 作者 | Tentone |
| 许可证 | MIT |
| 依赖 | peer dependency: `three >= 0.120.0`；运行时依赖 `mapbox/martini`（仅 MARTINI 模式使用） |
| 模块格式 | ESM（Rollup 构建：`module` → `geo-three.module.js`、`cjs` → 对应 CJS、`types` → `Main.d.ts`） |
| 包导出 | 同时导出 `"."`（主入口）与 `"./source/*"`（子路径，可直接引用源码文件） |
| 注释语言 | 英文 |

**定位概括**：`geo-three` 是一个**偏底层、可定制、面向全球尺度**的瓦片地图渲染框架。它把"地图"抽象成一个继承了 `THREE.Mesh` 的 `MapView` 对象，由 `MapNode` 组成的四叉树网格负责渲染，由 `LODControl` 子类决定何时细分/简化，由 `MapProvider` 提供影像数据。没有事件系统、没有控件、没有业务 UI，把一切都交给使用方在 Three.js 场景中自行组合。

---

## 2. 项目结构

```
geo-three/
├── source/
│   ├── Main.ts                       # 统一导出入口（全部公开 API）
│   ├── MapView.ts                    # 核心类：地图视图（中枢）
│   ├── nodes/                        # 瓦片节点
│   │   ├── MapNode.ts                # 四叉树节点基类
│   │   ├── MapPlaneNode.ts           # 平面节点（默认）
│   │   ├── MapSphereNode.ts          # 球面节点
│   │   ├── MapHeightNode.ts          # CPU 地形节点
│   │   ├── MapHeightNodeShader.ts    # GPU 位移地形节点
│   │   └── MapMartiniHeightNode.ts   # RTIN 地形节点
│   ├── geometries/                   # 几何体
│   │   ├── MapNodeGeometry.ts        # 平面 + 裙边（skirt）
│   │   ├── MapNodeHeightGeometry.ts  # 地形网格（terrain-rgb 解码）
│   │   └── MapSphereNodeGeometry.ts  # 球面补丁
│   ├── lod/                          # LOD 控制
│   │   ├── LODControl.ts             # LOD 接口基类
│   │   ├── LODRaycast.ts             # 默认：射线采样
│   │   ├── LODRadial.ts              # 径向距离
│   │   ├── LODFrustum.ts             # 视锥
│   │   └── LODFrustumOrthographic.ts # 正交相机专用
│   ├── providers/                    # 数据提供者
│   │   ├── MapProvider.ts            # 抽象基类
│   │   ├── OpenStreetMapsProvider.ts # 默认（OSM）
│   │   ├── MapBoxProvider.ts / MapTilerProvider.ts / OpenMapTilesProvider.ts
│   │   ├── GoogleMapsProvider.ts / BingMapsProvider.ts / HereMapsProvider.ts
│   │   ├── DebugProvider.ts / HeightDebugProvider.ts
│   └── utils/
│       ├── UnitsUtils.ts             # 地球常量与坐标换算
│       ├── XHRUtils.ts               # 网络请求
│       ├── CanvasUtils.ts / TextureUtils.ts
│       ├── Geolocation.ts / GeolocationUtils.ts
│       └── CancelablePromise.ts
├── examples/                         # 示例页（basic/orthographic/providers/transition）
└── package.json
```

**导出面**（`geo-three/source/Main.ts`）包含：`MapView`、LOD 类（`LODControl`/`LODRadial`/`LODFrustum`/`LODRaycast`/`LODFrustumOrthographic`）、9 个 Provider、3 个 Geometry、节点类（`MapNode` + `QuadTreePosition` + 5 个具体节点类）、工具类（`UnitsUtils`/`CanvasUtils`/`Geolocation`/`GeolocationUtils`/`CancelablePromise`/`XHRUtils`/`TextureUtils`）。

---

## 3. 核心架构

### 3.1 类关系总览

```mermaid
classDiagram
    class THREE.Mesh
    class MapView {
        +static PLANAR = 200
        +static SPHERICAL = 201
        +static HEIGHT = 202
        +static HEIGHT_SHADER = 203
        +static MARTINI = 204
        +provider
        +heightProvider
        +lod
        +root
        +onBeforeRender()
        +setRoot() preSubdivide() clear()
    }
    class MapNode {
        +childrens = 4
        +childrenCache
        +isMesh = true
        +subdivide() simplify() loadData() applyTexture()
        +nodeReady() dispose()
    }
    class LODControl {
        +updateLOD(mapView, camera)
    }
    class LODRaycast
    class LODRadial
    class LODFrustum
    class LODFrustumOrthographic
    class MapProvider {
        +fetchTile(zoom, x, y)
        +getMetaData()
    }

    MapView --|> THREE.Mesh
    MapView *-- MapNode : root
    MapView *-- LODControl : lod
    MapView *-- MapProvider : provider
    MapNode --|> THREE.Mesh
    MapNode *-- MapNode : children(4)
    LODControl <|-- LODRaycast
    LODControl <|-- LODRadial
    LODRadial <|-- LODFrustum
    LODFrustum <|-- LODFrustumOrthographic
    MapProvider <|-- OpenStreetMapsProvider
```

### 3.2 `MapView extends THREE.Mesh` 作为中枢

`MapView` 是整个地图的**场景容器**，它本身是一个 `Mesh`（`geo-three/source/MapView.ts:30` 附近 `export class MapView extends Mesh`）。它持有四样东西：

1. **`provider`**：影像数据提供者。构造函数参数默认值 `provider: MapProvider = new OpenStreetMapsProvider()`（`MapView.ts:98`），内部 `this.provider = provider`（`MapView.ts:104`）。
2. **`heightProvider`**：可选的高程数据提供者（默认 `undefined`）。
3. **`lod`**：LOD 控制对象（默认 `LODRaycast`，`MapView.ts:101`）。
4. **`root`**：根瓦片节点（`MapNode`）。

**渲染循环的驱动方式**：不依赖用户手动调用 `update()`，而是借助 Three.js 的渲染钩子 `onBeforeRender`（`MapView.ts:116-119`）：

```ts
onBeforeRender(renderer, scene, camera) {
    if (this.provider) {
        this.lod.updateLOD(this, camera, renderer);
    }
}
```

即**每帧渲染前**自动根据当前相机位置做 LOD 判断，决定哪些瓦片该细分、哪些该简化。这是"响应式"的——相机一动，下一帧瓦片树就跟着调整。

### 3.3 地图模式 `mapModes`

`MapView` 用静态常量区分渲染模式（`MapView.ts:25-45`），并通过 `mapModes` 映射到对应的节点类（`MapView.ts:50-56`）：

| 模式常量 | 值 | 对应节点类 | 说明 |
| --- | --- | --- | --- |
| `PLANAR` | 200 | `MapPlaneNode` | 平面地图（默认），世界为一个巨大平面 |
| `SPHERICAL` | 201 | `MapSphereNode` | 球面地图，把瓦片铺到球上 |
| `HEIGHT` | 202 | `MapHeightNode` | CPU 地形：下载高度图，用网格顶点偏移 |
| `HEIGHT_SHADER` | 203 | `MapHeightNodeShader` | GPU 地形：顶点着色器里读取高度纹理位移 |
| `MARTINI` | 204 | `MapMartiniHeightNode` | RTIN 自适应网格地形（mapbox/martini） |

`setRoot()`（`MapView.ts:128-165`）会按模式创建对应节点；各节点构造器内设置 `matrixAutoUpdate = false` 关闭自动矩阵更新以提升性能（如 `MapPlaneNode.ts:14`、`MapHeightNode.ts:77`、`MapSphereNode.ts:91`），节点矩阵由代码显式维护。

### 3.4 `MapNode` 四叉树

每个瓦片是一个 `MapNode extends Mesh`。四叉树的关键状态：

- `childrens = 4`：每个节点最多 4 个子节点（`MapNode.ts:137`）。
- `QuadTreePosition`：枚举根（`-1`）、左上/右上/左下/右下（`0..3`）（`MapNode.ts:8-42`）。
- `isMesh = true`：标记该节点本身是可渲染网格（用于视锥测试时区分）。
- `childrenCache`：`simplify()` 简化后是否保留子节点引用（`MapNode.ts:118`，默认 `false` 表示简化即销毁子节点）。

核心方法：

- **`subdivide()`**（`MapNode.ts:182-203`）：当满足 `zoom < maxZoom` 且 `parentNode.nodesLoaded >= childrens`（父节点数据已就绪）时，调用 `createChildNodes()` 生成 4 个子节点，并遍历子节点触发各自的 `loadData()`。
- **`simplify()`**（`MapNode.ts:212-239`）：删除子节点。若 `childrenCache = true`，只从场景中移除并保留引用（可快速重建）；否则递归 `dispose()` 释放 GPU 资源。
- **`loadData()`**（`MapNode.ts:246-279`）：调用 `provider.fetchTile(zoom, x, y)` 获取瓦片影像，若 provider 返回的范围不含该瓦片（`checkProviderRange`）或出错，则用 `defaultTexture` 兜底。
- **`applyTexture()`**（`MapNode.ts:281-301`）：把下载到的 `ImageBitmap`/`Canvas` 转成 `CanvasTexture` 赋给材质。
- **`nodeReady()`**（`MapNode.ts:308-345`）：**兄弟瓦片同步机制**——只有当父节点的 `nodesLoaded === MapNode.childrens`（4 个子瓦片全部加载完成）时，才把这些子节点设为可见。这避免了"只加载了 2 张瓦片，剩下 2 个是黑洞"的破图现象。
- **`dispose()`**（`MapNode.ts:352-377`）：递归释放子节点、几何体与材质纹理。

### 3.5 更新数据流

```mermaid
flowchart TD
    A[three.js render 每帧] --> B[MapView.onBeforeRender]
    B --> C[lod.updateLOD mapView camera]
    C --> D{节点判 LOD}
    D -- 需要细分 --> E[MapNode.subdivide]
    E --> F[createChildNodes + loadData]
    F --> G[异步 fetchTile → applyTexture]
    G --> H[nodeReady 校验兄弟全加载]
    H -- 全部就绪 --> I[显示子节点]
    D -- 需要简化 --> J[MapNode.simplify]
    J --> K[dispose 或 childrenCache 保留]
```

---

## 4. 坐标系与单位

### 4.1 内部投影：EPSG:900913（Web Mercator）

`geo-three` 使用 **EPSG:900913**（Web Mercator）作为内部世界坐标（`geo-three/source/utils/UnitsUtils.ts` 中 `WEB_MERCATOR_MAX_EXTENT = 20037508.34`，第 43 行）。这意味着地图的世界坐标单位是**米**，且与标准在线瓦片（OSM/Bing/Google）的 XYZ 切片规则天然兼容。

`UnitsUtils` 提供的常量和换算（`UnitsUtils.ts`）：

| 名称 | 值/作用 | 行号 |
| --- | --- | --- |
| `EARTH_RADIUS` | 6371008（平均半径，米） | 18 |
| `EARTH_RADIUS_A` | 6378137（WGS84 长半轴，米） | 23 |
| `EARTH_PERIMETER` | 地球周长（≈40075016.69 m） | 33 |
| `EARTH_ORIGIN` | 原点常量 | 38 |
| `WEB_MERCATOR_MAX_EXTENT` | 20037508.34（Web Mercator 半幅） | 43 |

换算函数：`datumsToSpherical` / `sphericalToDatums`（经纬度 ↔ 球面坐标）、`quadtreeToDatums` / `vectorToDatums` / `datumsToVector`（瓦片/向量 ↔ 经纬度）、`mapboxAltitude`（从 altitude 提取）、`getTileSize`、`tileBounds`、`webMercatorToLatitude` / `webMercatorToLongitude`。

### 4.2 平面节点尺度

`MapPlaneNode` 的 `baseScale` 设为 `(EARTH_PERIMETER, 1, EARTH_PERIMETER)`（`geo-three/source/nodes/MapPlaneNode.ts:26`）——即整张地图的宽高约等于地球周长。因此：

- 根瓦片覆盖整个地球表面（范围 ±`EARTH_PERIMETER/2`）；
- 子瓦片把父瓦片**对半切割**（`createChildNodes` 中位置偏移 ±0.25、缩放 ×0.5，`MapPlaneNode.ts:37-72`），与 Web Mercator 瓦片金字塔一致；
- 一次世界单位 = 1 米，Three.js 的相机近远裁剪面、雾、光源等都按真实米制设计（示例中相机位于高空数千万米）。

### 4.3 球面模式的 UV 映射

`MapSphereNode` 使用球面补丁几何体（`MapSphereNodeGeometry`），但在 **fragment shader 内完成 Web Mercator 的 UV 映射**（`MapSphereNode.ts:50-77`）：

```glsl
y = (web_mercator_y - webMercatorBounds.z) / webMercatorBounds.w;
```

即把瓦片在当前层级的 Web Mercator Y 范围归一化到 `[0,1]`，从而让平面瓦片纹理正确贴合球面补丁。`segments = 80`（第 34 行）决定补丁细分密度；`createGeometry` 根据节点的 lon/lat 范围计算球面 phi/theta 区间（112-131 行）；`applyScaleNode` 把节点缩放到 `EARTH_RADIUS`（152-167 行）。

---

## 5. 地图模式与节点（五种模式详解）

### 5.1 `PLANAR` — 平面地图

- 节点：`MapPlaneNode`
- 几何：`MapNodeGeometry`（平面 + 可选裙边）
- 特点：世界是一个周长约等于地球的平面，瓦片按 XYZ 直接铺上去。默认模式，成本最低，适合"地图应用"。

### 5.2 `SPHERICAL` — 球面地图

- 节点：`MapSphereNode`
- 几何：`MapSphereNodeGeometry`（球面补丁，经纬度网格）
- 特点：把瓦片映射到球体表面，观感接近真实地球。需要把相机放在球外，且瓦片 UV 映射在 shader 中完成。适合"地球仪"式展示。

### 5.3 `HEIGHT` — CPU 地形（网格位移）

- 节点：`MapHeightNode`
- 关键参数：`tileSize = 256`（影像瓦片尺寸，`MapHeightNode.ts:32`）、`geometrySize = 16`（地形网格细分度，`MapHeightNode.ts:37`）。
- 原理：`loadHeightGeometry`（`MapHeightNode.ts:107-152`）把下载的高度瓦片绘制到一个 `(geometrySize+1)` 的画布上，逐像素采样高度，生成 `MapNodeHeightGeometry`——**CPU 端把高程揉进顶点**，然后调用 `geometry.computeNormals()` 计算法线。
- 成本：网格只有 17×17 顶点，很省；但每个瓦片都需要一次 canvas 像素读取，CPU 开销在瓦片多时明显。

### 5.4 `HEIGHT_SHADER` — GPU 地形（顶点着色器位移）

- 节点：`MapHeightNodeShader`
- 关键参数：`geometrySize = 256`（`MapHeightNodeShader.ts:34`），网格比 CPU 版密得多。
- 原理：`prepareMaterial` 通过 `onBeforeCompile` 改写顶点着色器（`MapHeightNodeShader.ts:65-98`）：

```glsl
float _height = ((r*255.0*65536.0 + g*255.0*256.0 + b*255.0) * 0.1) - 10000.0;
gl_Position = projectionMatrix * modelViewMatrix * vec4(position + _height * normal, 1.0);
```

即高度纹理的 RGB 被当作 **terrain-rgb** 解码（见下文 5.6），在 GPU 上把每个顶点沿法线方向抬高。**几何体本身不存高度，法线由高度纹理在片元着色器里计算**，因此视觉精度远高于 CPU 版。
- 代价：`frustumCulled = false`（`MapHeightNodeShader.ts:57`）——因为顶点在 GPU 上被位移，CPU 端包围盒不可信，Three.js 的视锥剔除被关闭，瓦片只能靠 LOD 机制控制显隐。
- **射线拾取受限**：`raycast` 在 GPU 模式下把几何体临时替换成 `MapPlaneNode.geometry`（平面）来做相交测试（`MapHeightNodeShader.ts:170-180`），因此**拾取到的只是平面交点，不含地形高度**。

### 5.5 `MARTINI` — RTIN 自适应地形

- 节点：`MapMartiniHeightNode`
- 依赖：`mapbox/martini`（RTIN 算法）。
- 关键参数：`elevationDecoder = { rScaler: 256, gScaler: 1, bScaler: 1/256, offset: -32768 }`（`MapMartiniHeightNode.ts:45-50`），`meshMaxError = 10`（65 行，允许的最大网格误差，单位米）。
- 原理：
  1. `getTerrain`（201-236 行）：读取高度图，构造 `Martini` 网格并生成 RTIN 树；
  2. `getMeshAttributes`（248-281 行）：按 `meshMaxError` 从 RTIN 树里提取需要保留的顶点与三角形索引；
  3. `processHeight`（288-326 行）：把高度写入顶点；
  4. `loadHeightGeometry`（331-349 行）：异步调度整条链路，法线在 GPU 端用高度纹理计算。
- 特点：**每个瓦片用尽可能少的三角形逼近真实地形**（误差上限可调），性能与质量平衡优于固定网格；代价是依赖额外算法库，代码路径更复杂。

### 5.6 terrain-rgb 高度解码（两种解码器）

| 位置 | 解码公式 | 说明 |
| --- | --- | --- |
| `MapNodeHeightGeometry.ts:37` | `(r*65536 + g*256 + b) * 0.1 - 1e4` | 经典 Mapbox terrain-rgb：三个字节拼成整数，×0.1 得米，偏移 −10000m |
| `MapMartiniHeightNode.ts:45-50` | `(r*256 + g*1 + b/256) + offset(-32768)` | 另一种变体，利用浮点小数的亚像素精度，动态范围 ±32768m |

（Mapbox 官方 terrain-rgb 约定：`height = -10000 + ((R * 256 * 256 + G * 256 + B) * 0.1)`，与 `MapNodeHeightGeometry` 一致。）

---

## 6. LOD 控制系统

LOD 的抽象基类是 `LODControl`，接口方法 `updateLOD(mapView, camera, renderer)`（`geo-three/source/lod/LODControl.ts`）。系统提供 4 种实现：

### 6.1 `LODRaycast`（默认）— 射线采样

- 参数（`LODRaycast.ts`）：`subdivisionRays = 1`（17 行，每帧发射的射线数）、`thresholdUp = 0.6`（24 行，射线命中的瓦片在屏幕上的占比阈值，超过则细分）、`thresholdDown = 0.15`（31 行，低于则简化）、`powerDistance = false`（46 行）、`scaleDistance = true`（53 行）。
- 原理：从视口内随机取点（NDC −1~1），用 `Raycaster` 打向地图（`LODRaycast.ts:59-74`）。命中的瓦片按"缩放后距离"与阈值比较（`LODRaycast.ts:76-102`）：
  - 原始 `distance = intersects[i].distance`（射线命中距离）；
  - `powerDistance = true` 时 `distance = Math.pow(distance * 2, node.level)`（按层级幂放大，`LODRaycast.ts:81-84`）；
  - `scaleDistance = true` 时 `distance = 瓦片世界缩放尺寸 / distance`（即"瓦片尺寸 ÷ 距离"的屏幕大小代理，越大说明瓦片在屏幕上越大，`LODRaycast.ts:86-92`）；
  - 结果 ≥ `thresholdUp` → 该瓦片 `subdivide()`；≤ `thresholdDown` → 该瓦片 `simplify()`。
- 优点：**只关注屏幕上真正可见的区域**，开销与视野内容成正比；相机不指向的地方不会触发细分。
- 缺点：随机性导致 LOD 变化不够稳定（每帧采样点不同），连续飞行时可能有抖动；射线数越多越稳定但越贵。

### 6.2 `LODRadial` — 径向距离

- 参数（`LODRadial.ts:25`）：`subdivideDistance = 50`、`simplifyDistance = 300`。
- 原理：对每个节点，用"瓦片中心到相机距离"与阈值比较；并且**距离随层级归一化**——`distance /= 2^(maxZoom - level)`（40 行），让高层级瓦片的阈值随 zoom 指数收缩。
- 优点：简单、稳定、开销低，适合不需要精确屏幕占比的场景。
- 缺点：与屏幕投影尺寸脱钩，广角/斜视时可能误判（离得远但占屏大的瓦片不细分）。

### 6.3 `LODFrustum` — 视锥剔除 + 径向距离

- 继承 `LODRadial`，参数（`LODFrustum.ts:41`）：`subdivideDistance = 120`、`simplifyDistance = 400`。
- 追加行为：`testCenter = true`、`pointOnly = false`（32-39 行）；用 `frustum.intersectsObject(node)` 或 `frustum.containsPoint(node.position)`（58 行）做视锥测试。
- 原理：先用相机视锥剔除看不见的节点（不参与 LOD 计算），再对可见节点按距离细分/简化。
- 优点：**自动跳过视锥外的瓦片**，配合距离阈值，性能最好；适合第一人称/倾斜视角漫游。

### 6.4 `LODFrustumOrthographic` — 正交相机专用

- 参数（`LODFrustumOrthographic.ts:21-25`）：`zoomLevelPixelRatios` 表，把"屏幕每米像素数"映射到目标 zoom 层级。
- 原理：仅适用于正交相机。计算当前 `metresPerPixel = 1 / zoom`（63-74 行），查表得出应渲染的最合适 zoom 层级。
- 典型用途：`examples/orthographic.html` 使用正交相机做 2D 地图查看（`new LODFrustumOrthographic()`）。

### 6.5 对比一览

| 实现 | 触发依据 | 特点 | 典型场景 |
| --- | --- | --- | --- |
| `LODRaycast` | 屏幕投影占比阈值 | 精准、随机抖动、逐帧射线 | 默认；透视相机第一人称 |
| `LODRadial` | 距离阈值（随 zoom 归一） | 简单稳定 | 快速原型、2.5D |
| `LODFrustum` | 视锥 + 距离 | 带剔除，最省 | 倾斜漫游、大场景 |
| `LODFrustumOrthographic` | 像素/米比查表 | 确定性层级 | 正交 2D 地图 |

---

## 7. 数据提供者（Providers）

抽象基类 `MapProvider`（`geo-three/source/providers/MapProvider.ts`）定义了两个核心方法：

```ts
fetchTile(zoom: number, x: number, y: number): Promise<HTMLImageElement | HTMLCanvasElement>
getMetaData(): Promise<MapMetaData>   // 可选：读取元数据
```

内置实现：

| Provider | 说明 | 关键实现 |
| --- | --- | --- |
| `OpenStreetMapsProvider` | 默认。URL 模板 `https://a.tile.openstreetmap.org/`，`maxZoom = 19` | `OpenStreetMapsProvider.ts:23-30` |
| `MapBoxProvider` | 两种模式：`STYLE = 100`（style JSON）、`MAP_ID = 101`（map id） | 构造与 `getMetaData`，支持 `useHDPI` |
| `MapTilerProvider` | MapTiler 瓦片（key 认证） | `MapTilerProvider.ts` |
| `OpenMapTilesProvider` | OpenMapTiles 服务器，`getMetaData` 读取 styles JSON | `OpenMapTilesProvider.ts` |
| `GoogleMapsProvider` | Google 瓦片，需 `createSession`（70-89 行） | `GoogleMapsProvider.ts` |
| `BingMapsProvider` | Bing 瓦片，用 **quadKey** 编码 XY（120-143 行），`minZoom=1, maxZoom=19` | `BingMapsProvider.ts` |
| `HereMapsProvider` | HERE 瓦片，`nextServer` 轮换子域名 | `HereMapsProvider.ts` |
| `DebugProvider` | 调试用：canvas 上绘制 zoom/x/y 文本，颜色随层级 `lerpHSL` 从绿到红（15-37 行） | `DebugProvider.ts` |
| `HeightDebugProvider` | 调试用：把 RGB 高度转成渐变预览色（34-69 行） | `HeightDebugProvider.ts` |

Provider 使用 `XHRUtils`（`geo-three/source/utils/XHRUtils.ts`）发起网络请求（`get` / `getRaw` / `request`，其中 `getRaw` 以 `arraybuffer` 方式返回，`XHRUtils.ts:38-43`），下载结果再由 `MapNode.loadData`/`applyTexture` 转为纹理。

> 说明：影像与高程是**两个独立 Provider**。`MapView` 的 `provider` 提供影像，`heightProvider` 提供高度图；只有用到 HEIGHT/HEIGHT_SHADER/MARTINI 模式时才需要第二个 Provider。

---

## 8. 几何与地形生成

### 8.1 `MapNodeGeometry` — 平面 + 裙边

- `buildPlane`（`MapNodeGeometry.ts:49-98`）：生成单面平面网格（顶点、UV、索引）。
- `buildSkirt`（100-214 行）：沿 4 条边界**向下延伸出裙边**（`skirtDepth` 默认 10.0），用来遮挡瓦片之间因高程差露出的缝隙。裙边每边由若干对顶点 + 三角形构成，面朝外。

### 8.2 `MapNodeHeightGeometry` — 地形网格

- 输入：`(geometrySize+1)²` 网格的高度采样。
- 顶点 Z = 解码后的高度；`computeNormals`（67-117 行）用邻接三角形计算法线，实现地形光照。

### 8.3 `MapSphereNodeGeometry` — 球面补丁

- 参数 `phiStart/phiLength/thetaStart/thetaLength`（`MapSphereNodeGeometry.ts:16-87`），按节点的经纬度范围生成球面局部网格。

### 8.4 裙边（skirt）在 geo-three 中的角色

`geo-three` 的 CPU/GPU 地形节点**没有**内置裙边（裙边只存在于 `MapNodeGeometry` 平面模式）。地形瓦片之间的接缝主要靠两种手段缓解：
- `HEIGHT` 模式：瓦片间高度值一致（相邻瓦片采样同一地形源），缝隙不明显；
- `HEIGHT_SHADER`/`MARTINI` 模式：接缝由 LOD 层级差引起，`geo-three` 未内置动态裙边（与 three-tile 的动态裙边形成对照，见对比文档）。

---

## 9. 加载与缓存

- **预细分 `preSubdivide`**（`MapView.ts:172-198`）：构建根节点后，把树预展开到某个基础 zoom（默认为 3），保证初始画面不是一片空白，而是立刻有低分辨率全貌。
- **异步加载**：`loadData()` 返回 Promise，`applyTexture()` 在 resolve 后回调；无并发下载控制（`XHRUtils` 无队列），瓦片多时浏览器自行排队。
- **`childrenCache`**（`MapNode.ts:118`）：`simplify()` 后可保留子节点引用（内存里留着、场景中移除），下次细分可直接复用，省去重新下载；默认关闭（简化即释放）。
- **`clear()`**（`MapView.ts:233-253`）：切换 Provider / 高度 Provider / 根节点时，递归遍历释放旧树再重建。
- **`dispose()`**：`MapNode.dispose()`（`MapNode.ts:352-377`）递归释放 geometry 与 texture；`MapView` 使用方负责最终释放 renderer 等。
- **`CancelablePromise`**（`utils/CancelablePromise.ts`）：设计意图是支持取消，但当前实现基本是占位——`cancel()` 返回 `false`（83-87 行 TODO），`finally()` 也是 TODO（132-136 行）。即**取消语义尚未实现**。

---

## 10. API 速查与示例

### 10.1 最小用法（来自 `examples/basic.html`）

```ts
import { MapView, OpenStreetMapsProvider } from 'geo-three';

const map = new MapView(new OpenStreetMapsProvider());   // 默认 PLANAR + LODRaycast
scene.add(map);

// 相机放在高空俯视
camera.position.set(0, 10_000_000, 0);
```

### 10.2 切换模式（来自 `examples/providers.html`）

```ts
map.mapMode = MapView.HEIGHT_SHADER;   // 切到 GPU 地形
map.mapMode = MapView.SPHERICAL;       // 切到球面
map.lod = new LODFrustum();            // 切 LOD 策略
```

### 10.3 自定义 Provider

```ts
class MyProvider extends MapProvider {
    fetchTile(zoom, x, y) {
        return this.request(this.url(zoom, x, y), 'blob');  // XHRUtils.request
    }
}
```

### 10.4 示例清单

| 示例 | 内容 |
| --- | --- |
| `examples/basic.html` | 最基础：OSM 平面地图 |
| `examples/orthographic.html` | 正交相机 + `LODFrustumOrthographic` |
| `examples/providers.html` | 交互切换模式（Planar/Height/Height Shader/Spherical）与 LOD（Raycast/Frustum/Radial） |
| `examples/transition.html` | 模式间过渡 |

---

## 11. 优缺点与适用场景

### 优点

- **全球尺度、真实米制**：世界尺寸 = 地球周长，可直接叠加真实经纬度坐标对象、做"地球/世界"级可视化。
- **多模式可选**：平面/球面/三种地形方案一库搞定，`mapMode` 一键切换，适合实验与教学。
- **与 Three.js 深度融合**：`MapView`/`MapNode` 都是 `Mesh`，天然参与场景图、阴影、雾、后期；`onBeforeRender` 自动驱动 LOD，无侵入。
- **LOD 策略可插拔**：`LODControl` 接口清晰，可自定义（射线/距离/视锥/正交）。
- **Provider 抽象良好**：影像与高程解耦，`MapProvider` 很容易实现自定义数据源。

### 缺点

- **无事件系统**：瓦片加载、出错、可见性变化都没有事件，外部无法感知加载进度。
- **无并发控制**：瓦片下载全部即时发起，无 `maxThreads` 之类限制；高 zoom 快速飞行时请求数可能爆炸。
- **GPU 地形拾取受限**：`HEIGHT_SHADER`/`MARTINI` 模式下射线只打在平面代理上，取不到真实高度。
- **取消机制未完成**：`CancelablePromise` 只是占位，快速切换视图时旧请求可能造成多余流量与状态覆盖。
- **无内置控件/UI/交互**：相机控制、进度条、事件绑定都要自己写（示例里甚至要手动设置相机高度）。
- **默认 OSM 源无 key 但限流**：商用需自备 Provider（MapBox/Bing 等需 API key）。

### 适用场景

- 全球/区域三维地理可视化（如全球气象、轨迹、热点分布）。
- "地球仪"式球面展示（`SPHERICAL`）。
- 需要真实米制坐标与 Three.js 场景对象精确混编的项目。
- 教学、科研、原型验证——希望深入理解瓦片 LOD 与地形原理的场景。
- 对高程精度要求高的实验（三种地形方案对比）。

---

## 相关文档

- [three-tile 源码分析](./three-tile.md)
- [geo-three vs three-tile 对比](./geo-three-vs-three-tile.md)
