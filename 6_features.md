<a name="6"></a>
# 特征说明

<a name="6.1"></a>
### 画面填充模式  
 
#### 描述
视频画面的填充模式，如无缩放，同比适配，满屏填充等效果
     
#### 声明
```
typedef NS_ENUM(NSInteger, MPMovieScalingMode) {
    MPMovieScalingModeNone,  
    MPMovieScalingModeAspectFit,  
    MPMovieScalingModeAspectFill,  
    MPMovieScalingModeFill  
};
```

#### 变量 
* MPMovieScalingModeNone — 无缩放  
* MPMovieScalingModeAspectFit — 同比适配，某个方向会有黑边  
* MPMovieScalingModeAspectFill — 同比填充，某个方向的显示内容可能被裁剪  
* MPMovieScalingModeFill — 满屏填充，与原始视频比例不一致

#### 说明
通过`scalingMode`属性来设置／获取当前所放模式，播放前或者播放中设置均生效。

#### 示例代码 
```
_uMediaPlayer.scalingMode = MPMovieScalingModeAspectFit;
```

<a name="6.2"></a>
### 点播续播
#### 描述
对于点播文件，可以实现从指定位置开始播放的功能
      
#### 使用方法
1. 监听到UCloudPlaybackIsPreparedToPlayDidChangeNotification通知时，将`currentPlaybackTime`设置为期望开始播放的时间点，单位是秒

#### 注意事项
该方法只针对点播文件有效，对于直播无效

#### 可用场景
* 切换不同清晰度流的情况
首先需要先记录当前播放的时间点`self.currentPlayTime=_uMediaPlayer.player.currentPlaybackTime;`，停止当前播放器的播放`[_uMediaPlayer.player shutdown];`，重新创建新的播放器，当收到`UCloudPlaybackIsPreparedToPlayDidChangeNotification`通知时，设置新的播放器的`currentPlaybackTime`.

<a name="6.3"></a>
## 解码模式 

播放器提供了软解、硬解等多种视频解码方式， 可满足不同层次的需求。
     
### 一、解码方式
```
typedef NS_ENUM(NSInteger, UCDMediaDecodeMode) {
    UCDMediaDecodeModeSoftware,
    UCDMediaDecodeModeHardware,
};

```

* UCDMediaDecodeModeSoftware — 使用FFmpeg解码，并根据`videoToolboxEnabled`属性判定是否使用VideoToolBox进行硬件解码  
* UCDMediaDecodeModeHardware — 使用系统播放器解码播放

### 二、说明

1. 通过`videoDecodeMode`属性来设置／获取当前配置的解码方式，只在播放前配置生效;

2. 在使用VideoToolBox解码h.264视频格式时，如果无法正确解出视频帧，则会自动切换到软解；

### 三、性能及功能对比
| 性能 | 软解 | VideoToolBox |
| :----: | :----: | :----: |
| 内存占用 | 高 | 低|
| CPU占用 | 高 | 低 |
| 温度 | 高 | 低 |
| 耗电量 | 高 | 低 |


| 功能 | 软解 | VideoToolBox |
| :----: | :----: | :----: |
| 视频格式| 全格式 | H.264|
| 双指缩放/旋转| 支持 | 支持 |
| 填充模式 | 支持 | 支持 |
| 画面旋转/镜像 | 支持 | 支持 |
| 截图 | 支持 | 支持 |


### 四、示例代码 
```
_uMediaPlayer.videoDecodeMode = UCDMediaDecodeModeSoftware;
```

<a name="6.4"></a>
### 结束原因  

#### 描述  
播放结束的具体原因，如播放完成，播放出现错误等
     
#### 声明  
```
typedef NS_ENUM(NSInteger, MPMovieFinishReason) {
     MPMovieFinishReasonPlaybackEnded,
     MPMovieFinishReasonPlaybackError,
     MPMovieFinishReasonUserExited
};
````

#### 变量  
* MPMovieFinishReasonPlaybackEnded - 播放结束  
* MPMovieFinishReasonPlaybackError - 播放错误  
* MPMovieFinishReasonUserExited - 用户主动退出  

#### 说明  
* 当接收到UCloudPlayerPlaybackDidFinishNotification通知时，可通过userInfo字典中关键字MPMoviePlayerPlaybackDidFinishReasonUserInfoKey查询具体的结束原因
* 当结束原因为MPMovieFinishReasonPlaybackError时，userInfo字典中的关键字error指明了具体的错误码。

#### 示例代码 
```
    if ([noti.name isEqualToString:UCloudPlayerPlaybackDidFinishNotification])
    {
        MPMovieFinishReason reson = [[noti.userInfo objectForKey:MPMoviePlayerPlaybackDidFinishReasonUserInfoKey] integerValue];
        SubErrorCode subErrorCode = 0;
        id erroVaule =  [noti.userInfo objectForKey:@"error"];
        if (erroVaule &&([erroVaule isKindOfClass:[NSString class]]|| [erroVaule isKindOfClass:[NSNumber class]])) {
           subErrorCode =  [erroVaule integerValue];
        } 
       
        if (reson == MPMovieFinishReasonPlaybackEnded)
        {
            [self.controlVC stop];
        }
        else if (reson == MPMovieFinishReasonPlaybackError)
        {
            self.current = _mediaPlayer.player.currentPlaybackTime;
            NSLog(@"player manager finish reason playback error! subErrorCode:%ld",(long)subErrorCode);
        }
    }
```

<a name="6.5"></a>
## 直播延时控制

因为网络抖动等原因，直接播放直播流，会出现延时越来越大的情况。播放SDK特提供延时控制，可以保证观众和主播端画面固定的延时。

### 1. 定义
```
@property (assign, nonatomic) NSInteger             dropframeInterval;
@property (assign, nonatomic) NSInteger             cachedDuration;
@property (assign, nonatomic) NSInteger             bufferDuration;
```

**播放过程前设置**

### 2. 示例代码
```
_uMediaPlayer.dropframeInterval = 30000;
_uMediaPlayer.dropframeInterval = 3000;
_uMediaPlayer.dropframeInterval = 3000;
```

### 3. 说明
dropframeInterval 检测是否丢帧时间间隔设置，适用于直播，单位 ms，建议范围:5000-60000，默认为30000

cachedDuration 丢帧策略缓存时长阀值，适用于直播，单位 ms，建议范围:0-5000，默认为3000。
* 当 cachedDuration > 0，播放器会触发追帧策略，缩短播放延时。cachedDuration <= 0 不启用。

bufferDuration 卡顿时的缓存时长，适用于直播和点播，单位 ms，建议范围：1000-6000，默认为3000。
* 当播放器发生卡顿开始缓存时，缓冲视频数据时长为bufferDuration。该值越大卡顿缓冲时间越长，但是后续卡顿率会有所降低。当bufferDuration设置为0时，播放器将不发生缓冲，有数据则即刻播放，对网络比较敏感，容易发生卡顿，如果对延时要求不高的可以适当设置cachedDuration缓存一定量的音视频数据 

* 如果不进行缓冲或者缓冲特别小，当网络发生抖动时，直播会频繁的出现卡顿

* 如果缓冲过大或者将所有数据全部缓冲，当直播服务器端缓冲的数据过多时在开播后不会进行追赶，导致直播延迟变高

* 在`dropframeInterval`时间间隔内监测`cachedDuration`相关值，当缓冲时长小于设置的值时，不会进行任何操作，正常播放。当缓冲的时长超过设置的值时，将会丢弃旧的数据进行追赶，使直播的延时控制在`cachedDuration`的值之内，如果卡顿现象严重，可以对`bufferDuration`进行相关调优设置。

* 延时和卡顿是相对的，需要对其进行一个折中。

### 4. HLS延时说明
在使用HLS播放时出现**严重的观看卡顿**，如果对累积延时没要求，建议把`cachedDuration`设置为0(即关闭消除累积延时功能)，这样播放过程中卡顿率会更低，并可根据自身情况将`bufferDuration`加大或降低。

### 5. 建议
#### 5.1 卡顿查询
直播过程中，需要开发者在播放器上层自己监控播放卡顿情况，如何获取卡顿信息请见[loadState](6_features#6.7)。

#### 5.2 卡顿处理
* 延时扩大阈值

直播观看过程中，如果发现频繁的卡顿(此时观众网络环境比较差，或者下行带宽不足)，建议适量扩大`bufferDuration`。

可以设置一个阈值，在一定播放时间内，卡顿系数超过阈值则扩大`bufferDuration`。

例：1分钟出现3-6次以上，`bufferDuration`增加2秒。

<a name="6.6"></a>
## 点播缓冲控制

### 1. 功能描述
点播环境中，因为数据下载的速度要高于视频播放的速度，所以在播放点播过程中不需要像直播追帧跟进，可以很快的将点播数据下载到本地进行缓存，播放时从缓存中读取数据，从而防止在播放过程中因为一小段时间网络变差导致无法连续播放。但是如果点播文件比较大，对缓冲大小不做限制时会将全部数据缓冲到本地而占用大量内存，所以引入了点播缓冲控制功能，使得缓冲数据的大小控制在设置的值之内。因此可对`bufferDuration`来设置缓存时长。

<a name="6.7"></a>
## 加载状态（播放卡顿相关）

使用加载情况，可以监控播放过程中的卡顿情况。

### 1. 描述
说明视频当前加载状态，如加载中，加载完成等

### 1.1 卡顿情况的控制
播放过程中的卡顿和两个因素相关：
1. 观看拉流的速率
1. 播放器缓存长度

**卡顿优化：[播放延时控制](6_features#6.5)**, 文章中提供了如何控制延时来实现卡顿率和延时的平衡。对于拉流环境恶劣的用户，建议通过卡顿率配置相关项来降低卡顿率。

### 2. 声明
```
typedef NS_OPTIONS(NSUInteger, MPMovieLoadState) {
    MPMovieLoadStateUnknown        = 0,
    MPMovieLoadStatePlayable       = 1 << 0,
    MPMovieLoadStatePlaythroughOK  = 1 << 1,
    MPMovieLoadStateStalled        = 1 << 2,
};
```

#### 2.1 常量说明
* MPMovieLoadStateUnknown - 加载情况未知  
* MPMovieLoadStatePlayable - 加载完成，可以播放  
* MPMovieLoadStatePlaythroughOK - 加载完成，如果shouldAutoPlay为YES，将自动开始播放  
* MPMovieLoadStateStalled - 加载中 

#### 2.2 属性说明
* 通过`loadState`属性(只读)获取当前加载状态
* 当接收到UCloudPlayerLoadStateDidChangeNotification通知时应调用`loadState`获取一下当前播放器的加载状态；

### 3. 卡顿说明
#### 3.1 卡顿次数统计
SDK暂未提供相关接口，需自行实现。
当出现MPMovieLoadStateStalled 时，说明当前播放出现卡顿，画面停止等待拉流满足开播条件：此时卡顿加一。
当出现MPMovieLoadStatePlayable 或者MPMovieLoadStatePlaythroughOK，说明经历卡顿后，拉流填充buffer完成，播放状态转为开始播放，画面和声音进入渲染：此时统计此时卡顿耗时，并累积起来。

### 4. 示例代码 
```
if ([noti.name isEqualToString:UCloudPlayerLoadStateDidChangeNotification])
{
    if ([_mediaPlayer.player loadState] == MPMovieLoadStateStalled)
    {
        //网速不好，开始缓冲
        [self showLoadingView];
    }
    else if ([_mediaPlayer.player loadState] == (MPMovieLoadStatePlayable|MPMovieLoadStatePlaythroughOK))
    {
        //缓冲完毕
        [self hideLoadingView];
    }
}
```

 <a name="6.8"></a>
### 播放状态

#### 描述
说明播放器当前所处状态，如正在播放，暂停播放等

#### 声明  
```
typedef NS_ENUM(NSInteger, MPMoviePlaybackState) {
    MPMoviePlaybackStateStopped,
    MPMoviePlaybackStatePlaying,
    MPMoviePlaybackStatePaused,
    MPMoviePlaybackStateInterrupted,
    MPMoviePlaybackStateSeekingForward,
    MPMoviePlaybackStateSeekingBackward
};
```
    
#### 变量
* MPMoviePlaybackStateStopped - 播放停止  
* MPMoviePlaybackStatePlaying - 正在播放  
* MPMoviePlaybackStatePaused - 播放暂停  
* MPMoviePlaybackStateInterrupted - 播放被打断  
* MPMoviePlaybackStateSeekingForward - 向前seeking中  
* MPMoviePlaybackStateSeekingBackward - 向后seeking中 
  
#### 说明
* 通过`playbackState`属性(只读)获取当前播放状态
* 当接收到UCloudPlayerPlaybackDidFinishNotification和UCloudPlayerPlaybackStateDidChangeNotification通知时应调用playbackState获取一下当前播放器状态

#### 示例代码 
```
if ([noti.name isEqualToString:UCloudPlayerPlaybackStateDidChangeNotification]) {
    NSLog(@"------------------------");
    NSLog(@"player playback state: %ld", (long)_uMediaPlayer.player.playbackState);
    NSLog(@"------------------------");
}
```

<a name="6.9"></a>
## 消息通知

播放过程中发生较为重要的变化时会发送通知，用户需要监听这些通知，捕获到消息时做出相应处理，以获得更好的用户体验。

### 1. 支持的消息通知
#### UCloudPlaybackIsPreparedToPlayDidChangeNotification 

* 播放器完成对视频文件的初始化时发送此通知

#### UCloudPlayerScalingModeDidChangeNotification

* 视频缩放填充模式改变通知

#### UCloudPlayerPlaybackDidFinishNotification
  
* 正常播放结束或者因为错误播放失败时发送此通知
* userInfo字典中，关键字MPMoviePlayerPlaybackDidFinishReasonUserInfoKey指明了具体的结束原因，详细可参考`MPMovieFinishReason`
* 当结束原因为MPMovieFinishReasonPlaybackError时，userInfo字典中的关键字error指明了具体的错误码

#### UCloudPlayerPlaybackStateDidChangeNotification

* 播放状态发生改变时发送此通知


#### UCloudPlayerLoadStateDidChangeNotification
  
* 数据加载状态发生改变时发送此通知

该通知表征了当前播放过程中的卡顿情况，可以在此使用卡顿计数算法。

#### UCloudNaturalSizeAvailableNotification
  
* 第一次检测出视频的宽高或者播放过程中宽高发生改变时发送此通知

#### UCloudPlayerFirstVideoFrameRenderedNotification
  
* 渲染第一帧视频时发送此通知

#### UCloudPlayerFirstAudioFrameRenderedNotification

* 渲染第一帧音频时发送此通知

#### UCloudPlayerDidSeekCompleteNotification

* seek完成的通知

#### UCloudPlayerBufferingUpdateNotification
* 缓冲buffer变更，直播下cachedDuration>0才生效

<a name="6.10"></a>
## 倍速播放

播放SDK提供正向倍速播放的功能，可自由选择播放的速度，如快速播放、慢速播放、正常倍速播放。

### 1. 定义

@property (nonatomic) float playbackRate

### 2. 说明
* 取值范围为0.5-2.0，其中播放速度在[0.5, 1.0)区间内为慢速播放，等于1.0时为正常速度播放，在（1.0, 2.0]区间内为快速播放
* 播放前及播放过程中设置均有效果
* 倍速播放需根据自身网络情况调整

<a name="6.11"></a>
## 播放跳转seek

**缓存内Seek**是指用户Seek的目标位置在播放器的缓存内时，可直接Seek值目标位置  
> 默认支持cache内seek

### 1. 缓存内seek
下面简单对比**普通Seek**和**缓存内Seek**的特点

#### 1.1 普通Seek
播放器原有的Seek操作大致分为以下三个步骤：

1. 清除已经缓存的数据
2. 找到离Seek目标位置最近的关键帧，以该关键帧为最终Seek的目标位置
3. 请求最终Seek目标位置的数据

点播场景下，播放器会缓存较多数据，这样操作可能会重复下载部分数据，在网络较差的情况下会引发卡顿，用户体验并不是非常好。 

#### 1.2 缓存内Seek
该功能可大致分为两个步骤：

1. Seek目标位置在播放器的缓存内，则会使用缓存内Seek
2. 反之则如同**普通Seek**

### 2. seek的接口
播放点播文件时可以通过以下方式调整播放进度和位置：
* 普通seek，在指定seek点前寻找关键帧。seek位置和起播位置会有误差，误差最大在一个gop。
      
### 3. 普通seek
与MPMoviePlayerController相同的属性
`@property (nonatomic) NSTimeInterval currentPlaybackTime`
  
#### 3.1 示例代码  
```
if (_uMediaPlayer.player) {
     _uMediaPlayer.player.currentPlaybackTime = 40;
}
```

<a name="6.12"></a>
## 截取当前时刻播放的视频图像

### 1. 通过播放器获取
#### 1.1 方法 
- (UIImage *)thumbnailImageAtCurrentTime;

#### 1.2 说明

* 该方法获取到的图像为当前时刻显示在UIView上的图像

#### 1.3 示例代码  
```
[_uMediaPlayer.player thumbnailImageAtCurrentTime];
```

<a name="6.13"></a>
## 音量控制

播放SDK提供音量控制的功能，可自由选择播放音量，不根据系统音量调节自己所需，可静音，可放大。

### 1. 定义

@property (nonatomic) float playbackVolume;

### 2. 说明
* 取值范围为0-2.0，1.0时为正常音量播放

