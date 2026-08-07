# three-tile 源码分析

> 轻量级、易用的 Three.js 3D 瓦片地图库（郭江峰，v0.11.10）
>
> 对应源码目录：`three-tile/`（npm workspaces monorepo：`packages/lib` 核心 + `packages/plugin` 插件 + `packages/demo` 演示）。本文所有结论均标注源码 `文件路径:行号`，可对照验证。

---

## 1. 概述

`three-tile` 是一个专注于**易用性与可扩展性**的 Three.js 瓦片地图库。它不追求"一个库解决所有问题"，而是把核心渲染（瓦片四叉树、动态 LOD、多图层加载）做扎实，把一切外围能力（场景管理、相机控制、各类数据源、后处理、缓存、中国区图源）放进**插件体系**按需启用。

| 项目 | 内容 |
| --- | --- |
| 版本 | `0.11.10`（`three-tile/packages/lib/package.json`） |
| 作者 | 郭江峰 |
| 依赖 | 核心仅依赖 `three`（R173 级别 API）；插件额外依赖 `@mapbox/vector-tile`、`geojson-vt`、`pbf`、`lerc`、`tween` 等 |
| 构建 | Vite + TypeScript，npm workspaces monorepo |
| 包入口 | 核心 `three-tile`（lib），扩展 `three-tile/plugin`（plugin）；`packages/lib/src/index.ts` 为全部导出 |
| 注释语言 | 中文 |

**定位概括**：`three-tile` 是"**地图引擎内核 + 业务插件**"架构。核心库只负责 `TileMap`（地图容器）、`Tile`（瓦片）、加载器注册、投影换算与事件；GLViewer（渲染器/相机/控制/动画循环）、地图源集合、矢量渲染、离线缓存等全部以插件形式提供。使用者拿到手的是"开箱即用的三维地图"，并且可以像搭积木一样组合插件。

---

## 2. 项目结构

```
three-tile/                         # monorepo 根（npm workspaces）
├── packages/
│   ├── lib/                        # 核心库（three-tile 包）
│   │   └── src/
│   │       ├── index.ts            # 统一导出 + 内置加载器自动注册
│   │       ├── map/                # 地图层
│   │       │   ├── TileMap.ts      # 核心类：地图容器
│   │       │   ├── TileMapEventMap.ts
│   │       │   ├── TileMapLoader.ts# 带投影的瓦片加载器
│   │       │   ├── util.ts         # 拾取 / 事件绑定
│   │       │   └── projection/     # 投影体系
│   │       │       ├── BaseProjection.ts / ProjectFactory.ts
│   │       │       ├── ProjMCT.ts  # 3857 Web Mercator
│   │       │       └── ProjWGS.ts  # 4326 线性投影
│   │       ├── tile/               # 瓦片层
│   │       │   ├── Tile.ts         # 瓦片节点（Object3D + 内部 model Mesh）
│   │       │   ├── util.ts         # LODEvaluate / createChildren
│   │       │   ├── FrustumEx.ts    # 视锥扩展（计算 8 个角点）
│   │       │   └── ITileLoader.ts
│   │       ├── loader/             # 加载管线
│   │       │   ├── TileLoader.ts   # 瓦片加载主流程（多材质组装）
│   │       │   ├── LoaderFactory.ts# 加载器注册表
│   │       │   ├── util.ts         # getSafeTileUrlAndBounds / tileBoundsClip
│   │       │   ├── TileMaterialLoader.ts / TileGeometryLoader.ts
│   │       │   ├── tileImageLoader/   # 影像（dataType="image"）
│   │       │   ├── terrainRGBLoader/  # terrain-rgb 高程（Worker 解析）
│   │       │   ├── terrainLercLoader/ # ArcGIS Lerc 高程
│   │       │   └── terrainDEMLoader/  # DEM 高程
│   │       ├── source/             # 数据源
│   │       │   ├── ISource.ts / TileSource.ts
│   │       ├── geometry/           # 几何
│   │       │   ├── TileGeometry.ts # PlaneGeometry 扩展 + skirt
│   │       │   ├── utils.ts        # DEM→网格 / 法线 / 索引
│   │       │   ├── skirt.ts        # 动态裙边
│   │       │   └── sse.ts          # Martini 各层级误差表
│   │       └── material/           # 材质
│   │           ├── TileMaterial.ts # MeshStandardMaterial
│   │           ├── vectorTileRenderer/ # 矢量渲染
│   │           └── shader/         # TileShaderMaterial（已废弃）
│   ├── plugin/                     # 插件包（three-tile/plugin）
│   │   └── src/
│   │       ├── index.ts            # 全部插件导出
│   │       ├── GLViewer/           # BaseViewer + GLViewer + TileMapControls
│   │       ├── mapSource/          # 13+ 地图源
│   │       ├── geojsonLoader/ mvtLoader/
│   │       ├── elevationLoader/    # 高程着色 / 等高线
│   │       ├── indexDBCache/ groundGroup/ limitCameraHeight/
│   │       ├── compass/ fakeEarth/ fog/ debugLoader/ logoLoader/
│   │       ├── normalLoder/ wireframeLoader/ singleImageLoader/ singleTifDEMLoader/
│   │       └── postprocessing/ backgroundLoader/ utils/
│   └── demo/                       # 演示（main.ts 组合全部插件）
└── package.json
```

---

## 3. 核心架构

### 3.1 类关系总览

```mermaid
classDiagram
    class THREE.Object3D
    class TileMap {
        +rootTile: Tile
        +loader: TileMapLoader
        +projection: IProjection
        +imgSource / demSource
        +minLevel = 2 / maxLevel
        +LODThreshold = 1
        +up = (0,0,1)
        +update(camera)
        +geo2map / map2geo / geo2world / world2geo
        +getLocalInfoFromGeo/World/Screen
        +reload() / dispose()
    }
    class Tile {
        +model: TileMesh
        +distRatio
        +_inFrustum / _needsLoad
        +update(camera, parentInfo)
        +LOD() / _checkVisible() / _startLoad()
        +unload() / reload()
    }
    class TileLoader {
        +maxThreads = 10
        +downloadingThreads
        +load(coord) / update(coord)
        +manager: TileLoadingManager
    }
    class LoaderFactory {
        +registerMaterialLoader / registerGeometryLoader
        +getMaterialLoader / getGeometryLoader
    }
    class ITileMaterialLoader
    class ITileGeometryLoader
    class IProjection
    class ProjMCT
    class ProjWGS

    TileMap --|> THREE.Object3D
    TileMap *-- Tile : rootTile
    TileMap *-- TileMapLoader : loader
    TileMap *-- IProjection : projection
    Tile --|> THREE.Object3D
    Tile *-- TileMesh : model
    TileLoader *-- LoaderFactory : 使用注册表
    LoaderFactory ..> ITileMaterialLoader : 注册/获取
    LoaderFactory ..> ITileGeometryLoader : 注册/获取
    IProjection <|-- ProjMCT
    IProjection <|-- ProjWGS
```

### 3.2 `TileMap extends Object3D`

`TileMap` 是地图的**场景容器与调度中枢**（`three-tile/packages/lib/src/map/TileMap.ts`）：

- 继承 `Object3D`，可直接 `scene.add(map)`；`up.set(0, 0, 1)`（234 行）让地图平面默认位于 XZ 平面。
- 持有 **`rootTile`**（一个 `Tile`，地图四叉树的根）、**`loader`**（`TileMapLoader`）、**`projection`**（投影对象）。
- **`imgSource`**：影像数据源数组（可叠加多个图层）；setter 会把第一个 source 的投影 ID 设为地图投影（142-159 行）。
- **`demSource`**：可选高程数据源。
- **`lon0`**：中央经线（getter/setter，100-113 行），通过 `ProjectFactory.createFromID(projectionID, lon0)` 创建投影。
- **`_resize`**（280-287 行）：把根瓦片缩放到 `projection.mapWidth / mapHeight / mapDepth`，即地图的物理世界尺寸由投影决定。
- **坐标换算**：`geo2map/map2geo/geo2world/world2geo`（366-407 行）、`getLocalInfoFromGeo/World/Screen`（414-436 行）。
- **`getTileCount()`**（448-469 行）：统计当前瓦片总数（含各层级），用于调试/监控。
- **`reload()` / `dispose()`**：整树重建 / 释放。

### 3.3 渲染循环驱动：`update(camera)`

与 geo-three 的 `onBeforeRender` 不同，three-tile 由使用者**显式驱动**，并做了**时间节流**（`TileMap.ts:309-326`）：

```ts
update(camera) {
    // 用 Clock 测量距上次更新的时间
    if (this._clock.elapseTime > this.updateInterval / 1000) {   // updateInterval 默认 100ms
        this._clock.getElapsedTime();
        this.rootTile.update(camera, { ... });
        this.dispatchEvent({ type: "update", delta });
    }
}
```

- `updateInterval = 100`（71 行）：每 **100ms** 最多更新一次瓦片树。相机快速移动时不会每帧都重建树，而是以 10fps 的节奏调度，给下载/解析留出时间，避免 CPU 被瓦片调度占满。
- 真正的逐帧渲染（renderer.render）仍然每帧执行，只是**树的调度**被节流。

### 3.4 瓦片结构：`Tile extends Object3D` + 内部 `model`

每个瓦片是一个 `Tile extends Object3D`（`three-tile/packages/lib/src/tile/Tile.ts`），内部再挂一个真正的渲染网格 `model: TileMesh`（`Tile.ts` 中 `model = new Mesh()`）。

这种"**容器 + 网格**"双层的意义：
- `Tile` 负责树结构（子瓦片、LOD、加载状态、事件）；
- `model` 负责渲染（geometry + material[]），可整体卸载/重建而不影响树的父子关系；
- 多图层时 `model` 是**多材质 Mesh**（geometry 有多个 group，每个 group 对应一个图层材质，见 `TileLoader.ts:92-158`）。

---

## 4. 坐标系与投影

three-tile 把投影抽象为 `IProjection` 接口（`map/projection/`），内置两种实现，并支持**中央经线偏移**以面向中国/区域制图。

### 4.1 `ProjMCT` — Web Mercator（EPSG:3857）

`three-tile/packages/lib/src/map/projection/ProjMCT.ts`：

- `mapWidth = 2 * Math.PI * 6378137`（17 行），即 WGS84 长半轴 × 2π ≈ 40075 km。
- `project(lon, lat)`（27-33 行）：`x = (lon - lon0) * PI/180`，`y = log(tan(...))` 标准 Web Mercator 公式；**经度先减去中央经线 `lon0`**。
- `unProject`（42-49 行）：反向变换后**加回 `lon0`**。

### 4.2 `ProjWGS` — 经纬度线性投影（EPSG:4326）

`three-tile/packages/lib/src/map/projection/ProjWGS.ts`：

- `mapWidth = 36000 * 1000`，`mapHeight = 18000 * 1000`（16-19 行），即把经纬度线性放大（每度 100km）。
- `x = (lon - lon0) * 100 * 1000`（21 行）。这是一个**等距圆柱投影**的简化，适合国界/政区等"不太在意面积形变、只要经纬度直读"的场景（如天地图 4326 源）。

### 4.3 中央经线 `lon0` 与瓦片换行

`BaseProjection`（`three-tile/packages/lib/src/map/projection/BaseProjection.ts`）：

- 默认 `lon0 = 0`（22-24 行）；插件 `mapSource` 常设为 `lon0: 90`（中国居中）。
- **`getTileXWithCenterLon(x, z)`**（39-48 行）：`x + round((n/360) * lon0)`，把标准 XYZ 瓦片 X 坐标按中央经线平移并**做模运算换行**——这是"以中国为中心"的地图能正常拼接的关键：瓦片 x 号整体偏移 `lon0/360` 圈，越界的 x 回绕到另一侧。
- `getProjBoundsFromLonLat`（70-79 行）、`getProjBoundsFromXYZ`（89-101 行）、`getLonLatBoundsFromXYZ`（103-108 行）：在投影坐标与经纬度之间换算瓦片范围，供加载器裁剪与拾取使用。

### 4.4 `ProjectFactory`

`three-tile/packages/lib/src/map/projection/ProjectFactory.ts:18-31`：`createFromID(id, lon0)` 根据 `"3857"` 或 `"4326"` 返回 `ProjMCT`/`ProjWGS`。地图投影由首个影像源（`imgSource[0].projectionID`）决定。

---

## 5. 瓦片四叉树与动态 LOD

### 5.1 `Tile.update` 单帧流程

每个瓦片的更新集中在 `Tile.update(camera, parentInfo)`（`three-tile/packages/lib/src/tile/Tile.ts:213-254`），自顶向下递归：

```mermaid
flowchart TD
    A[update 进入瓦片] --> B{是根瓦片?}
    B -- 是 --> C[根瓦片计算一次视锥 FrustumEx + 相机世界位]
    B -- 否 --> D[沿用父瓦片传入的视锥/相机位]
    C --> E
    D --> E[瓦片中心世界坐标]
    E --> F{视锥内? frustum.intersectsBox bbox}
    F -- 否 --> G[distRatio *= 2, 进入 LOD 判断]
    F -- 是 --> H[distRatio 正常计算]
    G --> I{_needsLoad? 需要下载/更新}
    H --> I
    I -- 是 --> J[_startLoad / _startModify]
    I -- 否 --> K{LODEvaluate 决策}
    K -- create --> L[createChildren 生成子瓦片]
    K -- remove --> M[unload 释放子瓦片]
    L --> N[递归子瓦片 update]
    M --> N
```

关键实现点：

- **视锥共享**：根瓦片只算一次 `FrustumEx` 与相机世界位置，子瓦片复用（`Tile.ts:214-218`）。
- **视锥测试**：`_inFrustum = frustum.intersectsBox(this.getBBox())`——用瓦片的包围盒做粗粒度剔除。
- **`distRatio`**（89-95 行）是 LOD 的核心量：

```ts
distRatio = distCamera / sizeInWorld;        // 相机距离 ÷ 瓦片世界尺寸
this._distRatio = this._inFrustum ? distRatio * 0.8 : distRatio * 2;
```

  视锥内的瓦片阈值**放宽 0.8 倍**（更易细分），视锥外的**收紧 2 倍**（更快简化），把计算资源让给可见区域。
- **`_needsLoad`**（132-156 行）：决定是否下载/更新数据，条件包括：
  - `downloadingThreads < maxThreads`（并发没满）；
  - 没有 model（尚未加载）或 `dirty`（数据源变化需要更新）且 `_inFrustum`；
  - 父瓦片不是 dirty。

### 5.2 LOD 决策：`LODEvaluate`

`three-tile/packages/lib/src/tile/util.ts:25-40`：

```ts
// leaf（无子瓦片）且层级 < maxLevel 且 distRatio <= threshold → create（细分）
if (leaf && z < maxLevel && distRatio <= LODThreshold)  action = LODAction.create;
// 非 leaf 且层级 >= minLevel 且 distRatio > threshold → remove（简化）
else if (!leaf && z >= minLevel && distRatio > LODThreshold) action = LODAction.remove;
```

- `LODThreshold` 默认 **1**（`TileMap.ts:181`）：相机距离与瓦片尺寸之比小于 1 就细分（瓦片在屏幕上足够大），大于 1 就简化。
- `minLevel = 2` 默认（`TileMap.ts:79`）：至少细分到第 2 级，避免根节点太粗糙。
- `LODAction` 枚举：`none / create / remove`（`util.ts:11-15`）。

### 5.3 创建子瓦片：`createChildren`

`three-tile/packages/lib/src/tile/util.ts:67-96`：

- **4326 投影的根瓦片只有 2 个子瓦片**（按经度切分：东/西半球），其余都是 4 个子瓦片；
- 子瓦片位置偏移 ±0.25、缩放 ×0.5（在父瓦片局部坐标系），与 geo-three 的 `MapPlaneNode.createChildNodes` 一致（都是 Web Mercator 瓦片金字塔的坐标几何）。

### 5.4 兄弟瓦片同步：`_checkVisible`

`three-tile/packages/lib/src/tile/Tile.ts:297-315`：父瓦片要等**所有兄弟瓦片都加载完成**才整体显示（类似 geo-three 的 `nodesLoaded === childrens`）。避免出现"一个洞里只有 1/4 有图"。

### 5.5 资源释放

- `_startLoad` / `_startModify`（321-360 行）：对 `model` 执行 `loader.load / loader.update`。
- `reload(dirty)`（367-378 行）：标记整树重建。
- `unload` / `unloadModel` / `unloadSubTiles`（384-419 行）：递归 `dispose()` 纹理、材质、几何体，并把瓦片从场景中移除。

---

## 6. 加载管线

### 6.1 `TileLoader.load/update`

`three-tile/packages/lib/src/loader/TileLoader.ts`：

- `bounds` 默认 `[-180, -85, 180, 85]`（22 行）；`maxThreads = 10`（30 行）；维护 `downloadingThreads` 计数器做并发控制。
- **`load(coord)`**（92-158 行）：
  1. 对 `imgSource[]` 中每个数据源调用材质加载器 `TileMaterialLoader.load`，得到 `Material[]`；
  2. 对 `demSource` 调用几何加载器 `TileGeometryLoader.load`，得到 geometry；
  3. 组装 `Mesh`：geometry 上 `clearGroups(); addGroup(0, Infinity, i)` 为每个图层建一个 group（`TileLoader.ts:92-158`），实现**多图层多材质**。
- **`update(coord, tileMesh)`**（`TileLoader.ts` 后半）：数据源变化时更新已加载瓦片。

### 6.2 加载器注册表 `LoaderFactory`

`three-tile/packages/lib/src/loader/LoaderFactory.ts:16-83`：

- 两张注册表：`demLoaderMap`（几何/高程加载器）、`imgLoaderMap`（影像/材质加载器），key 是 `dataType`。
- `registerMaterialLoader / registerGeometryLoader / getMaterialLoader / getGeometryLoader / getLoaders`。
- 共享同一个 `TileLoadingManager`（`manager: new TileLoadingManager()`），用于事件广播（onStart/onLoad/onProgress/onError/onParseEnd）。

### 6.3 内置加载器（`index.ts:99-111` 自动注册）

| dataType | 加载器 | 职责 |
| --- | --- | --- |
| `image` | `TileImageLoader`（`loader/tileImageLoader/TileImageLoader.ts`） | 影像图：`ImageLoader` + `texture.colorSpace = SRGBColorSpace`；父瓦片裁剪（见 6.5） |
| `terrain-rgb` | `TerrainRGBLoader`（`loader/terrainRGBLoader/TerrainRGBLoader.ts`） | terrain-rgb 高程，Web Worker 解析 |
| `lerc` | `TerrainLercLoader`（`loader/terrainLercLoader/`） | ArcGIS Lerc 高程 |
| `dem` | `TerrainDEMLoader`（`loader/terrainDEMLoader/`） | 通用 DEM |

### 6.4 Web Worker 高程解析

`TerrainRGBLoader`（`loader/terrainRGBLoader/TerrainRGBLoader.ts`）：

- `THREADSNUM = 10`，使用 three.js 示例里的 `WorkerPool`；
- `targetSize = clamp((z + 2) * 3, 2, 64)`（49 行）：目标网格尺寸随 zoom 增长（低层 2×2，高层 64×64）；
- 通过 `parse.worker?worker&inline` 把解析代码打包进 Worker，主线程只收结果——**高程解析不阻塞主线程**。

### 6.5 数据安全获取：`getSafeTileUrlAndBounds` / `tileBoundsClip`

`three-tile/packages/lib/src/loader/util.ts`：

- **`getSafeTileUrlAndBounds`**（34-67 行）：当请求层级 `z > source.maxLevel` 时，自动退回到数据源能提供的最大层级瓦片，并计算需要**裁剪的子区域**（`clipBounds`）。
- **`getSubImage`**（75-82 行）、**`getMaxLevelTileAndBounds`**（84-97 行）：配合实现"父瓦片 → 裁剪子图"。
- **`tileBoundsClip`**（106-161 行）：用 `canvas` 的 `destination-in` 合成把地图边界外的区域裁成透明（`_projectionBounds` 之外的内容不显示）。这对"中央经线偏移 + 全球数据源"尤其重要——保证中国居中时地图边缘不出现重复贴图。

### 6.6 抽象加载器基类

- `TileMaterialLoader`（`loader/TileMaterialLoader.ts`）：`load()` 里 `createMaterial()`（默认克隆一份 `TileMaterial`）、设置 `transparent/opacity`（来自 source）、`getSafeTileUrlAndBounds` 取 URL 与裁剪范围，`doLoad` 下载纹理；`dispose` 监听器负责关闭 `ImageBitmap` 并释放纹理（74-83 行）。
- `TileGeometryLoader`（`loader/TileGeometryLoader.ts`）：`load()` 里同样先 `getSafeTileUrlAndBounds`，`doLoad` 返回 `TileGeometry`，最后 `LoaderFactory.manager.parseEnd(geometry)`（38 行）广播解析完成事件。

---

## 7. 数据源（Source）

### 7.1 `ISource` / `TileSource`

`three-tile/packages/lib/src/source/ISource.ts` 定义 `ProjectionType = "3857" | "4326"`；`TileSource`（`source/TileSource.ts`）实现具体数据源：

- `dataType = "image"`（决定用哪个加载器）；
- URL 模板支持占位符：`{x}{y}{z}{s}{bbox}`（`getUrl` 93-106 行，`strTemplate` 正则 `/\{ *([\w_-]+) *\}/g` 137-147 行）；
- `subdomains`：子域名轮换（`{s}`）；
- `isTMS`：为 `true` 时 Y 轴翻转（兼容 TMS 切片规则）；
- `opacity = 1.0`、`transparent = true`：图层透明度；
- `bounds` / `_projectionBounds`：数据源覆盖范围（经纬度 / 投影坐标），供 `tileBoundsClip` 与 `_checkBounds` 过滤；
- `static create(options)` 工厂方法。

### 7.2 插件 `mapSource` 提供的地图源

`three-tile/packages/plugin/src/mapSource/`（见 `demo/src/mapSource.ts` 的实际配置，13+ 种）：

| 源 | 类型 | 说明 |
| --- | --- | --- |
| MapBox | 影像/terrain-rgb | style mapbox.satellite、terrain-rgb（含 martini） |
| 中科星图 ZKXT | 影像/高程 | img/cia/terrain_rgb（webp） |
| MapTiler | 影像 | 通用 |
| Stadia | 影像 | 通用 |
| 天地图 TDT | 影像/注记/边界 | `projectionID: "4326"`（经纬度直投） |
| Bing | 影像 | 全球影像 |
| 高德 GD | 影像/注记 | styles `"6"`（影像）/`"8"`（路网注记） |
| ArcGIS | 影像/边界/Lerc 高程 | World_Imagery + World_Boundaries + ArcGisDemSource（lerc） |
| 腾讯 TX / Google / VirtualEarth | 影像 | 通用 |
| debug / wireframe | 调试 | 测试用 |
| single-image / single-tif | 本地单图 | qinling.png / qinling.tif / dem.tif |
| MVT / GeoJSON | 矢量 | maptiler v3-openmaptiles / aliyun datav 国省市边界 |
| WMS | 服务 | WMS 切片 |

每个地图源本质上是一个配置好的 `TileSource`（或 MVT/GeoJSON 专属 source），体现了"数据源即配置"的设计。

---

## 8. 几何与地形

### 8.1 `TileGeometry extends PlaneGeometry`

`three-tile/packages/lib/src/geometry/TileGeometry.ts`：

- `setAttribes`：为网格附加高度等属性，**`skirtHeight = z === 0 ? 0 : 2e5 / z / z`**（21 行）——裙边高度随层级按 `1/z²` 衰减（低层瓦片尺度大、高度差大，需要更深的裙边；高层瓦片扁平，裙边趋近 0）。
- `setData(data, z, martini)`（35-48 行）：
  - `martini` 为真时用 `tile.getGeometryData(maxErrors[z] || 0)` 走 RTIN 自适应网格；
  - 否则按规则网格生成。

### 8.2 DEM → 网格

`three-tile/packages/lib/src/geometry/utils.ts`：

- `getGeometryDataFromDem`（14-28 行）：把 DEM 数据组织成顶点数据。
- `getAttributes`（37-69 行）：顶点 x/y 归一化到 `[-0.5, 0.5]`，z = 高程。
- `getGridIndices`（78-102 行）：规则网格的三角形索引。
- `getNormals`（111-164 行）：按顶点法线算法生成法线（可上 GPU）。

### 8.3 动态裙边 `addSkirt`

`three-tile/packages/lib/src/geometry/skirt.ts`（移植自 loaders.gl）：

- `getOutsideEdgesFromTriangles`（102-141 行）：提取网格外边界边；
- `addSkirt`（57-95 行）：对每条外边界边生成 2 个裙边顶点 + 2 个三角形，向下延伸到 `skirtHeight`。

**这是 three-tile 与 geo-three 在地形处理上的显著差异**：three-tile 原生内置动态裙边，直接解决高层级瓦片之间的接缝漏光问题；geo-three 的 `MapNodeGeometry` 也有静态裙边，但只用于平面模式，地形节点没有。

### 8.4 Martini RTIN 误差表

`three-tile/packages/lib/src/geometry/sse.ts`：`maxErrors` 按 zoom 定义允许的最大网格误差：

```
zoom  0:7000  1:6000  2:5000  3:4000  4:3000  5:2500  6:2000  7:1500
      8:800   9:500  10:200  11:100  12:40   13:12   14:5    15:2
     16:1    17+:0
```

误差随 zoom 指数下降——低层地形用粗网格，高层用细网格逼近真实地形，兼顾精度与三角形数量。

---

## 9. 材质与渲染

### 9.1 `TileMaterial`：MeshStandardMaterial

`three-tile/packages/lib/src/material/TileMaterial.ts`：`TileMaterial extends MeshStandardMaterial`，默认 `transparent: false, side: FrontSide`。支持 PBR 光照、雾、阴影，与 Three.js 标准渲染管线完全一致。

### 9.2 多图层多材质

瓦片的 `model` 是 `Mesh<BufferGeometry, Material[]>`，geometry 有多个 group（`TileLoader.ts` 中 `clearGroups(); addGroup(0, Infinity, i)`），每个图层一个 `Material`。**多影像叠加靠"多材质 + 多 group"实现**，而不是 shader 混合（早期曾尝试自定义着色器与 Canvas 混合方案，均因灵活性/接缝问题放弃，见 `material/shader/TileShaderMaterial.ts` 的注释说明）。

### 9.3 `TileShaderMaterial`（已废弃）

`material/shader/TileShaderMaterial.ts`：早期方案，用自定义 lambert shader + `map1` 多纹理混合 + 顶点位移，因"着色器难传动态属性、接缝难解决、射线取高程不可行"被放弃。这是理解库演进的好材料——现在的实现"用多材质 + 规则网格/RTIN"解决了这些问题。

### 9.4 矢量瓦片渲染

- `material/vectorTileRenderer/VectorTileRender.ts`（`render(ctx, type, feature, style, scale)`，21-73 行）：支持 Point（文字）、Linestring、Polygon，带 shadow/fill/stroke，把矢量要素画进 `Canvas`。
- 配合插件 `geojsonLoader`（geojson-vt → OffscreenCanvas → CanvasTexture）与 `mvtLoader`（`@mapbox/vector-tile` + `pbf` 解析），矢量数据也以"Canvas 栅格化 → 纹理"方式进入同一套瓦片管线。

---

## 10. 事件系统

`three-tile/packages/lib/src/map/TileMapEventMap.ts` 定义了 `TileMapEventMap extends Object3DEventMap`，事件齐全：

| 事件 | 载荷 | 触发时机 |
| --- | --- | --- |
| `update` | `delta` | 每次 `TileMap.update` 节流触发后 |
| `ready` | — | 地图就绪 |
| `tile-created` | `tile` | 瓦片创建 |
| `tile-loaded` | `tile` | 瓦片加载完成 |
| `tile-unload` | `tile` | 瓦片卸载 |
| `tile-visible-changed` | `tile, visible` | 瓦片可见性变化 |
| `projection-changed` | `projection` | 投影切换 |
| `source-changed` | `source` | 数据源切换 |
| `loading-start` / `loading-progress` | `url, itemsLoaded, itemsTotal` | 下载开始/进度 |
| `loading-error` | `url` | 下载出错 |
| `loading-complete` | — | 全部加载完成 |
| `parsing-end` | `geometry` | 高程解析完成 |

**统一派发机制**（`three-tile/packages/lib/src/map/util.ts:61-106` 的 `attachEvent`）：

- 把 `TileLoadingManager` 的 `onStart/onError/onLoad/onProgress/onParseEnd` 全部转成 map 上的事件；
- 把 `rootTile` 上的瓦片事件（`tile-created/loaded/unload/visible-changed`）转发到 map。

因此使用方只需监听 `map.addEventListener("loading-complete", ...)` 一个对象即可获得完整加载进度，这是 geo-three 完全没有的能力。

---

## 11. 交互与拾取

`three-tile/packages/lib/src/map/util.ts` 提供三类拾取：

| 函数 | 原理 | 用途 |
| --- | --- | --- |
| `getLocalInfoFromRay(map, ray)`（21-35 行） | `ray.intersectObject(map.rootTile, true)`，命中点 `worldToLocal` 后用 `map2geo` 转经纬度 | 通用射线拾取 |
| `getLocalInfoFromWorld(map, worldPosition)`（42-48 行） | 从世界点上方 10000m 垂直向下打射线 | 地物贴地（GroundGroup 用） |
| `getLocalInfoFromScreen(camera, map, pointer)`（56-59 行） | `ray.setFromCamera(pointer, camera)` | 鼠标点击拾取 |

返回 `LocationInfo`：命中对象 + 交点（世界/局部坐标）+ `location`（经纬度）。

**与 geo-three 的关键差异**：three-tile 的地形是 CPU 端真实顶点位移（或 RTIN），射线打的就是真实地形网格，**拾取带高度**；而 geo-three 的 `HEIGHT_SHADER`/`MARTINI` 模式拾取用的是平面代理，无高度。

---

## 12. 插件生态

`three-tile/packages/plugin/src/index.ts` 导出全部插件（每项都以 `index.ts` 说明）：

### 12.1 场景与交互

| 插件 | 文件 | 功能 |
| --- | --- | --- |
| `GLViewer` | `GLViewer/BaseViewer.ts` / `GLViewer.ts` | 开箱即用的渲染器+场景+相机（PerspectiveCamera(70, 1, 0.1, 5e7) 位于 (0, 2.8e7, 0)，`logarithmicDepthBuffer=true`，FogExp2 背景 0xdbf0ff），`setAnimationLoop` 驱动；`flyTo`/`flyToObject` 缓动飞行 |
| `TileMapControls` | `GLViewer/TileMapControls.ts` | OrbitControls 扩展：`controlsMode`（MAP=左键平移 / ORBIT=环绕），动态 `zoomSpeed`（`Math.max(Math.log(dist/1e3),1)`）、`maxPolarAngle`（`Math.min(Math.pow(1e7/dist,2), π/2.1)`）、near/far 自适应 |
| `compass` | `compass/Compass.ts` | HTML 罗盘覆盖层（方位角/俯仰角） |
| `fakeEarth` | `fakeEarth/FakeEarth.ts` | 用一个大平面+特殊材质伪装"球面地球"（renderOrder=999，`EarthMaskMaterial`），让平面地图看起来是球 |
| `fog` | `fog/MapFog.ts` | 距离雾，密度随 `polar/(dist+5) * factor * 0.25` 变化 |
| `groundGroup` | `groundGroup/GroundGroup.ts` | 把 Object3D 贴到地面（`getLocalInfoFromWorld` + box3 偏移） |
| `limitCameraHeight` | `limitCameraHeight/index.ts` | 相机高度钳制（低于 `limitHeight` 自动抬高）、动态 zoomSpeed（射线求交点距离）、`limitPan` 限制平移范围 |

### 12.2 数据加载插件

| 插件 | 功能 |
| --- | --- |
| `debugLoader` | 调试瓦片（显示 x/y/z 文本） |
| `logoLoader` | 图源 Logo 水印 |
| `normalLoder` | 法线着色（便于查看地形结构） |
| `wireframeLoader` | 线框模式 |
| `singleImageLoader` | 加载单张静态影像（如秦岭图） |
| `singleTifDEMLoader` | 加载单个 GeoTIFF 高程 |
| `elevationLoader` | 高程着色（`ElevationShader` minHeight/maxHeight 分级色带）+ `ContourLoader`/`ContourShader`（等高线） |
| `geojsonLoader` | `GeoJSONLoader`（`geojson-vt`：`tolerance:2, extent:256, maxZoom:20, indexMaxZoom:4`）→ OffscreenCanvas → CanvasTexture |
| `mvtLoader` | `MVTLoader`（`@mapbox/vector-tile` + `pbf`）按图层样式渲染 |
| `backgroundLoader` | 背景图层 |
| `indexDBCache` | IndexedDB 瓦片缓存（见 12.3） |
| `postprocessing` | `Filter1`：EffectComposer + RenderPass + HueSaturation + BrightnessContrast |
| `utils` | `getLocalFromMouse`、`getAttributions` |

### 12.3 IndexedDB 缓存 `indexDBCache`

`three-tile/packages/plugin/src/indexDBCache/index.ts`：`IndexDBCacheEable()` 打开 IndexedDB（`three_cache`/`files`），设置 `THREE.Cache.enabled = true`，并**覆写 `Cache.add`/`Cache.get`**：

- 加载过的图片 → dataURL 存入 IndexedDB；
- 下次请求直接从 IndexedDB 取，**离线可用、二次加载秒开**。

### 12.4 示例组合

`three-tile/packages/demo/src/main.ts` 展示了完整用法：

```ts
// 注册插件加载器
registerLoader();

// 创建地图（中国居中，lon0=90）
const map = new tt.TileMap({ imgSource, demSource, lon0: 90, minLevel: 2, debug: 1 });
map.rotateX(-Math.PI / 2);      // 地图平面旋转到 XZ 平面
viewer.scene.add(map);

// 组合插件
createFrakEarth(viewer, map);
createCompass(viewer);
limitCameraHeight(viewer, map);
adjustZoomSpeedFromDist(viewer, map);
limitPan(viewer, map);
```

---

## 13. API 速查

核心库导出（`three-tile/packages/lib/src/index.ts`）：

- 类：`TileMap`、`Tile`、`TileLoader`、`TileMapLoader`、`TileSource`、`TileGeometry`、`TileMaterial`、`ProjMCT`、`ProjWGS`、`ProjectFactory`、`FrustumEx`、`TileLoadingManager`（经 `loader` 导出）。
- 函数：`waitFor(conditionFn, interval=100)`（轮询等待，39-50 行）、`registerImgLoader` / `registerDEMLoader` / `getImgLoader` / `getDEMLoader` / `getTileLoaders`（57-96 行）。
- 自动注册内置加载器：`TileImageLoader`（image）、`TerrainRGBLoader`（terrain-rgb）、`TerrainLercLoader`（lerc）、`TerrainDEMLoader`（dem）（99-111 行）。

插件导出（`three-tile/packages/plugin/src/index.ts`）：`GLViewer`、`compass`、`mapSource`、`fakeEarth`、`fog`、`limitCameraHeight`、`debugLoader`、`logoLoader`、`normalLoder`、`wireframeLoader`、`singleImageLoader`、`singleTifDEMLoader`、`geojsonLoader`、`mvtLoader`、`elevationLoader`、`backgroundLoader`、`indexDBCache`、`utils`、`groundGroup`、`postprocessing`。

---

## 14. 优缺点与适用场景

### 优点

- **轻量、易用**：`new tt.TileMap({imgSource, demSource})` + `GLViewer` 即可得到可漫游的三维地图；`up=(0,0,1)`、`map.rotateX(-π/2)` 等贴心默认。
- **并发与节流控制**：`maxThreads=10` + `downloadingThreads` 计数 + `updateInterval=100ms` 节流，快速飞行时请求可控，不会压垮数据源/浏览器。
- **丰富事件**：加载进度、瓦片生命周期、错误全部有事件，易于做进度条、统计、业务联动。
- **中国区图源开箱即用**：`mapSource` 提供天地图、高德、腾讯、星图、百度等国内源，且 `lon0` 中央经线机制让"中国居中"正确拼接。
- **插件生态完备**：矢量（GeoJSON/MVT）、高程着色/等高线、IndexedDB 离线缓存、后处理、地面贴物、相机限制等全都有现成插件。
- **Web Worker 解析**：高程解析不阻塞主线程。
- **动态裙边**：原生解决地形瓦片接缝。

### 缺点

- **无原生球面**：地图是平面投影，观感"像球"靠 `fakeEarth` 伪装；要真正的球面地球需要自己扩展投影/几何。
- **投影局限**：内置只有 3857 与 4326 两种，且 4326 是简化线性投影；其它投影需自行实现 `IProjection`。
- **插件依赖较重**：矢量/缓存等能力依赖第三方库（geojson-vt、@mapbox/vector-tile、pbf、lerc 等），体积与心智负担高于核心库本身。
- **核心库与插件版本需一致**：monorepo 内部耦合，直接引用 `source/*` 的用法受版本约束。

### 适用场景

- 在既有 Three.js 项目中快速加入 3D 瓦片地图。
- 中国区业务（天地图/高德/星图等数据源、中国居中）。
- 需要多影像图层叠加 + 矢量叠加 + 高程的业务化三维地图。
- 需要加载进度、瓦片事件、离线缓存等工程化能力的项目。
- 城市级/区域级（而非全球级）场景——平面投影够用，配合 `fakeEarth` 提升观感。

---

## 相关文档

- [geo-three 源码分析](./geo-three.md)
- [geo-three vs three-tile 对比](./geo-three-vs-three-tile.md)
