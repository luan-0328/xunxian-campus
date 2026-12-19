# 浚县第一中学 · 八一路校区漫游

[自动选线进入校园](https://luan-0328.github.io/xunxian-campus/go/) · [打开三维校园](https://luan-0328.github.io/xunxian-campus/)

建议分享自动选线入口。页面会用导航文件测试五条 jsDelivr 线路和原站，采用先返回有效数据的线路。模型遇到断流或下载不完整时会自动重试其他线路。选中的线路会记在浏览器里，下次优先探测；JS、模型等大文件优先走 CDN，原站只作为最后的兜底。

- 线路选择页：https://luan-0328.github.io/xunxian-campus/mirror/
- TestingCF：https://luan-0328.github.io/xunxian-campus/fast/
- Gcore：https://luan-0328.github.io/xunxian-campus/fast-gcore/
- Fastly：https://luan-0328.github.io/xunxian-campus/fast-fastly/
- Quantil：https://luan-0328.github.io/xunxian-campus/fast-quantil/

入口 HTML 仍由 GitHub Pages 提供。手动线路和自动选线页的模型固定使用 160aff63ecf1，自动选线脚本固定使用 160aff63ecf1。后续更新时需要同步版本和校验值。

个人校园复原作品。建筑外观、位置和尺寸有估算，校外街区为示意，并非学校官方网站或实地导航工具。

- 校园由 Blender 工程导出，室外场景基于 V13。人物造型、入口和室内导航使用 Three.js 实现。
- 选择体育馆、思源餐厅或教学楼，点击进入，或在人物模式面向正门前行。按 E 进出，按 V 切换第一人称。体育馆可在一楼天井和篮球场间切换。教学楼开放二层走廊和一间教室。室内为单独加载的区域，其他建筑仅有外观。
- 航拍模式会自动游览八个机位，可暂停、继续或拖动画面接管视角。大屏和手机均可使用。
- 鸟瞰模式下，拖动旋转，滚轮缩放，右键平移。手机支持双指缩放和平移。
- 人物漫游模式下，使用 WASD 或方向键行走，拖动画面转向，按住 Shift 跑步。手机使用左下角摇杆。点击底部地名可直接前往。
- 需要支持 WebGL 2 的浏览器。首次访问会下载约 20.2 MB 的资源。进入室内时按需加载约 2.1–4.8 MB。

网页使用 Three.js、Meshoptimizer 和 GLB 模型，由 GitHub Pages 托管。库的许可见 [THIRD-PARTY.txt](./THIRD-PARTY.txt)。

天空环境来自 Poly Haven 的 Kloofendal 48d Partly Cloudy Pure Sky（CC0）。
