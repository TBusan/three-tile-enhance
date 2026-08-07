# geo-three vs three-tile 对比分析

> 两份独立的源码分析：
> - [geo-three 源码分析](./geo-three.md)（Tentone，v0.1.15，英文注释，偏底层框架）
> - [three-tile 源码分析](./three-tile.md)（郭江峰，v0.11.10，中文注释，轻量易用）
>
> 本文从架构、投影、LOD、地形、图层、事件、扩展、生态等维度对比二者的异同、侧重点与适用场景。

---

## 1. 总览对比

| 维度 | geo-three | three-tile |
| --- | --- | --- |
| 定位 | 全尺寸三维地理可视化瓦片库 | 轻量级 3D 瓦片地图库 |
| 版本 | 0.1.15 | 0.11.10 |
| 作者 | Tentone | 郭江峰 |
| 注释语言 | 英文 | 中文 |
| 依赖 | peer `three >= 0.120`；`mapbox/martini`（可选） | `three`（R173 级别）；插件：geojson-vt / @mapbox/vector-tile / pbf / lerc 等 |
| 构建 | Rollup（ESM/CJS/d.ts） | Vite + TS，npm workspaces monorepo |
| 包结构 | 单包 `geo-three`（`source/` 子路径可引用） | 三包：`lib`（核心）/ `plugin`（扩展）/ `demo` |
| 地图容器 | `MapView extends THREE.Mesh` | `TileMap extends THREE.Object3D` |
| 瓦片节点 | `MapNode extends THREE.Mesh`（自身即网格） | `Tile extends Object3D` + 内部 `model: Mesh` |
| 渲染驱动 | `onBeforeRender` 每帧自动触发 `lod.updateLOD` | 使用者调用 `map.update(camera)`，`updateInterval=100ms` 节流 |
| 内部投影 | EPSG:900913（Web Mercator，世界=地球周长） | EPSG:3857 / 4326（简化线性），支持中央经线 `lon0` |
| 地图模式 | 5 种：PLANAR / SPHERICAL / HEIGHT / HEIGHT_SHADER / MARTINI | 无"模式"概念；平面投影，球面观感靠 `fakeEarth` 插件 |
| LOD 策略 | 可插拔：LODRaycast（默认）/ LODRadial / LODFrustum / LODFrustumOrthographic | 单一 `distRatio`（相机距/瓦片尺寸）阈值 + 视锥剔除 |
| 并发控制 | 无（所有瓦片即时下载） | 有：`maxThreads=10` + `downloadingThreads` 计数 |
| 事件系统 | 无 | 丰富（TileMapEventMap，见下） |
| 多图层 | 单影像 + 可选单高程 Provider | 多影像 `imgSource[]` 多材质叠加 + 高程 + 矢量 |
| 地形实现 | CPU 网格 / GPU 顶点位移 / RTIN 三种可选 | 规则网格 / RTIN（Worker 解析）+ 动态裙边 |
| 裙边（skirt） | 静态裙边仅平面模式 `MapNodeGeometry`；地形节点无 | 原生动态裙边 `addSkirt`（`2e5/z/z` 高度） |
| 拾取 | GPU/MARTINI 地形用平面代理，无高度 | 射线打真实地形网格，拾取带高度 |
| 缓存 | `childrenCache`（节点保留）、无离线缓存 | 插件 `indexDBCache`（IndexedDB 瓦片缓存） |
| 中国图源 | 无内置（需自配 key 的 Provider） | `mapSource` 内置天地图/高德/腾讯/星图等 13+ |
| 矢量渲染 | 无 | geojson-vt / MVT → Canvas 纹理 |

---

## 2. 架构对比

### 2.1 中枢类：Mesh 容器 vs Object3D 容器

**geo-three**：`MapView extends THREE.Mesh`（`geo-three/source/MapView.ts`）。地图本身是一个可渲染的 Mesh，`root` 是 `MapNode extends Mesh`（`geo-three/source/nodes/MapNode.ts:30` 附近）。节点即网格，没有中间层。

**three-tile**：`TileMap extends THREE.Object3D`（`three-tile/packages/lib/src/map/TileMap.ts`），`rootTile` 是 `Tile extends Object3D`（`three-tile/packages/lib/src/tile/Tile.ts`），内部再挂渲染网格 `model: Mesh`。

```mermaid
flowchart LR
    subgraph geo-three
        G1[MapView Mesh] --> G2[MapNode Mesh ×N]
    end
    subgraph three-tile
        T1[TileMap Object3D] --> T2[Tile Object3D] --> T3[model Mesh]
        T2 --> T4[Tile Object3D] --> T5[model Mesh]
    end
```

**差异点**：
- geo-three 的"节点即网格"更直接，但多图层/卸载重建要直接操作节点本身；
- three-tile 的"容器+model"双层，让 `Tile` 管树结构与状态、`model` 管渲染，多图层（Material[] + geometry group）和热更新（reload/update）更干净。

### 2.2 渲染驱动：自动 vs 显式节流

- geo-three：`MapView.onBeforeRender` 每帧自动调用 `lod.updateLOD`（`MapView.ts:116-119`），**无需使用者干预**，但也没有节流——相机高速移动时 LOD 调度每帧都跑。
- three-tile：使用者调用 `map.update(camera)`（`TileMap.ts:309-326`），内部用 `Clock` 按 `updateInterval=100ms` 节流，防止瓦片调度太频繁；同时事件 `update` 在节流后派发。

**结论**：geo-three 追求"零配置自动响应"；three-tile 追求"可控的调度节奏"。

### 2.3 更新流程对照

| 环节 | geo-three | three-tile |
| --- | --- | --- |
| 谁触发 | renderer 自动（onBeforeRender） | 使用者 `map.update(camera)` |
| 频率控制 | 无 | 100ms 节流 |
| 视锥 | 仅 LODFrustum 类使用 | 每帧根瓦片算一次 `FrustumEx`，全局共享 |
| 兄弟同步 | `nodesLoaded === childrens` 才显示 | `_checkVisible` 全兄弟加载才显示 |
| LOD 判断 | 每节点按策略（射线/距离/视锥） | `distRatio <= LODThreshold` 细分，> 则简化 |

两者在"兄弟瓦片全部加载后才显示父级"这个防破图机制上**完全一致**——这是瓦片地图的共性最佳实践。

---

## 3. 坐标系与投影对比

### 3.1 geo-three：固定 Web Mercator 全球尺度

- 内部坐标固定 EPSG:900913（`UnitsUtils.ts:43` `WEB_MERCATOR_MAX_EXTENT = 20037508.34`）。
- 世界尺寸 = 地球周长（`MapPlaneNode.baseScale = (EARTH_PERIMETER,1,EARTH_PERIMETER)`，`MapPlaneNode.ts:26`）。
- 语义：**真实米制、全球覆盖**，适合叠加真实坐标对象与"地球级"可视化；可直接切 `SPHERICAL` 变成球面。

### 3.2 three-tile：可配置投影 + 中央经线

- `IProjection` 抽象，内置 `ProjMCT`（3857）与 `ProjWGS`（4326 线性），`ProjectFactory.createFromID` 按投影 ID 创建（`three-tile/packages/lib/src/map/projection/ProjectFactory.ts:18-31`）。
- **中央经线 `lon0`**：`BaseProjection.getTileXWithCenterLon`（`BaseProjection.ts:39-48`）对瓦片 X 坐标做平移+回绕，使"中国居中"（`lon0=90`）地图无缝拼接。
- 语义：**面向国家/区域制图**，平面尺度可调（3857 用 2πR，4326 用每度 100km），配合 `tileBoundsClip` 裁掉地图边界外数据。

### 3.3 意义差异

| | geo-three | three-tile |
| --- | --- | --- |
| 世界原点语义 | 地球中心，全球一个连续平面/球 | 地图局部平面，可由 lon0 定位到任意经度 |
| 中国居中 | 不支持（固定 0 经度居中） | 原生支持（lon0=0/90/-90） |
| 球面 | 原生 `SPHERICAL` | 无原生，靠 `fakeEarth` 伪装 |
| 坐标系扩展 | 固定 | `IProjection` 可扩展 |

---

## 4. LOD 算法对比

### 4.1 geo-three：策略化、多算法

`LODControl` 接口 + 4 种实现（见 [geo-three.md §6](./geo-three.md#6-lod-控制系统)）：

- `LODRaycast`（默认）：屏幕投影占比阈值（`thresholdUp=0.6` / `thresholdDown=0.15`），精准但随机抖动；
- `LODRadial`：距离阈值随 zoom 归一；
- `LODFrustum`：视锥剔除 + 距离；
- `LODFrustumOrthographic`：正交相机按像素/米比查表。

**特点**：算法可插拔、启发式参数多、面向不同相机类型（透视/正交）分别优化。

### 4.2 three-tile：单一几何误差比

- 核心量 `distRatio = distCamera / sizeInWorld`（`Tile.ts:89-95`），视锥内 ×0.8、视锥外 ×2；
- 阈值 `LODThreshold = 1`（`TileMap.ts:181`），配合 `minLevel=2` / `maxLevel`；
- `FrustumEx.intersectsBox` 先剔除视锥外瓦片；
- Martini 地形另有 `maxErrors[z]` 误差表（`geometry/sse.ts`），决定每个层级网格逼近误差。

**特点**：单一公式 + 参数少、易调；不区分正交/透视；靠节流与并发控制稳住性能。

### 4.3 对照

| | geo-three | three-tile |
| --- | --- | --- |
| 算法数量 | 4 种可切换 | 1 种 |
| 屏幕占比 | 射线采样（LODRaycast） | 无（用距离比近似） |
| 正交支持 | 专用 LODFrustumOrthographic | 无专门处理 |
| 参数暴露 | 阈值/射线数/距离等多项 | `LODThreshold` + 视锥 |
| 抖动 | LODRaycast 有随机抖动 | 无抖动（确定性） |

---

## 5. 地形与几何对比

### 5.1 地形方案

**geo-three** 提供三种地形：
1. `MapHeightNode`（CPU）：17×17 网格，逐像素采样高度（`MapHeightNode.ts:37` geometrySize=16）；
2. `MapHeightNodeShader`（GPU）：256 网格，顶点着色器位移（`MapHeightNodeShader.ts:34,65-98`）；
3. `MapMartiniHeightNode`（RTIN）：mapbox/martini，`meshMaxError=10`（`MapMartiniHeightNode.ts:65`），按误差自适应网格。

**three-tile** 提供两种：
1. 规则网格（Worker 解析 DEM → 顶点）；
2. RTIN（`maxErrors[z]` 误差表，`geometry/sse.ts`），通过 `TileGeometry.setData(data, z, martini)` 切换（`TileGeometry.ts:35-48`）。

### 5.2 裙边

| | geo-three | three-tile |
| --- | --- | --- |
| 平面模式 | `MapNodeGeometry.buildSkirt` 静态裙边（默认深度 10.0） | 无（平面无接缝问题） |
| 地形模式 | 无裙边 | 原生动态裙边 `addSkirt`，高度 `2e5/z/z`（`TileGeometry.ts:21`），随层级自动缩放 |

**关键差异**：three-tile 地形瓦片有动态裙边直接堵住接缝漏光；geo-three 地形节点没有裙边，接缝主要靠 LOD 层级差控制。

### 5.3 拾取精度

- geo-three：`HEIGHT_SHADER` 的 `raycast` 临时换成 `MapPlaneNode.geometry`（平面代理，`MapHeightNodeShader.ts:170-180`），**拾取无高度**；
- three-tile：射线打真实地形网格（`getLocalInfoFromRay`，`map/util.ts:21-35`），**拾取带经纬度+高度**。

---

## 6. 图层、数据源与矢量对比

### 6.1 影像图层

- geo-three：`MapView` 一个 `provider` 一份影像；多图层需自建多个 MapView 或用多材质技巧。
- three-tile：`imgSource: ISource[]` **原生多影像叠加**，瓦片 Mesh 用多 group + `Material[]`（`TileLoader.ts:92-158`）。

### 6.2 高程源

- geo-three：影像与高程分离的独立 `heightProvider`，两种 provider 需自行配套。
- three-tile：`demSource` 单独配置，与影像源平行；且支持 4 种 dataType（image / terrain-rgb / lerc / dem）。

### 6.3 矢量数据

- geo-three：无。
- three-tile：`geojsonLoader`（geojson-vt）、`mvtLoader`（@mapbox/vector-tile），渲染成 Canvas 纹理进入同一瓦片管线，还带样式（分图层颜色/线宽/填充，`VectorTileRender`）。

### 6.4 数据源生态

- geo-three：9 个 Provider（OSM/Bing/Google/Here/MapBox/MapTiler/OpenMapTiles/Debug/HeightDebug），主要面向海外源与自定义。
- three-tile：13+ 地图源插件，**中国区源占大头**（天地图 4326、高德、腾讯、星图、ArcGIS lerc 高程等），对国内业务更友好。

---

## 7. 事件与交互对比

### 7.1 事件系统

| | geo-three | three-tile |
| --- | --- | --- |
| 事件能力 | 无 | `TileMapEventMap` 全量：update / ready / tile-created / tile-loaded / tile-unload / tile-visible-changed / projection-changed / source-changed / loading-start / loading-progress / loading-error / loading-complete / parsing-end |
| 派发方式 | — | `attachEvent`（`map/util.ts:61-106`）把 LoadingManager 与瓦片事件统一转发到 map |
| 进度感知 | 无法感知 | 完整加载进度 |

### 7.2 交互

- geo-three：无内置交互；示例需手动设相机位置。
- three-tile：`GLViewer` 提供渲染器/相机/`TileMapControls`（OrbitControls 扩展，MAP/ORBIT 模式）+ `flyTo`/`flyToObject` 缓动；`limitCameraHeight` 等插件进一步约束相机行为。

### 7.3 拾取

两库都能射线拾取得到经纬度；差异在**是否带地形高度**（见 §5.3）。

---

## 8. 扩展机制对比

| | geo-three | three-tile |
| --- | --- | --- |
| 影像扩展 | 实现 `MapProvider` | 实现 `ISource`（URL 模板）+ 复用 image 加载器 |
| 高程扩展 | 实现 `MapProvider`（高度图） | 实现 `ITileGeometryLoader` + `registerDEMLoader` |
| LOD 扩展 | 继承 `LODControl` | 无（改 `LODThreshold` 参数） |
| 节点扩展 | 继承 `MapNode`（`createChildNodes`/几何自定） | 继承 `Tile` / 自定义 `ITileMaterialLoader` |
| 功能扩展 | 无插件体系，靠继承 | 插件包 `three-tile/plugin`，`registerImgLoader`/`registerDEMLoader` 注册 |

**geo-three 的可扩展点在"类继承"**（Provider/Node/LODControl 三接口），框架味道更重；
**three-tile 的可扩展点在"加载器注册表"**（`LoaderFactory`），插件味道更重，业务侧扩展成本更低。

---

## 9. 异同点总结

### 9.1 共同点

1. **都是 Three.js 瓦片地图**：四叉树瓦片金字塔、按视角动态加载/卸载。
2. **Web Mercator 系**：都基于 Web Mercator 瓦片切片规则（XYZ），瓦片子坐标位置偏移 ±0.25、缩放 ×0.5 完全一致。
3. **兄弟瓦片同步机制**：父级要等 4 个（或 2 个）子瓦片全部加载才显示，防破图（geo-three `nodesLoaded === childrens`；three-tile `_checkVisible`）。
4. **terrain-rgb 高程解码**：都用 `(r*65536+g*256+b)*0.1-10000` 之类的公式从高度图取高程。
5. **可选 RTIN**：都集成了 mapbox/martini（geo-three `MapMartiniHeightNode`；three-tile `TileGeometry.setData` + `maxErrors`）。
6. **影像即纹理**：瓦片数据下载后转 `CanvasTexture` 直接贴到网格。

### 9.2 主要差异

| # | 维度 | geo-three | three-tile |
| --- | --- | --- | --- |
| 1 | 内核风格 | 框架式（继承三接口） | 库式（配置 + 插件） |
| 2 | 坐标系 | 固定全球 Web Mercator | 可配置投影 + 中央经线 |
| 3 | 球面 | 原生 SPHERICAL | fakeEarth 伪装 |
| 4 | LOD | 多算法可插拔 | 单一 distRatio |
| 5 | 并发 | 无 | maxThreads + 节流 |
| 6 | 事件 | 无 | 全量事件 |
| 7 | 地形裙边 | 仅平面静态 | 动态原生 |
| 8 | 多图层 | 需自组 | 原生多材质 |
| 9 | 矢量 | 无 | GeoJSON/MVT |
| 10 | 中国图源 | 无 | 内置 |
| 11 | 离线缓存 | 无 | IndexedDB 插件 |

---

## 10. 适用场景与选型建议

### 10.1 选 geo-three 的场景

- **全球/球面可视化**：需要真正"地球仪"式的球面地图（SPHERICAL 模式）。
- **科研/教学/实验**：想研究瓦片 LOD、三种地形方案（CPU/GPU/RTIN）的原理与对比。
- **与 Three.js 深度混编**：地图对象就是 Mesh，需要精确叠加真实米制坐标的 3D 对象（如卫星轨道、雷达罩、建筑体块）。
- **高度可定制**：愿意自己写 Provider、Node、LODControl，接受"框架有接口、无配套"的形态。
- **海外数据源为主**：OSM/Bing/Google/MapBox 等。

### 10.2 选 three-tile 的场景

- **业务化三维地图**：要快速上线，希望开箱即用（GLViewer + TileMap + 地图源）。
- **中国区地图**：天地图/高德/腾讯/星图等国内源、中国居中（lon0=90）。
- **多图层 + 矢量叠加**：影像底图 + 注记 + 行政区划（GeoJSON/MVT）组合展示。
- **需要工程化能力**：加载进度事件、瓦片生命周期、IndexedDB 离线缓存、动态裙边、相机约束。
- **已有 Three.js 项目**：`three-tile` 以 `Object3D` 形式加入，与现有场景共存容易。

### 10.3 决策矩阵

| 你的需求 | 推荐 |
| --- | --- |
| 真球面地球仪 | geo-three（SPHERICAL） |
| 中国居中、国内图源 | three-tile |
| 全球大尺度、真实米制 | geo-three |
| 城市/区域业务地图 | three-tile |
| 研究 LOD/地形原理 | geo-three（多算法 + 三地形对照） |
| 快速交付、进度条/缓存 | three-tile |
| 与 Cesium 式大场景混编 | geo-three |
| 与既有 three.js 工程整合 | three-tile |
| 矢量边界/注记叠加 | three-tile |
| 离线缓存 | three-tile（indexDBCache） |

### 10.4 一句话结论

> **geo-three 是"地图框架"，侧重全球尺度、球面与地形算法实验，适合想做深度定制和研究的开发者；three-tile 是"地图引擎+插件生态"，侧重易用、中国区图源、多图层与业务工程化，适合想快速把 3D 地图集成进项目的人。** 若你的核心诉求是"中国地图 + 快速集成 + 业务功能"，three-tile 几乎是更优解；若你要"全球真实尺度 + 球面 + 深控细节"，选 geo-three。

---

## 相关文档

- [geo-three 源码分析](./geo-three.md)
- [three-tile 源码分析](./three-tile.md)
