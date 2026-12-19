# 浚县第一中学 · 八一路校区漫游

[打开三维校园](https://luan-0328.github.io/xunxian-campus/)

国内访问较慢时，可以试试 CDN 加速线路（内容相同，静态资源走 jsDelivr）：

- 线路选择页：https://luan-0328.github.io/xunxian-campus/mirror/
- TestingCF：https://luan-0328.github.io/xunxian-campus/fast/
- Gcore：https://luan-0328.github.io/xunxian-campus/fast-gcore/
- Fastly：https://luan-0328.github.io/xunxian-campus/fast-fastly/
- Quantil：https://luan-0328.github.io/xunxian-campus/fast-quantil/

加速页的 HTML 仍来自 GitHub Pages（约 2 KB），样式、脚本、模型与导航数据由公共 CDN 提供；如果某个节点在你所在的网络不可用，换一条线路即可。更新站点后 CDN 可能有最多约 12 小时的缓存。

个人校园复原作品。建筑外观、位置和尺寸有估算，校外街区为示意，并非学校官方网站或实地导航工具。

- 校园由 Blender 工程导出，室外场景基于 V11。人物造型、入口和室内导航使用 Three.js 实现。
- 选择体育馆、思源餐厅或教学楼，点击进入，或在人物模式面向正门前行。按 E 进出，按 V 切换第一人称。教学楼开放二层走廊和一间教室。室内为单独加载的区域，其他建筑仅有外观。
- 航拍模式会自动游览八个机位，可暂停、继续或拖动画面接管视角。大屏和手机均可使用。
- 鸟瞰模式下，拖动旋转，滚轮缩放，右键平移。手机支持双指缩放和平移。
- 人物漫游模式下，使用 WASD 或方向键行走，拖动画面转向，按住 Shift 跑步。手机使用左下角摇杆。点击底部地名可直接前往。
- 需要支持 WebGL 2 的浏览器。首次访问会下载约 19.4 MB 的资源。进入室内时按需加载约 0.16–3.2 MB。

网页使用 Three.js、Meshoptimizer 和 GLB 模型，由 GitHub Pages 托管。库的许可见 [THIRD-PARTY.txt](./THIRD-PARTY.txt)。

天空环境来自 Poly Haven 的 Kloofendal 48d Partly Cloudy Pure Sky（CC0）。
