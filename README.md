# 一圈又一圈：襄阳四十一年的卫星年轮（1982—2022）

> 《时空大数据分析与应用》故事化可视化网页作品  
> **作者**：Dault,Wang ｜ **研究区**：湖北省襄阳市（9 个县级行政区）

---

## 一、打开方式（纯离线双击即用）

1. 解压本压缩包至任意本地目录（**请保持 `index.html`、`data/` 与 `assets/` 的相对目录结构不变**）。
2. 直接**双击 `index.html`**（推荐使用 Edge、Chrome 或 Firefox 浏览器打开），无需配置本地服务器、无需联网。
3. **离线兜底机制**：
   - 全部统计与时序数据以 `window.STORY_DATA = {...}` 形式存于 `data/story_data.js`，在 `file://` 协议下可直接读取；
   - 3 幅襄阳高清 Sentinel-2 无云卫星影像与 6 幅专题地图均本地打包于 `assets/`；
   - 图表引擎 ECharts 5.5.1 采用“CDN 优先 + 900 ms 超时/断网自动回退 `assets/vendor/echarts.min.js`”双重加载机制，完全断网亦可流畅呈现全部 5 组交互图表。

---

## 二、目录结构说明

```text
xiangyang-ndvi-story/
├── index.html                   # 单页故事化可视化网页（CSS 与 JS 全部内联）
├── data/
│   └── story_data.js            # 1982–2022 襄阳完整时序、9区县、趋势与气候归因离线数据
├── assets/
│   ├── hero.jpg                 # 首屏圆形光圈地面实景照（襄阳汉江晚霞，CC BY-SA 4.0）
│   ├── city_wall.jpg            # 第一章襄阳古城墙地面实景照（CC BY-SA 4.0）
│   ├── sat_hanjiang_zoom.jpg    # Sentinel-2 襄阳古城—汉江—鱼梁洲无云卫星影像（CC BY 4.0）
│   ├── sat_xiangyang_wide.jpg   # Sentinel-2 襄阳市全境山河与平原无云卫星影像（CC BY 4.0）
│   ├── sat_baokang_forest.jpg   # Sentinel-2 西南保康/南漳荆山深翠林海卫星影像（CC BY 4.0）
│   ├── map_1982.png             # 1982 年襄阳 NDVI 专题图（融入 Sentinel-2 底图，统一色标 0.35–0.75）
│   ├── map_2022.png             # 2022 年襄阳 NDVI 专题图（融入 Sentinel-2 底图，统一色标 0.35–0.75）
│   ├── map_trend.png            # 1982–2022 像元级趋势显著性分类图（遥感翡翠语义色）
│   ├── map_1982_cb.png          # 1982 年色觉友好版专题图（Cividis）
│   ├── map_2022_cb.png          # 2022 年色觉友好版专题图（Cividis）
│   ├── map_trend_cb.png         # 趋势显著性分类色觉友好版（Okabe-Ito）
│   └── vendor/
│       └── echarts.min.js       # ECharts 5.5.1 本地离线兜底脚本
└── README.md                    # 本说明文档
```

---

## 三、核心视觉创意与交互亮点

- **首尾深绿卫星剧场 + 正文清透画廊长卷美学**：
  - **首屏（序）**：满屏铺展真实 **Copernicus Sentinel-2 襄阳汉江古城无云卫星影像**，移除生硬外围边框，让 41 圈发光年轮圆形光圈与标题直接悬浮于深绿卫星画布之上；
  - **正文（起—承—转—深读—合）**：转为极简清透冷灰白无框长卷（`#F6F8F7` / `#FFFFFF`），以 1px 极细分割线与大留白取代“盒中盒”重边框，清除所有贴边悬浮角标小字，让三景 Sentinel-2 卫星切片、融入卫星底图的专题地图与 5 组交互图表成为视觉主角；
  - **尾声回扣**：平滑回归保康深翠林海暗夜卫星场景，与首屏形成电影闭环。
- **圆形年轮光圈与遥感互动组件**：
  - **序幕**：全屏汉江卫星底幕之上悬浮 41 圈发光翡翠放射年轮光圈，内置 41 年动态年轮序幕播放器；
  - **起章**：新增 **三景 Sentinel-2 卫星影像 + 光谱扫描条展板**，配合古城墙圆形视窗与可拖动 **双圆 NDVI 光学原理实验室**，直观说明绿度反演原理与非生态质量等同性；
  - **承章**：ECharts 暗翠高对比曲线支持 **折线轨迹 / 41 年圆形年轮极坐标** 双视图切换、保康/气候曲线叠加与 6 枚里程碑年份联动；
  - **转章**：融入 Sentinel-2 底图纹理的 1982/2022 同范围同色标地图支持 **卷帘对比 + 圆形透视镜** 双模式；9 区县交互排行支持 3 指标重排与单县档案点击联动；同步呈现像元趋势显著性分类与环形比例圈；
  - **深读（加分扩展章）**：整合 Task05 高程与 Task07 气候归因，交互展示气候贡献 55.92% vs 人类残差 40.73%、持续性四象限、滞后相关及 9 区县“海拔—NDVI”耦合（$r = 0.8669$）；
  - **无障碍与多端适配**：一键切换全站 **色觉友好模式**（Cividis 地图 + Okabe-Ito 图表），经实测 390 px 手机端零横向滚动。

---

## 四、数据来源与版权署名

1. **科学数据**：
   - PKU GIMMS NDVI V1.2（1982—2022，1/12° ≈ 8 km，EPSG:4326），DOI: `10.5281/zenodo.8253971`（Li et al., *ESSD* 2023），经断言校验与 Task06—Task08 零偏差；
   - Open-Meteo Historical API 襄阳代表点逐日气象聚合序列（Task07）；课程 DEM_CN（SRTM）与襄阳市 9 区县矢量边界（Task05、Task08）。
2. **卫星底图影像版权（`assets/sat_*.jpg`）**：
   - Sentinel-2 cloudless - <https://s2maps.eu> by EOX IT Services GmbH（Contains modified Copernicus Sentinel data 2021），许可协议：[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)。
3. **地面实景照片版权**：
   - `assets/hero.jpg`：`File:20260904 Han River in Xiangyang.jpg`，摄影 Windmemories，[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0)，来源 [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:20260904_Han_River_in_Xiangyang.jpg)；
   - `assets/city_wall.jpg`：`File:Xiangyang City Wall 02.jpg`，摄影 Fxqf，[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0)，来源 [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Xiangyang_City_Wall_02.jpg)。

---

## 五、已知局限

1. 1/12°（约 8 km）像元在主城区存在显著混合像元效应；
2. 1982–2002（AVHRR）与 2003–2022（MODIS）存在传感器过渡边界；
3. NDVI 仅表征冠层光学绿度，不等同于生态质量、生物多样性或生态系统安全。
