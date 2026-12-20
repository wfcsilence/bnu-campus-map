# 北京师范大学立体校园地图

[![校园鸟瞰与楼宇索引](docs/campus.png)](https://wfcsilence.github.io/bnu-campus-map/)

**[在线浏览](https://wfcsilence.github.io/bnu-campus-map/)** · [离线下载](https://github.com/wfcsilence/bnu-campus-map/releases/tag/v2.0.0) · [查看源码](index.html) · [反馈问题](https://github.com/wfcsilence/bnu-campus-map/issues/new/choose)

从南门沿中轴线向北，经过京师广场的喷泉和国旗杆，就能看到前主楼前的花丛。也可以从楼宇索引选一个熟悉的地方，旋转视角看看它的另一面。

这是个人制作的非官方校园地图。建筑外观、尺寸和部分位置为示意，实际通行请以校方公告和现场标识为准。

## 2.0 更新

从南门出发，经京师广场喷泉到前主楼。现在可以自己排路线，或把某栋楼的链接直接发给朋友。

[完整更新记录和参考资料](CHANGELOG.md) · [下载 2.0](https://github.com/wfcsilence/bnu-campus-map/releases/tag/v2.0.0)

![从南门经京师广场喷泉到前主楼的路线实测](docs/route.png)

## 从鸟瞰到漫游

- **找楼**　搜索名称或点击楼体、标注和索引，聚焦目标。用顶部菜单切换普通版与自然光影版。
- **看全校**　滚轮缩放，左键拖动平移，右键拖动旋转。触屏单指旋转，双指缩放和平移。
- **逛校园**　在自然光影版底部选择定点漫游或自由步行。回到立体地图后可以继续调整时间和季节。
- **路线规划**　从顶部打开路线规划，按顺序选择起点、途经点和终点，可反转路线。蓝线连接各站附近的室外位置，优先沿道路并避开楼体。点全程重新居中，编辑可更换站点。模型未包含实时门禁和施工信息，请以现场为准。
- **分享地点或从这里出发**　从索引或地图点开地点，「复制地点链接」可分享；「从这里出发」在该地点附近进入室外自由步行，普通版会自动切到自然光影版。

[![京师广场的草坪、木铎、喷泉与前主楼](docs/square.png)](docs/square.png)

## 手机操作与观景

手机打开时页面横向显示。进入自由步行后，左手推拉摇杆前进、后退，右手拖动转向。地图模式下单指旋转，双指平移和缩放。

自然光影版默认按北京时间模拟太阳位置。手动选季节或拖动时间轴会暂停同步。打开「观景」可以恢复同步、进入纯净观景或导出不带界面的 PNG。

## 晨曦路的一天

将镜头移到操场南侧的晨曦路，拖动时间轴从清晨到傍晚。银杏和灯杆的影子会扫过沥青路面。换到秋季，还能看到两侧树冠变黄。

[![晨曦路沿线的球场、银杏与路面投影](docs/avenue.png)](docs/avenue.png)

## 离线使用

[下载 2.0 单文件地图](https://github.com/wfcsilence/bnu-campus-map/releases/download/v2.0.0/bnu-campus-map.html)，用支持 WebGL 的浏览器打开。普通版和自然光影版可在页面顶部切换，地图资源均已内嵌。分享链接和访问外部资料需要联网。

GitHub Pages 从 main 分支根目录发布。[index.html](index.html) 包含页面、脚本与资源。历史版本见 [1.0 发布页](https://github.com/wfcsilence/bnu-campus-map/releases/tag/v1.0.0)。

## 项目贡献与致谢

**模型来源与改动**　部分模型改编自 Xiang-Sanshan 的[《风过木铎》与《木铎金声 · 京师广场》v2.0.0](https://github.com/Xiang-Sanshan/bnu-jingshi-blender/releases/tag/v2.0.0)，原项目可授权的模型采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)。涉及前后主楼、图书馆、广场局部、木铎、生物园温室、牡丹园部分铺地和园景构件、双翼庭园灯等。京师学堂牌匾也参考了该项目的模型。本地图对相关网格做了简化、位置配准、材质重制和网页适配。第三方题刻、校徽、建筑原作等权利归各自权利人。

本轮依据实拍、校医院平面图、地点分类表和模型截图调整。详细迭代与太阳位置算法见 [2.0 记录](CHANGELOG.md)。

- @wfcsilence 提出创作方向，提供校园照片与布局参考，逐栋校对建筑、道路和景观。
- 卜卜 Dot 参与导览、地点分享、移动布局和项目说明的早期迭代。
- @codex 参与建模、交互与光影实现、测试及发布。

底图参考北京师范大学信息网络中心 2024 年 3 月校园平面图，建筑参考配套三维示意图、[校基建处建筑风貌](https://jijianchu.bnu.edu.cn/gcgk/jzfm/index.html)及现场资料。部分轮廓和点位数据来自 [© OpenStreetMap 贡献者](https://www.openstreetmap.org/copyright)（ODbL）。木铎实景照片由三猎摄于 2016 年，已缩小，[照片原件](https://commons.wikimedia.org/wiki/File:北师大木铎.jpg)按 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) 提供。更多来源见页面内的地图说明。

页面内嵌 [Three.js](https://github.com/mrdoob/three.js)，保留其版权及 MIT 许可文本。校徽、地图和照片等素材的权利归各自权利人所有。
