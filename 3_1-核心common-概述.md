保利威多场景的核心 common 模块位于 `PolyvLiveCommonModule` 文件夹之下，提供多个场景共用的通用模块，上层例如云课堂场景 `PolyvLiveCloudClassScene`，直播带货场景 `PolyvLiveEcommerceScene`，手机开播场景  `PolyvLiveStreamerScene` 都依赖 common 层的基础模块进行开发。

`PolyvLiveCommonModule` 文件夹的目录结构如下：

```
.
└── PolyvLiveCommonModule
	└── GeneralUI
		├── PLVBaseNavigation
		├── PLVAdvView
		├── PLVPlayerLogoView
		├── PLVAlbumView
		├── PLVEmoticons
		├── PLVKeyboard
		├── PLVMarquee
		├── PLVPageController
		├── PLVPhotoBrowser
		├── PLVProgressSlider
		└── PLVDanMu
    └── Modules
    	├── Room
    	├── PPT
    	├── Chatroom
    	├── Interact
    	├── LinkMic
    	└── Player
```

GeneralUI 文件夹提供了一些多场景通用的 UI 控件，Modules 文件夹提供了各个功能的基础模块：

1. Room

   提供直播间的登陆辅助类 `PLVRoomLoginClient` 和直播间数据管理器类 `PLVRoomDataManager`

2. PPT

   提供通用的 PPT 视图 `PLVPPTView`

3. Chatroom

   提供了聊天室模块的 presenter 类 `PLVChatroomPresenter`

4. Interact

   提供各个互动功能的封装类和支持各种互动类型的互动视图 `PLVInteractView`

5. LinkMic

   提供了连麦模块的 presenter 类 `PLVLinkMicPresenter`

6. Player

   提供了播放器模块的 presenter 类 `PLVPlayerPresenter`