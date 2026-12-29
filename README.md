# 关于我用astra大人重建天大卫津路校区这件事儿

**简体中文** · [English](README.en.md)　|　[进入三维校园](https://tryfreshman.github.io/tju-weijin-3d/)　·　[下载模型](https://github.com/tryfreshman/tju-weijin-3d/releases/tag/v1.0.3)

[![卫津路校区全景，含西侧生活区及北侧宿舍](preview/campus.jpg)](https://tryfreshman.github.io/tju-weijin-3d/)

从卫津路东门进来，沿北洋广场向西走到敬业湖。路上经过纪念碑亭时，试着把镜头拉近，看看石环里的两条龙。

## 三个可以直接打开的场景

| 场景 | 在线浏览 | 离线文件 |
| --- | --- | --- |
| 全校地图 | [搜索 120 个地点或自动游览](https://tryfreshman.github.io/tju-weijin-3d/) | [HTML](docs/index.html) |
| 天津大学东门 | [从校内外看门楼、石阶与校徽](https://tryfreshman.github.io/tju-weijin-3d/east-gate.html) | [HTML](docs/east-gate.html) |
| 北洋大学堂纪念碑亭 | [近看双龙浮雕与校训碑](https://tryfreshman.github.io/tju-weijin-3d/peiyang-pavilion.html) | [HTML](docs/peiyang-pavilion.html) |

用新版 Edge 或 Chrome 打开。左键拖动旋转，右键拖动平移，滚轮缩放。地图里可以双击定位，也可以搜索「东门」「双龙」「九教」或「敬业湖」。

**离线使用**　点击表格中的 HTML，在 GitHub 文件页选择 **Download raw file**，下载后双击打开。每个页面都内嵌了模型和贴图，可以单独保存。

## 从上空看卫津路

下图正北朝上。从右侧的东门往左看，能顺着敬业湖找到校园中轴线。两张全景都保留了相邻生活区，隐藏了虚构的远景建筑。

![卫津路校区正俯视全景](preview/plan.jpg)

| [东门](https://tryfreshman.github.io/tju-weijin-3d/east-gate.html) | [北洋大学堂纪念碑亭](https://tryfreshman.github.io/tju-weijin-3d/peiyang-pavilion.html) |
| --- | --- |
| ![East Gate](preview/gate.jpg) | ![Pavilion](preview/pavilion.jpg) |
| **第九教学楼** | **敬业湖** |
| ![Building 9](preview/building-9.jpg) | ![Jingye Lake](preview/lake.jpg) |

### [建筑学院 · 第 21 教学楼](https://tryfreshman.github.io/tju-weijin-3d/#21教·建筑学院)

主入口朝东，面向敬业湖。打开上方链接，点「门厅」近看玻璃门和台阶，点「北向上」查看楼体、道路和湖岸的相对位置。楼位参照[校方地图](https://www.tju.edu.cn/tdgk/tdxq.htm)和[建筑轮廓](https://www.openstreetmap.org/way/925522417)，立面尺寸按照片估算。

[![建筑学院东立面](preview/architecture.jpg)](https://tryfreshman.github.io/tju-weijin-3d/#21教·建筑学院)

### [精密仪器与光电子工程学院 · 第 17 教学楼](https://tryfreshman.github.io/tju-weijin-3d/#jingyi)

从敬业道向北看，银色雨棚上方是两层悬挑连廊。搜索「精仪学院」可切换六个视角，近看弧形坡道、玻璃门厅和楼梯塔高窗。楼号见[学院官网](https://jyxy.tju.edu.cn/en/)，外观参考[入口照片](https://jyxy.tju.edu.cn/en/images/introduction.jpg)和[楼梯塔照片](https://jyxy.tju.edu.cn/images/img/sec_bigimg.jpg)。楼体依据[主楼](https://www.openstreetmap.org/relation/20058992)、[楼梯塔](https://www.openstreetmap.org/way/891012944)和[东翼](https://www.openstreetmap.org/way/891012920)的轮廓重建，楼高与背立面为估算。

[![精仪学院 · 17 教](preview/jingyi.jpg)](https://tryfreshman.github.io/tju-weijin-3d/#jingyi)

### [鹏翔学生公寓](https://tryfreshman.github.io/tju-weijin-3d/#pengxiang)

从东侧石牌进院，右手边是浅黄色的[三斋](https://tryfreshman.github.io/tju-weijin-3d/#pengxiang3)，左侧能看到四斋的六层北翼。搜索「鹏翔」可切换 12 个视角，近看转角阳台、空调机位和四五斋间的连廊。楼层和院内外观参考[北洋维基及天大团委航拍](https://wiki.tjubot.cn/dorm/dorm-pengxiang)，南侧立面参考[北方网临湖照片](http://news.enorth.com.cn/system/2005/10/01/001131931.shtml)。楼高、连廊标高和部分门厅细节为估算。

[![鹏翔学生公寓](preview/pengxiang.jpg)](https://tryfreshman.github.io/tju-weijin-3d/#pengxiang)

## 模型下载

全校 Blender 工程含 21 个相机镜头。另有四组独立精模，适合单独查看和编辑。

| 模型 | Blender 4.5 | 通用三维格式 |
| --- | --- | --- |
| 卫津路校区 | [BLEND](https://github.com/tryfreshman/tju-weijin-3d/releases/download/v1.0.3/tju-weijin-campus.blend) | — |
| 鹏翔学生公寓 | [BLEND](https://github.com/tryfreshman/tju-weijin-3d/releases/download/v1.0.3/pengxiang.blend) | [GLB](https://github.com/tryfreshman/tju-weijin-3d/releases/download/v1.0.3/pengxiang.glb) |
| 精仪学院 · 17 教 | [BLEND](https://github.com/tryfreshman/tju-weijin-3d/releases/download/v1.0.3/jingyi-17.blend) | [GLB](https://github.com/tryfreshman/tju-weijin-3d/releases/download/v1.0.3/jingyi-17.glb) |
| 东门 | [BLEND](https://github.com/tryfreshman/tju-weijin-3d/releases/download/v1.0.3/east-gate.blend) | [GLB](https://github.com/tryfreshman/tju-weijin-3d/releases/download/v1.0.3/east-gate.glb) |
| 北洋大学堂纪念碑亭 | [BLEND](https://github.com/tryfreshman/tju-weijin-3d/releases/download/v1.0.3/peiyang-pavilion.blend) | [GLB](https://github.com/tryfreshman/tju-weijin-3d/releases/download/v1.0.3/peiyang-pavilion.glb) |

## 建模范围与署名

我和 astra 大人以 OpenStreetMap 数据为基础，用 Python 处理了 518 个建筑轮廓，再参考照片细化立面。多段轮廓可能属于同一栋楼。楼高、背立面、浮雕及连廊有推定或简化。这是个人制作的校园模型，未经实地测绘，请勿用于施工或精确导航。

- 地理数据及其衍生数据 © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) · [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/).
- [Ceoatlas · 天津大学卫津路校区](https://commons.wikimedia.org/wiki/File:天津大学卫津路校区.jpg) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- [Xrdtj · 天津大学第九教学楼](https://commons.wikimedia.org/wiki/File:天津大学第九教学楼.jpg) · [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/).
- 照片局部经过裁切、调色、描摹和投影，相关改编沿用各自许可。精模页面使用 [Three.js](https://threejs.org/)（MIT）。

