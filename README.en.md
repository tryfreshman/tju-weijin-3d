# How I Rebuilt Tianjin University’s Weijin Road Campus with Astra

[简体中文](README.md) · **English**　|　[Explore the campus](https://tryfreshman.github.io/tju-weijin-3d/)　·　[Download models](https://github.com/tryfreshman/tju-weijin-3d/releases/tag/v1.0.3)

[![Oblique view of the entire campus and adjoining residential areas](preview/campus.jpg)](https://tryfreshman.github.io/tju-weijin-3d/)

Start at the East Gate on Weijin Road and head west across Peiyang Square toward Jingye Lake. At the memorial pavilion, zoom in to see the two dragons carved into the stone medallion.

## Three interactive scenes

| Scene | Explore online | Offline file |
| --- | --- | --- |
| Campus map | [Search 120 places or start a tour](https://tryfreshman.github.io/tju-weijin-3d/) | [HTML](docs/index.html) |
| East Gate | [See both sides, steps and crest](https://tryfreshman.github.io/tju-weijin-3d/east-gate.html) | [HTML](docs/east-gate.html) |
| Peiyang University Memorial Pavilion | [Inspect the dragons and the motto tablet](https://tryfreshman.github.io/tju-weijin-3d/peiyang-pavilion.html) | [HTML](docs/peiyang-pavilion.html) |

Use a recent version of Edge or Chrome with WebGL 2 enabled. Drag to orbit, right-drag to pan and scroll to zoom. Double-click a location on the map or paste a Chinese search term such as 东门 (East Gate), 双龙 (dragons), 九教 (Building 9) or 敬业湖 (Jingye Lake).

**Offline use**　Follow an HTML link above and choose **Download raw file** on GitHub. Open the saved file in your browser. Each page includes its own model and textures.

## A view from above

North is up. From the East Gate on the right, follow Jingye Lake west along the main axis. Both panoramas include the adjacent residential areas and omit the fictional city backdrop.

![North-up view of the campus](preview/plan.jpg)

| [East Gate](https://tryfreshman.github.io/tju-weijin-3d/east-gate.html) | [Memorial pavilion](https://tryfreshman.github.io/tju-weijin-3d/peiyang-pavilion.html) |
| --- | --- |
| ![East Gate](preview/gate.jpg) | ![Pavilion](preview/pavilion.jpg) |
| **Teaching Building 9** | **Jingye Lake** |
| ![Building 9](preview/building-9.jpg) | ![Jingye Lake](preview/lake.jpg) |

### [School of Architecture · Building 21](https://tryfreshman.github.io/tju-weijin-3d/#21教·建筑学院)

The main entrance faces east toward Jingye Lake. Open the view above and select **门厅** to see the glass doors and steps, or **北向上** for a north-up plan. The [campus map](https://www.tju.edu.cn/tdgk/tdxq.htm) and [building footprint](https://www.openstreetmap.org/way/925522417) show the building's position. Façade dimensions are estimates based on photographs.

[![East façade of the School of Architecture](preview/architecture.jpg)](https://tryfreshman.github.io/tju-weijin-3d/#21教·建筑学院)

### [School of Precision Instrument and Opto-electronics Engineering · Building 17](https://tryfreshman.github.io/tju-weijin-3d/#jingyi)

The [school](https://jyxy.tju.edu.cn/en/) lists Building 17 as its address. The entrance faces south onto Jingye Road. The model follows [entrance photographs](https://jyxy.tju.edu.cn/en/images/introduction.jpg) and [mapped footprints](https://www.openstreetmap.org/relation/20058992). Choose 门厅 for the glazed lobby, 坡道 for the curved ramp or 楼梯塔 for the stair tower. Heights and the rear elevation are approximate.

[![Building 17](preview/jingyi.jpg)](https://tryfreshman.github.io/tju-weijin-3d/#jingyi)

### [Pengxiang residences](https://tryfreshman.github.io/tju-weijin-3d/#pengxiang)

Explore the five halls from twelve viewpoints, including [Hall 3](https://tryfreshman.github.io/tju-weijin-3d/#pengxiang3) and its glazed corner, the eastern entrance and the elevated link between Halls 4 and 5. The two western halls each have a six-storey south wing and a twelve-storey north block. See [floor counts and courtyard photographs](https://wiki.tjubot.cn/dorm/dorm-pengxiang) and the [lakeside view](http://news.enorth.com.cn/system/2005/10/01/001131931.shtml). Heights, entrance details, roof structures and the link elevation are estimates.

[![Pengxiang residences](preview/pengxiang.jpg)](https://tryfreshman.github.io/tju-weijin-3d/#pengxiang)

## Model downloads

The full Blender scene contains 21 camera shots. Four detailed models are also available separately.

| Model | Blender 4.5 | Exchange format |
| --- | --- | --- |
| Full campus | [BLEND](https://github.com/tryfreshman/tju-weijin-3d/releases/download/v1.0.3/tju-weijin-campus.blend) | — |
| Pengxiang residences | [BLEND](https://github.com/tryfreshman/tju-weijin-3d/releases/download/v1.0.3/pengxiang.blend) | [GLB](https://github.com/tryfreshman/tju-weijin-3d/releases/download/v1.0.3/pengxiang.glb) |
| Building 17 | [BLEND](https://github.com/tryfreshman/tju-weijin-3d/releases/download/v1.0.3/jingyi-17.blend) | [GLB](https://github.com/tryfreshman/tju-weijin-3d/releases/download/v1.0.3/jingyi-17.glb) |
| East Gate | [BLEND](https://github.com/tryfreshman/tju-weijin-3d/releases/download/v1.0.3/east-gate.blend) | [GLB](https://github.com/tryfreshman/tju-weijin-3d/releases/download/v1.0.3/east-gate.glb) |
| Memorial pavilion | [BLEND](https://github.com/tryfreshman/tju-weijin-3d/releases/download/v1.0.3/peiyang-pavilion.blend) | [GLB](https://github.com/tryfreshman/tju-weijin-3d/releases/download/v1.0.3/peiyang-pavilion.glb) |

## Scope and credits

Astra and I used Python to process 518 building footprints from OpenStreetMap and refined the façades using photographs. Several footprints may describe one building. Heights, rear façades, reliefs and connecting structures involve estimates or simplifications. This independent visualization is not a survey and should not be used for construction or precise navigation.

- Geographic data and derived databases © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) · [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/).
- [Ceoatlas · 天津大学卫津路校区](https://commons.wikimedia.org/wiki/File:天津大学卫津路校区.jpg) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- [Xrdtj · 天津大学第九教学楼](https://commons.wikimedia.org/wiki/File:天津大学第九教学楼.jpg) · [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/).
- Photo details were cropped, color-adjusted, traced or projected onto the model. Adapted textures retain their respective licenses. The standalone viewers use [Three.js](https://threejs.org/) under the MIT license.

