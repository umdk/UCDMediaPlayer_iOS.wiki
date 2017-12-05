## 快速集成

<a name="4.1"></a>
### 1 集成静态库
将UCDMediaPlayer的SDK解压后，将lib/Player文件夹复制到项目下，选择需要集成的target，在target->Build Phases->Link Binary With Libraries下，将libUCloudMediaPlayer.a添加进去，然后添加另外四个系统库：

* VideoToolbox.framework
* CoreMedia.framework
* MediaPlayer.framework
* AVFoundation.framework
* AudioToolbox.framework
* libz.tbd 或者 libz.dylib

![静态库集成](images/frameworks.png)

<a name="4.2"></a>
### 2 iOS9以上ATS配置

由于iOS9引入了AppTransportSecurity(ATS)特性，要求App访问的网络使用HTTPS协议，如果不做特殊设置，http请求会失败，所以需要开发者在工程中增加设置以便可以发送http请求，如下：

在info plist中增加字段：

\< key\>NSAppTransportSecurity\< /key\>

\< dict\>

 \< key\>NSAllowsArbitraryLoads\< /key\>

 \< true\>

\< /dict\>


<a name="4.3"></a>
### 3 集成代码
打开需要集成播放视频功能的视图源码，把如下代码复制并粘贴到你将播放视频的位置。  

step.1 导入头文件   

```
#import "UCloudMediaPlayer.h"
```  
step.2 初始化player   
</br>
初始化需要几个步骤：  

	* 准备需要视频播放的UIView;  

	* 新建player;     

	* 设置url，view;   

```
   __weak ViewController* weakSelf = self;
// 点播
//NSString *playString = @"https://mediademo.ufile.ucloud.com.cn/ucloud_promo_140s.mp4";
//UrlType urltype = UrlTypeHttp;

    // 直播
    NSString *playString = @"rtmp://live.hkstv.hk.lxdns.com/live/hks";
    UrlType urltype = UrlTypeLive;
    
    _uMediaPlayer = [[UCloudMediaPlayer alloc] init];
    [_uMediaPlayer showMediaPlayer:playString urltype:urltype frame:CGRectNull view:self.videoView completion:^(NSInteger defaultNum, NSArray *data) {
        // 设置player的相关controller，具体可详见demo中的PlayerManager
        // 关于uMediaPlayer.player相关配置，请在此设置，外部设置失败
        weakSelf.uMediaPlayer.player.scalingMode = MPMovieScalingModeAspectFit;
    }];
```  

<b>说明：本SDK中不带任何播放控件,demo中有UI以及播放器管理类，可供参考和使用。</b>

step.3 设置监听  
   
   当前SDK提供了多个Notificaton监听，具体可参考[消息通知](notification)
  
```
   [[NSNotificationCenter defaultCenter]addObserver:self
                        selector:@selector(handlePlayerNotify:)
                        name:(UCloudPlaybackIsPreparedToPlayDidChangeNotification)
                        object:nil];
   [[NSNotificationCenter defaultCenter]addObserver:self
                        selector:@selector(handlePlayerNotify:)
                        name:(UCloudPlayerPlaybackStateDidChangeNotification)
                        object:nil];
   [[NSNotificationCenter defaultCenter]addObserver:self
                        selector:@selector(handlePlayerNotify:)
                        name:(UCloudPlayerPlaybackDidFinishNotification)
                        object:nil];
   [[NSNotificationCenter defaultCenter]addObserver:self
                        selector:@selector(handlePlayerNotify:)
                        name:(UCloudPlayerLoadStateDidChangeNotification)
                        object:nil];
   [[NSNotificationCenter defaultCenter]addObserver:self
                        selector:@selector(handlePlayerNotify:)
                        name:(UCloudNaturalSizeAvailableNotification)
                        object:nil];
   [[NSNotificationCenter defaultCenter]addObserver:self
                        selector:@selector(handlePlayerNotify:)
                        name:(UCloudPlayerFirstVideoFrameRenderedNotification)
                        object:nil];
   [[NSNotificationCenter defaultCenter]addObserver:self
                        selector:@selector(handlePlayerNotify:)
                        name:(UCloudPlayerFirstAudioFrameRenderedNotification)
                        object:nil];
   [[NSNotificationCenter defaultCenter]addObserver:self
                        selector:@selector(handlePlayerNotify:)
                        name:(UCloudPlayerBufferingUpdateNotification)
                        object:nil];
   [[NSNotificationCenter defaultCenter]addObserver:self
                        selector:@selector(handlePlayerNotify:)
                        name:(UCloudPlayerDidSeekCompleteNotification)
                        object:nil];  
```   

setp.4 销毁播放器  

   播放器在shutdown之后只能停止了播放器继续播放和拉流，并没有释放掉player播放器，需要手动置空player；创建一个player播放器，需要shutdown和置空一次。如果两者未配对调用，将引发内存泄露。
     
```
    [_uMediaPlayer.player shutdown];
    [_uMediaPlayer.player.view removeFromSuperview];    //去除播放器视图渲染
    _uMediaPlayer.player = nil;

```

<a name="4.4"></a>
### 4 配置选项
UCDMediaplayer中汇集了一系列配置播放器的属性，包含：

|        属性/方法       |       功能      |       说明    |
|:------------------:|:---------------:|:-----------------|
|shouldAutoPlay|播放视频时是否需要自动播放|默认值是YES|
|urlType|播放类型|区分为本地视频，网络视频，直播视频，使用UrlTypeAuto程序会根据相关规则为你选择播放类型，如果是http-flv直播，请必须设置为UrlTypeLive，hls点播必须设置为UrlTypeHttp|
|videoDecodeMode|配置视频解码方式|默认值是UCDMediaDecodeModeSoftware|
|dropframeInterval|检测是否丢帧时间间隔设置|适用于直播，单位 ms，建议范围:5000-60000，默认为30000|
|cachedDuration|丢帧策略缓存时长阀值|适用于直播，单位 ms，建议范围:0-5000，默认为3000|
|bufferDuration|卡顿时的缓存时长|适用于直播，单位 ms，建议范围：1000-6000，默认为3000|
|prepareTimeout|播放准备完成超时时间设置，单位 ms|暂时适用于直播，默认10000，推荐范围5000-150000|
|getAVFrameTimeout|获取音频或视频帧超时设置，单位 ms|暂时适用于直播，默认10000，推荐范围5000-150000|
|videoToolboxEnabled|是否开启对视频部分的硬件解码|在软解模式下，默认为YES|
|dropFrameMode|追帧策略选择|针对直播有效，对于追帧策略的选择，DropFrameModeOnlyAudio丢弃音频，视频体现为快进效果；DropFrameModeAll丢弃音视频，直接跳帧，默认DropFrameModeAll|

#### 示例
```
  _mediaPlayer = [[UCloudMediaPlayer alloc] init];
    if (urlType == UrlTypeLive) {
        if ([path.pathExtension hasSuffix:@"m3u8"]) {
            //HLS如果对累积延时没要求，建议把setCachedDuration设置为0(即关闭消除累积延时功能)，这样播放过程中卡顿率会更低
            [_mediaPlayer setCachedDuration:0];
            [_mediaPlayer setBufferDuration:5000];
        }
        else {
            [_mediaPlayer setCachedDuration:2000];
            [_mediaPlayer setBufferDuration:2000];
        }
    }
    
    [_mediaPlayer showMediaPlayer:path urltype:urlType frame:CGRectNull view:self.view completion:^(NSInteger defaultNum, NSArray *data) {
        // config player view frame
    }];
```