# 星图 · Xingtu Star Map

按当前时间和你所在的地点，实时画出头顶的星空。中英双语；点按星座、行星或亮星，可以展开看它的详细数值、发现历史和神话故事。

**在线使用：** https://03319053e-commits.github.io/xingtu/ 　（英文版：[加 #en](https://03319053e-commits.github.io/xingtu/#en)）

中文 · [English](#english)

## 功能

- **实时星空**：约 5000 颗肉眼可见的恒星（亮于 6.5 等），中国传统星名和西方星名，88 个星座的连线，银河，太阳、带月相的月亮，以及水星到海王星七颗行星。
- **任意地点、任意时刻**：内置 100 多个城市，也可以输入经纬度；在 https 网址上可以直接用设备定位。拖动底部的时间轴、选日期或快进播放，看任何时刻的天空。
- **时间轴就是一条 24 小时的天色带**：日落、入夜、破晓、日出一目了然，极昼和极夜也会标出来。
- **天体档案**：信息卡里有三个可以展开的栏目，展开状态会被记住。
  - 详细数值：恒星的距离、光谱型、表面温度、光度、视向速度和自行；行星的实时距离、视直径、光行时间和所在星座；月亮的月龄和下次满月、新月的时间。
  - 发现与历史：名字的由来，观测和发现的故事。
  - 神话与文化：中国星官传说、希腊罗马神话和其他文化里的故事。
- **两种视角**：全天视角像一张活动星图，平视视角像站在地上望向某个方向；拖动旋转，双指或滚轮缩放。
- **图层**：星座连线和名称、星名、银河、星团与星系、地平网格、天赤道、黄道、大气与天光、地平线以下、红光夜视。
- **中文 / English**：右上角一键切换，浏览器会记住选择。

## 版本

| 版本 | 文件 | 日期 | 内容 |
|---|---|---|---|
| 第 2 版（当前） | `星图2.zip` | 2026-12-10 | 新增英文版；每个天体都有详细数值，信息卡的栏目可以展开；88 个星座、七颗行星、太阳、月亮、14 个星团和星系、42 颗著名恒星写了发现历史和神话故事，其余恒星可以跳到所在星座的故事 |
| 第 1 版 | `星图.zip` | 2026-12-06 | 实时星空、中文星名、星座连线、银河、行星和月相、24 小时时间轴、选择地点 |

## 发布新版本

网站由 GitHub Actions 自动发布（`.github/workflows/pages.yml`）：每次提交后，它会把**最近一次上传的 zip** 解压，发布到 GitHub Pages。

1. 把网站文件夹打包成 zip，文件名带上版本号，比如 `星图3.zip`。
2. 在仓库页面点 **Add file → Upload files**，拖入 zip，点 **Commit changes**。
3. 打开 **Actions** 页面，等这次运行变成绿色对勾（大约 1 分钟），再刷新网站。如果看到的还是旧版，强制刷新一次。

旧版本的 zip 可以留在仓库里当作历史，不影响发布。

## 在本地运行

网页要通过 http(s) 打开；直接双击 `index.html`，浏览器会拦截读取数据文件。

```bash
unzip 星图2.zip -d site
cd site/xingtu
python3 -m http.server
```

然后打开 http://localhost:8000 。

## 文件

zip 里是一个纯静态网站，不需要后端：

| 文件 | 内容 |
|---|---|
| `index.html` | 网页本体：绘制、交互和中英文界面 |
| `stars.json` | 星表：约 5000 颗星的位置、亮度、颜色和中英文名 |
| `constellations.json` | 星座连线、名称、面积等数据 |
| `milkyway.json` | 银河的形状 |
| `stardata.json` | 每颗星的距离、光谱型、光度等数值 |
| `lore.json` | 发现历史和神话故事（中英文） |
| `astronomy.min.js` | 天文计算库 Astronomy Engine |

## 数据与许可

- 星表与星座连线：[d3-celestial](https://github.com/ofrohn/d3-celestial)，© 2015 Olaf Frohn，BSD-3-Clause 许可
- 恒星数值：[HYG Database](https://github.com/astronexus/HYG-Database) v4.1，CC BY-SA 4.0 许可；改编得到的 `stardata.json` 以同样的许可发布
- 天体位置计算：[Astronomy Engine](https://github.com/cosinekitty/astronomy)，© Don Cross，MIT 许可
- 字体：Google Fonts 的 Noto Serif SC，加载不到时使用系统字体

---

## English

**Xingtu** (星图, "star map") draws the sky above any place on Earth for the current moment, in Chinese and English.

**Live:** https://03319053e-commits.github.io/xingtu/#en

- About 5,000 naked-eye stars with traditional Chinese and Western names, all 88 constellation figures, the Milky Way, the Sun, the Moon with its phase, and the planets from Mercury to Neptune.
- Choose from over 100 cities or enter coordinates. Drag the 24-hour twilight dial, pick a date or fast-forward to see any moment.
- Tap an object for a card with three expandable sections: **Numbers** (distance, spectral type, temperature, luminosity, live planet distances and more), **Discovery & history**, and **Myths & lore**. All 88 constellations, the planets, the Sun and Moon, 14 clusters and galaxies and 42 famous stars have stories; every other star links to the story of its constellation.
- Full-sky and horizon views, map layers (grid, celestial equator, ecliptic, red night mode and more), and a language switch at the top right.

**Publishing a new version:** upload a new zip with **Add file → Upload files**. The Pages workflow publishes the most recently uploaded zip, so earlier versions can stay in the repository.

**Data:** d3-celestial (BSD-3-Clause), HYG Database v4.1 (CC BY-SA 4.0), Astronomy Engine (MIT).
