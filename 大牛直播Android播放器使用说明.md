1. 安装SmartPlayer.apk；
* [大牛直播url] 进入系统后，在输入框输入需要播放的url，点击“进入播放页面”即可，停止的话，点击“返回”按钮，返回主页面，可重新选择其他url播放；
* [纯音频url] 如需播放纯音频，编译工程，SmartPlayerSetSurface第二个参数设置为null；
* [输入完整url] 如需测试自己服务器或者公网rtsp/rtmp的url，点击“输入完整url”，比如“rtmp://live.hkstv.hk.lxdns.com/live/hks”，在弹出框输入想播放的url；
* [开始播放/停止播放] 输入播放url后，可以点击开始播放，如需停止，点击停止播放按钮即可；
* [rtsp播放] rtsp模式下，支持TCP/UDP模式切换；
* [静音功能] 无论播放rtmp还是rtsp，播放过程中，可以实时静音/取消静音；
* [url快速切换] 如在工程设置多个url，可快速切换不同url；
* [软解码/硬解码]播放页面，默认会显示“当前软解码”，如需用硬解码，请点击此按钮，页面会显示“当前硬解码”，点击开始播放，会以页面当前显示的软解或硬解运行。
* [快照] **播放过程中，点击“快照”按钮，即可完成快照保存**。

更多资料，请参见 [https://github.com/daniulive/SmarterStreaming](https://github.com/daniulive/SmarterStreaming)