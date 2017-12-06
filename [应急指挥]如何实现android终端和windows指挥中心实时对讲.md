**1.Android端：使用SmartEchoCancellation demo**

a)获取指挥中心音视频：

点击“输入url”，并输入指挥中心推送的rtmp url，然后点击“开始播放”即可；

b)推送音视频到指挥中心：

选择需要推送的音视频类型、分辨率、水印等设置信息，点击“启用噪音抑制”，输入推流url，点击“开始推流”即可(SmartEchoCancellation demo默认回音消除已打开)。

**2.Windows指挥中心**

a)获取前端android设备发过来的音视频：

启用SmartPlayer.exe 输入android端推送的rtmp url，点击“播放”。

b)远程指挥：

启用SmartPublisherDemo.exe，选取需要采集的音视频类型，音频选择“回音消除”和“噪音抑制”选项，输入指挥中心推送的rtmp url，点击“推送”即可。

**备注**：SDK接口已经足够成熟，客户可根据自己需求，将Windows推送和播放SDK集成到一起，做成同时支持多路前端设备播放，并可随时开启某一路设备对讲的完整技术方案。