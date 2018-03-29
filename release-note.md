**视沃科技(大牛直播SDK)2018-03-29 release note**

1.IOS播放SDK增加录像接口；

2.IOS播放SDK增加吐H264/AAC/PCMU/PCMA/SPEEX接口；

3.IOS推送SDK增强推送H264接口；

4.IOS推送SDK增加推送AAC/PCMU/PCMA/SPEEX接口；

5.IOS推送SDK支持推屏；

6.IOS增加播放-转发-录像三合一Demo；

7.IOS增加基于ReplayKit录屏推送demo；

8.IOS推送和播放SDK增加V2接口。


**视沃科技(大牛直播SDK)2018-03-05 release note**

1.[windows播放端]支持播放过程中，rtsp/rtmp或本地flv文件实时切换；

2.[windows转发端]支持转发过程中，拉取的rtsp/rtmp或本地flv文件实时内容切换；

3.[Android推送|播放端]Android全面升级V2接口(Android studio工程)，并优化后台推屏幕/摄像头Demo。

**视沃科技(大牛直播SDK)2018-02-28 release note**

1.[windows播放端]支持本地flv点播：

* 支持获取flv文件的duration(时长)；
* 支持显示当前播放位置；
* 支持开始播放或播放过程中seek(跳转播放位置)，也许是行业内seek最快的flv点播播放器。

2. [windows转发端]支持本地flv文件转发，亦可支持指定位置转发。


**视沃科技(大牛直播SDK)2018-02-01新功能抢先体验版：**

1.[android]提供V2接口，支持播放端录像。

2.[iOS]支持播放端录像；

3.[iOS]支持iOS端转发功能(拉取rtsp/rtmp流，转发到设定rtmp url)；

**比“最好”还好：**
1. 大牛直播SDK录像

a) 支持switchUrl接口；

b) 同等参数配置的两个url，可以录制到同一个mp4文件(彻底解决了娃娃机抓取等场景，因为频繁切换url，想申诉时，用户只能录屏，用新的SDK接口，同等摄像头参数配置，无论怎么切换url，自动录制到一个mp4文件)

c) 不同参数配置的两个url，自动识别，自动录制到不同mp4文件。

2. iOS转发：

a) 大牛直播SDK转发功能，同样支持switchUrl接口，切换不同分辨率的url，一样正常转发；

b) 配合大牛直播播放SDK，转发数据切换，自动适配。
 
3. 大牛直播SDK的播放、录像、转发功能完全分离：

a) 可以只播放，随时录像，随时转发；

b) 可以只录像，随时播放，随时转发；

c) 可以只转发，随时播放，随时录像。

**视沃科技(大牛直播SDK)2017-12-22 release note**

1.iOS播放SDK增加旋转接口.

> /**
>  * 设置顺时针旋转, 注意除了0度之外， 其他角度都会额外消耗性能
> *
> * @param degress： 当前支持 0度，90度, 180度, 270度 旋转
> *
> * @return {0} if successful
> */
> - (NSInteger)SmartPlayerSetRotation:(NSInteger)degress;

2.iOS播放推送SDK整体优化，[点击本地下载](http://218.25.89.108:8080/files/daniulive/Daniulive-iOS-SDK-2017-12-22.zip)

**2017-11-20 release note**

1. 更新android studio demo工程，[点击本地下载](http://218.25.89.108:8080/files/daniulive/Daniulive-AndroidStudio-SDK-2017-11-20.zip)

**视沃科技(大牛直播SDK)2017-11-16 release note**

1. [windows平台] 发布Windows C#多路流媒体转发模块SDK Demo，[点击本地下载](http://218.25.89.108:8080/files/daniulive/windows/WIN-%E8%BD%AC%E5%8F%91SDK-C%23-demo-2017-11-16.zip)

2. android Player增加buffer状态显示和实时带宽占用接口.

3. iOS推送和播放端整体优化.

**2017-11-10 release note:**

1. windows/android/iOS Player SDK增加"超低延迟"模式，适用于类似直播娃娃机等相关场景.

2. iOS Player增加buffer状态显示和实时带宽占用接口.

3. iOS Player增加回调YUV数据接口.

4. android/iOS推送和播放器整体优化.

**视沃科技(大牛直播SDK)2017-10-25 release note:**

1.[Windows播放端]SDK增加下载速度上报接口.

2.[Windows播放端]SDK增加获取下载速度接口.

3.[Windows播放端]SDK增加buffer开始，停止，进度通知.

4.[Windows播放端]SDK增加吐PCM数据接口.

5.[Windows播放端]SDK增加和服务器链接状态上报接口.

6.[Windows播放端]SDK支持64位.

7.[Windows推送端]SDK支持64位.

8.[文档]更新ppt产品介绍.

**视沃科技(大牛直播SDK)2017-09-25 release note:**

1.[Windows播放端] sdk增加吐编码过的音视频数据接口.

2.[Windows推送端] sdk增加推送H264数据接口.

3.[Windows推送端] sdk增加推送AAC, Speex WB, PCMA, PCMU数据接口.

4.[Windows转发] 新增多路拉流转发demo(对应"windows-推送-播放版-2017-09-25"-->SmartStreamRelayDemo.exe)