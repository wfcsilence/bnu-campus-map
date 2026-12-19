# 北京师范大学立体校园地图

[![校园鸟瞰与楼宇索引](docs/campus.png)](https://wfcsilence.github.io/bnu-campus-map/)

**[在线浏览](https://wfcsilence.github.io/bnu-campus-map/)** · **[自然光影版](https://wfcsilence.github.io/bnu-campus-map/natural.html)** · [离线下载](https://github.com/wfcsilence/bnu-campus-map/releases/tag/v1.0.0) · [查看源码](index.html) · [反馈问题](https://github.com/wfcsilence/bnu-campus-map/issues/new/choose)

从南门沿中轴线向北，经过京师广场的喷泉和国旗杆，就能看到前主楼前的花丛。也可以从楼宇索引选一个熟悉的地方，旋转视角看看它的另一面。

这是个人制作的非官方校园地图。建筑外观、尺寸和部分位置为示意，实际通行请以校方公告和现场标识为准。

## 从鸟瞰到漫游

- **找楼**　搜索名称或点击楼体、标注和索引，聚焦目标。用顶部菜单切换普通版与自然光影版。
- **看全校**　滚轮缩放，左键拖动平移，右键拖动旋转。触屏单指旋转，双指缩放和平移。
- **逛校园**　在自然光影版底部选择定点漫游或自由步行。回到立体地图后可以继续调整时间和季节。
- **第一次来北师大**　点击地图左上方「新访客导览」，先看南门到主楼的四站路线，再逐站浏览；蓝色虚线是示意路线，不是实时导航。
- **分享地点或从这里出发**　从索引或地图点开地点，「复制地点链接」可分享；「从这里出发」在该地点附近进入室外自由步行，普通版会自动切到自然光影版。

[![京师广场的草坪、木铎、喷泉与前主楼](docs/square.png)](docs/square.png)

## 晨曦路的一天

将镜头移到操场南侧的晨曦路，拖动时间轴从清晨到傍晚。银杏和灯杆的影子会扫过沥青路面。换到秋季，还能看到两侧树冠变黄。

[![晨曦路沿线的球场、银杏与路面投影](docs/avenue.png)](docs/avenue.png)

## 离线使用

下载 [普通版 HTML](https://github.com/wfcsilence/bnu-campus-map/releases/download/v1.0.0/bnu-campus-map.html) 或 [自然光影版 HTML](https://github.com/wfcsilence/bnu-campus-map/releases/download/v1.0.0/bnu-campus-map-natural.html)，用支持 WebGL 的浏览器打开。两个文件都包含完整地图，仅默认视图不同。地图浏览无需联网，打开外部参考链接需要网络。

GitHub Pages 从 main 分支根目录发布。[普通版源码](index.html) 和 [光影版源码](natural.html) 均包含样式、脚本与资源。

## 项目贡献与致谢

- @wfcsilence 提出创作方向，提供校园照片与布局参考，逐栋校对建筑、道路和景观。
- @codex 参与建模、交互与光影实现、测试及发布。

底图参考北京师范大学信息网络中心 2024 年 3 月校园平面图，建筑参考配套三维示意图、[校基建处建筑风貌](https://jijianchu.bnu.edu.cn/gcgk/jzfm/index.html)及现场资料。部分轮廓和点位数据来自 [© OpenStreetMap 贡献者](https://www.openstreetmap.org/copyright)（ODbL）。木铎实景照片由三猎摄于 2016 年，已缩小，[照片原件](https://commons.wikimedia.org/wiki/File:北师大木铎.jpg)按 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 提供。更多来源见页面内的地图说明。

页面内嵌 [Three.js](https://github.com/mrdoob/three.js)，保留其版权及 MIT 许可文本。校徽、地图和照片等素材的权利归各自权利人所有。
