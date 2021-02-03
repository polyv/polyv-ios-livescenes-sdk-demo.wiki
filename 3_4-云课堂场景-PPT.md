<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

- [1 功能概述](#1-%E5%8A%9F%E8%83%BD%E6%A6%82%E8%BF%B0)
- [2 初始化](#2-%E5%88%9D%E5%A7%8B%E5%8C%96)
- [3 播放](#3-%E6%92%AD%E6%94%BE)
- [4 代理回调处理](#4-%E4%BB%A3%E7%90%86%E5%9B%9E%E8%B0%83%E5%A4%84%E7%90%86)
- [5 浮窗](#5-%E6%B5%AE%E7%AA%97)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

### 1 功能概述

云课堂场景PPT是直播同步讲师端PPT信息、回放历史PPT信息，该功能是在`PLVLCMediaAreaView`中实现，集成[5_5 核心common-PPT](5_5%20核心common-PPT.md)中`PLVPPTView`来实现的功能。

### 2 初始化

```objective-c
PLVLCMediaAreaView.m

- (PLVPPTView *)pptView{
    if (!_pptView && self.channelType != PLVChannelTypeAlone) {
        _pptView = [[PLVPPTView alloc] init];
        _pptView.delegate = self;
        _pptView.backgroudImageView.image = [self getImageWithName:@"plvlc_media_ppt_placeholder"];
    }
    return _pptView;
}
```

### 3 播放

```objective-c
PLVLCMediaAreaView.m

- (void)setupModule{
    /// 注意：懒加载过程中(即Getter)，已增加判断，若场景不匹配，将创建失败并返回nil
    if (self.videoType == PLVChannelVideoType_Live) { // 视频类型为 直播
        /// 直播 模块
				/// ...
         
        /// PPT模块
        [self.floatView displayExternalView:self.pptView]; /// 无直播时的默认状态，是‘PPT画面’位于副屏(悬浮小窗)
        
    }else if (self.videoType == PLVChannelVideoType_Playback){ // 视频类型为 直播回放
        /// 直播回放 模块
				/// ...
		        
        /// PPT模块
        [self.floatView displayExternalView:self.pptView]; /// 默认状态，是‘PPT画面’位于副屏(悬浮小窗)
        [self.floatView showFloatView:YES userOperat:NO];
        [self.pptView pptStart:[PLVRoomDataManager sharedManager].roomData.vid];
        
    }
}

/// 播放器 ‘SEI信息’ 发生改变
- (void)playerPresenter:(PLVPlayerPresenter *)playerPresenter seiDidChange:(long)timeStamp newTimeStamp:(long)newTimeStamp{
    [self.pptView setSEIDataWithNewTimestamp:newTimeStamp];
}
```

### 4 代理回调处理

实现`PLVPPTViewDelegate`代理方法，代码如下：

```objective-c
PLVLCMediaAreaView.m

- (unsigned int)plvPPTViewGetPPTRefreshDelayTime:(PLVPPTView *)pptView{
    return self.inRTCRoom ? 0 : 5000;
}

/// PPT视图 PPT位置需切换
- (void)plvPPTView:(PLVPPTView *)pptView changePPTPosition:(BOOL)pptToMain{
    if (self.videoType == PLVChannelVideoType_Live){ // 视频类型为 直播
        /// 仅在 非观看RTC场景下 执行 (观看RTC场景下，由 PLVLCLinkMicAreaView 自行处理)
        if (self.inRTCRoom == NO) {
            if (pptToMain != self.pptOnMainSite) {
                [self.floatView triggerViewExchangeEvent];
            }
        }
    } else if (self.videoType == PLVChannelVideoType_Playback) { // 视频类型为 直播回放
        if (pptToMain != self.pptOnMainSite) {
            [self.floatView triggerViewExchangeEvent];
        }
    }
}

/// [回放场景] PPT视图 需要获取视频播放器的当前播放时间点
- (NSTimeInterval)plvPPTViewGetPlayerCurrentTime:(PLVPPTView *)pptView{
    return self.playerPresenter.currentPlaybackTime * 1000;
}
```

### 5 浮窗

云课堂场景中播放器和PPT分别在主屏（房间顶部显示区域`PLVLCMediaAreaView`）和浮窗`PLVLCMediaFloatView`中，点击浮窗时播放器和PPT互换位置的功能；

浮窗`PLVLCMediaFloatView`对象在`PLVLCMediaAreaView`中初始化并持有，显示是添加`PLVLCCloudClassViewController`的view上显示的。

具体代码可查看Demo中`PLVLCCloudClassViewController.m`和`PLVLCMediaAreaView.m`

