以Windows与android端连麦为例(Windows端作为主播端/指挥中心)：

[Windows demo] [Windows推送、播放、合成、导播、连麦Demo本地下载](http://web1712221406366.gz01.bdysite.com/wp-content/uploads/2018/06/windows-推送-播放版-2018-06-01.zip)

**Windows端**

1. 打开"SmartMixStreamDemo.exe";

1. [视频] 选择期望的视频采集模式，并获取推荐的码流（码流可根据需求自行调整）；

1. [音频] 选择"采集扬声器" + "采集麦克风"，并选择"回音消除"、"噪音抑制"、"端点检测(VAD)"(可选);

1. [推送地址设置] 输入合流后的rtmp推送地址(可以直接推到CDN)，对应"RTMP推送地址1"，如"rtmp://player.daniulive.com:1935/hls/streammix"；

1. [推送地址设置] 输入原始rtmp推送地址，对应"RTMP原始流推送地址"，如"rtmp://player.daniulive.com:1935/hls/streamorg"；

1. [播放连麦互动rtmp] 在SmartMixStreamDemo.exe左下角播放器部分，在"播放URL"栏，输入android端的推送地址，如"rtmp://player.daniulive.com:1935/hls/streamandroid"；

[推送] 点击"推送"和"推送原始流"。

**Android端**

1. 打开SmartEchoCancellation.apk

1. [推送]根据需求，选择合适的分辨率和帧率，并选择"使用噪音抑制"，输入推送地址，如"rtmp://player.daniulive.com:1935/hls/streamandroid"，点击开始推送；

1. [播放]输入Windows推送的原始rtmp推送地址，如此次设置，输入 "rtmp://player.daniulive.com:1935/hls/streamorg"，点击开始播放。

至此，android和windows连麦基础设置完成，如第三方平台（windows/android/iOS）需要观看此次实时互动视频（连麦效果），**在播放端，输入合流后的rtmp推送地址**，此次demo为 "rtmp://player.daniulive.com:1935/hls/streammix"，即可完成播放。