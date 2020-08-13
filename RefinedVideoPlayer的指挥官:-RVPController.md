在之前学习了RefinedVideoPlayer的简单用法以后, 聪明的你一定已经发现了RefinedVideoPlayer的大体结构(~没发现也不要紧~). RefinedVideoPlayer由两个部分构成: 

- 作为Widget的RefinedVideoPlayer本体, 以及

- 掌控RefinedVideoPlayer内部状态, 操纵RefinedVideoPlayer实现播放, 暂停, 全屏等功能的RVPController.

作为一名Flutter开发者, 不论是初学者还是老司机, Widget是一定会用的. 作为一名插件使用者, RefinedVideoPlayer也不过是一个像Container那样的Widget罢了, 没有神奇的地方, 所以在第一章里我们不会过多涉及RefinedVideoPlayer的部分. 当兴趣足以支撑你走向后面的章节以后, 我们会剖开RefinedVideoPlayer, 逐渐了解到Flutter视频播放的简单工作原理, 为自己实现一个XXVideoPlayer铺路. 

现在我们要学习的, 是如何掌控RefinedVideoPlayer的全部状态信息, 以及如何操作RefinedVideoPlayer实现自己想要实现的功能.

## 1. RefinedVideoPlayer都有哪些成员变量捏?

万事开头难(~然后更难, 然后更更难, 然后放弃~), 咱们先来看看RVPController的部分源码:

```dart
  // 上面👆忽略了很多代码
  String url = "";
  final ValueNotifier<bool> isFullScreen = ValueNotifier(false);
  final ValueNotifier<Size> size = ValueNotifier(Size(16, 9));
  final ValueNotifier<Duration> duration = ValueNotifier(Duration.zero);
  final ValueNotifier<Duration> position = ValueNotifier(Duration.zero);
  final ValueNotifier<Duration> initialPosition = ValueNotifier(Duration.zero);
  final ValueNotifier<RVPState> state = ValueNotifier(RVPState.STOPPED);
  final ValueNotifier<double> speed = ValueNotifier(1);
  final ValueNotifier<double> volume = ValueNotifier(0);
  final ValueNotifier<double> initialVolume = ValueNotifier(0);
  final ValueNotifier<double> brightness = ValueNotifier(0);
  final ValueNotifier<double> initialBrightness = ValueNotifier(0);

  void Function() _onInited;
  void Function() _onPlaying;
  void Function() _onPaused;
  void Function() _onStopped;
  void Function() _onTimeChanged;
  void Function(String detail) _onError;
  // 下面👇也忽略了很多代码
```

看起来好像也没那么难, 是吧. 聪明的朋友可能已经看出来了, 但鄙人还是要稍微解释亿下下. 这里的ValueNotifier看起来好像既熟悉又陌生, 其实目前这个阶段, 你大可将上面的代码看成是这样的:

```dart
  // 上面👆忽略了很多代码
  String url = "";
  bool isFullScreen = false;
  Size size = Size(16, 9);
  Duration duration = Duration.zero;
  Duration position = Duration.zero;
  Duration initialPosition = Duration.zero;
  RVPState state = RVPState.STOPPED;
  double speed = 1;
  double volume = 0;
  double initialVolume = 0;
  double brightness = 0;
  double initialBrightness = 0;

  void Function() _onInited;
  void Function() _onPlaying;
  void Function() _onPaused;
  void Function() _onStopped;
  void Function() _onTimeChanged;
  void Function(String detail) _onError;
  // 下面👇也忽略了很多代码
```

这样看起来, 相信你的内心一定轻松了很多: 什么嘛, 不过就是这样而已啊, 就这就这就这? 别急, ValueNotifier在后面是有妙用的, 咱们姑且只看看变量的意思吧~

| 变量名称     | 变量含义                                                     | 默认值           | 默认值设定缘由                                               |
| ------------ | ------------------------------------------------------------ | ---------------- | ------------------------------------------------------------ |
| url          | 视频播放的地址. 暂时只支持播放网络视频, 本地视频的播放暂未经过测试, 有问题的话直接Issue里给爷反馈(~~嚣张.jpg~~) | ""               | 没有视频的话不就是空串的嘛...                                |
| isFullScreen | 当前RefinedVideoPlayer是否为全屏模式                         | false            | 播放器默认不是全屏模式. 需要注意的是, 播放器初始状态请务必设定成false, 不要提前设置全屏模式(true). |
| size         | 当前视频播放器的尺寸                                         | Size(16,9)       | 默认的视频比例是16/9                                         |
| duration     | 当前视频的大小                                               | Duration.zero    | 在没获取到视频完整信息时, 就会假定视频时长为0                |
| position     | 当前视频播放进度                                             | Duration.zero    | 视频播放时的初始位置不都是0s嘛                               |
| state        | 当前视频播放器的状态                                         | RVPState.STOPPED | 当视频没有加载好的时候, 默认状态置为STOPPED, 此时一切的视频播放器操作都不会被处理, 安全 |
