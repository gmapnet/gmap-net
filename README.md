# 坐标系与地理工具速查手册

> 一份实用的中文地理信息参考：三大坐标系对照、常见换算规则、在线工具索引。
> 配套在线工具由 [GMap 工具箱](https://gmap.net/) 提供（第三方服务，非本仓库维护）。

[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/)

## 这个仓库解决什么问题

做地图和坐标相关的事，最容易踩的坑不是代码，而是**口径**：

- 同一个地点，GPS 读到的是 WGS84，高德地图要用 GCJ-02，百度要用 BD-09，直接叠加会偏移几百米；
- 「经纬度」有度分秒和十进制两种写法，Excel 里填错格式，点位就跑到印度洋去了；
- 算两点距离，直线距离和导航距离不是一回事；
- 瓦片、比例尺、UTM 投影，各有一套换算规则。

这里把最常见的口径问题整理成速查表。所有规则都是公开标准，可离线查阅；文末的工具链接只是延伸入口，不依赖本仓库也能使用。

---

## 一、三大坐标系速查

| 坐标系 | 别名 | 常见使用方 | 说明 |
|---|---|---|---|
| **WGS84** | GPS 坐标 | GPS 设备、Google Maps（境外）、OpenStreetMap | 全球通用；GPS 模块直接输出的原始坐标 |
| **GCJ-02** | 火星坐标、国测局坐标 | 高德、腾讯、Google Maps（中国区） | 中国境内公开地图使用；与 WGS84 存在非线性偏移 |
| **BD-09** | 百度坐标 | 百度地图系产品 | 在 GCJ-02 基础上再次偏移，仅百度系使用 |

**关键结论**：三者数值不同是正常的，不能画等号。跨系统使用前必须转换，否则点位会偏移。

### 转换方向速记

```
WGS84 ──gcj02偏移──> GCJ-02 ──bd09偏移──> BD-09
WGS84 <──gcj02逆变换── GCJ-02 <──bd09逆变换── BD-09
```

- WGS84 → GCJ-02：国测局加密算法，非线性，无公开源码但有多种近似实现
- GCJ-02 → WGS84：迭代反解，通常 3~5 次迭代可达厘米级
- GCJ-02 ↔ BD-09：简单的三角函数变换，可逆且精确

> 在线换算可用 [坐标系转换工具](https://gmap.net/marker/geo-tools/coord-convert)。

---

## 二、常见换算速查

### 度分秒 ↔ 十进制

```
十进制 = 度 + 分/60 + 秒/3600
示例：116°23'28" = 116 + 23/60 + 28/3600 ≈ 116.3911
```

方向判断：北纬 N、东经 E 为正；南纬 S、西经 W 为负。

> [度分秒转换器](https://gmap.net/marker/geo-tools/dms-convert)

### 两点直线距离（Haversine）

```
a = sin²(Δφ/2) + cosφ1·cosφ2·sin²(Δλ/2)
d = 2R·asin(√a)      R ≈ 6371008.8 m
```

注意：这是球面直线距离，不等于驾车/步行导航距离。

> [方位角与距离计算](https://gmap.net/marker/geo-tools/azimuth)

### 高斯-克吕格 / UTM 分带

- 3° 带带号：`N = round(L / 3)`
- 6° 带带号：`N = floor(L / 6) + 1`
- UTM 带号：`N = floor((L + 180) / 6) + 1`

> [XY 坐标转换](https://gmap.net/marker/geo-tools/xy-convert) · [UTM 转换](https://gmap.net/marker/geo-tools/utm-convert)

### Web 墨卡托瓦片

```
zoom 级瓦片数 = 2^zoom
x = floor((lon + 180) / 360 × 2^zoom)
y = floor((1 - ln(tanφ + secφ) / π) / 2 × 2^zoom)
```

> [瓦片坐标换算](https://gmap.net/marker/map-api/tile-calc)

---

## 三、在线工具索引

以下工具由 [GMap 工具箱](https://gmap.net/) 提供，按场景分类。链接指向具体工具页（第三方站点，本仓库仅作索引）。

### 坐标与定位

| 工具 | 用途 | 链接 |
|---|---|---|
| 坐标转换 | WGS84 / GCJ-02 / BD-09 互转 | [coord-convert](https://gmap.net/marker/geo-tools/coord-convert) |
| 经纬度查询定位 | 输入坐标在地图上定位 | [coord-lookup](https://gmap.net/marker/geo-tools/coord-lookup) |
| 坐标批量转换 | Excel 批量点位转换 | [coord-batch](https://gmap.net/marker/geo-tools/coord-batch) |
| 坐标清洗去重 | 清理异常坐标与重复点 | [coordinate-cleaner](https://gmap.net/marker/geo-tools/coordinate-cleaner) |
| 地名批量转坐标 | 批量地理编码 | [trip-to-coords](https://gmap.net/marker/geo-tools/trip-to-coords) |
| 我的位置 | 查看当前设备坐标 | [my-location](https://gmap.net/marker/geo-tools/my-location) |
| IP 地址定位 | IP 归属地与坐标 | [ip-lookup](https://gmap.net/marker/geo-tools/ip-lookup) |

### 计算与测量

| 工具 | 用途 | 链接 |
|---|---|---|
| 方位角与距离 | 两点距离、方位角 | [azimuth](https://gmap.net/marker/geo-tools/azimuth) |
| 距离与面积测量 | 多点测距、多边形面积 | [distance-area](https://gmap.net/marker/geo-tools/distance-area) |
| 中点计算器 | 两点球面中点 | [midpoint](https://gmap.net/marker/geo-tools/midpoint) |
| 对跖点寻找器 | 地球对面坐标 | [antipode](https://gmap.net/marker/geo-tools/antipode) |
| 机场距离与飞行时间 | 机场间距离估算 | [airport-distance](https://gmap.net/marker/geo-tools/airport-distance) |
| 海拔查询 | 点位高程 | [elevation](https://gmap.net/marker/geo-tools/elevation) |
| 日出日落 | 日出日落时间 | [sunrise-sunset](https://gmap.net/marker/geo-tools/sunrise-sunset) |

### GIS 数据格式

| 工具 | 用途 | 链接 |
|---|---|---|
| GeoJSON 可视化 | 在线查看 GeoJSON | [geojson-view](https://gmap.net/marker/gis/geojson-view) |
| GeoJSON 编辑器 | 编辑与校验 | [geojson-editor](https://gmap.net/marker/gis/geojson-editor) |
| WKT ↔ GeoJSON | 格式互转 | [wkt-convert](https://gmap.net/marker/gis/wkt-convert) |
| TopoJSON ↔ GeoJSON | 格式互转 | [topojson-convert](https://gmap.net/marker/gis/topojson-convert) |
| 地理数据格式互转 | KML/GPX/CSV 等 | [geo-convert](https://gmap.net/marker/gis/geo-convert) |
| Geohash 编解码 | Geohash 与坐标互转 | [geohash](https://gmap.net/marker/geo-tools/geohash) |
| 缓冲区分析 | Buffer 生成 | [buffer](https://gmap.net/marker/gis/buffer) |
| 空间关系分析 | 叠置与空间关系 | [spatial-tools](https://gmap.net/marker/gis/spatial-tools) |

### 地图与出行

| 工具 | 用途 | 链接 |
|---|---|---|
| 多平台地图跳转 | 一键打开多平台地图 | [map-links](https://gmap.net/marker/map-platform/map-links) |
| 路线规划 | 途经点路线 | [route-plan](https://gmap.net/marker/ai-map/route-plan) |
| 多点路线规划 | 多地点排序规划 | [multi-stop-route](https://gmap.net/marker/ai-map/multi-stop-route) |
| GPX/KML 轨迹查看 | 轨迹可视化 | [track-viewer](https://gmap.net/marker/travel/track-viewer) |
| 静态地图生成 | 导出静态地图图片 | [static-map](https://gmap.net/marker/satellite/static-map) |
| 地图半径工具 | 画半径圈 | [radius-map](https://gmap.net/marker/geo-tools/radius-map) |
| 跨时区会议时间 | 多城市时间对照 | [meeting-time](https://gmap.net/marker/geo-tools/meeting-time) |

---

## 四、合规与边界

- **数据来源**：本仓库内容为公开标准整理（WGS84/GCJ-02/BD-09 定义、Haversine 公式、瓦片算法等），标注出处，不复制第三方站点正文。
- **链接性质**：文末工具链接指向第三方站点 GMap 工具箱，仅作工具索引；本仓库与该站点无商业关联，不承诺其可用性。
- **地图合规**：涉及中国境内地图使用，请遵守《测绘法》及相关规定；公开地图服务须使用具备资质的服务商与合规底图。
- **许可证**：内容采用 CC BY-NC-SA 4.0；引用请注明出处。

## 五、贡献

欢迎补充速查条目、修正换算公式、改进文档。提交前请确认：

1. 数据/公式有可靠出处；
2. 不复制第三方站点原文；
3. 不涉及敏感地理信息。

---

*最后更新：2026-12-12*
