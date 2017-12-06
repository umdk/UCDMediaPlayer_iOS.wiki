### 超时

#### 1. 使用说明
```
@property (assign, nonatomic) NSInteger             prepareTimeout;

@property (assign, nonatomic) NSInteger             getAVFrameTimeout;
```
参数说明
* prepareTimeout，暂时适用于直播,播放前设置有效，播放准备完成超时时间设置，单位ms，默认10000，推荐范围5000-150000，超时会收到UCloudPlayerPlaybackDidFinishNotification消息
* getAVFrameTimeout, 暂时适用于直播，播放前设置有效，获取音频或视频帧超时设置，单位 ms，默认10000，推荐范围5000-150000，超时会收到UCloudPlayerPlaybackDidFinishNotification消息

#### 2. 错误码
```
typedef NS_ENUM(NSInteger, SubErrorCode)
{
    ///默认错误
    SubErrorCodeDefault = 0,
    ///准备播放超时
    SubErrorCodePrepareTimeout = 6,
    ///获取音频或视频帧超时
    SubErrorCodeAVFrameTimeout = 7,
};
```

#### 3. prepareTimeout
不同的CDN厂商处理拉流请求是不一样的，当从CDN节点拉取直播流时，如果流名不存在，则在10秒后会收到`SubErrorCodePrepareTimeout`拉流准备播放超时

#### 4. getAVFrameTimeout
当直播流已经开播，过程中也可能出现长时间拉取不到流的情况。一般这时候有几种原因：
* 主播网络切换，正在断流重连；
* 主播关闭了房间，没有音视频数据推流；
* 源站数据异常，CDN回源拉取数据失败；
* CDN节点内部异常，无法给播放器提供新数据；
* 播放器所在网络异常，无法连接CDN；

当超过getAVFrameTimeout阈值时，视为获取音频或视频数据超时。具体表现为：
* 播放之前缓存(cache)的音视频流，播放完声音停止并且画面卡住；
* SDK发送UCloudPlayerPlaybackDidFinishNotification通知，并提示相关错误码；

***注意：***
> 主播网络切换时，主播端会进行断流重连，重新连上并推流取决于主播端的网络。为了兼容该场景，建议直播时根据使用的CDN来设置getAVFrameTimeout值，SDK默认使用10000ms(10s)。

##### 5.3 播放端切换到后台一段时间后重新切换到前台  
* 当APP拥有后台播放音频权限时播放不受影响  
* 当APP没有后台播放音频权限时，由于后台期间无法与CDN通信，将有可能出现播放失败。