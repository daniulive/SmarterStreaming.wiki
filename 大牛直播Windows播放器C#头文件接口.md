`/*
` * smart_player_sdk.cs
` * smart_player_sdk
` * 
` * Github: https://github.com/daniulive/SmarterStreaming
` * 
` * Created by DaniuLive on 2017/04/19.
` * Copyright © 2014~2017 DaniuLive. All rights reserved.
` */
`
`using System;
`using System.Runtime.InteropServices;
`
`namespace NT
`{
`    public class NTSmartPlayerSDK
`    {
`		/* 
`         * Init
`         * 
`         * flag目前传0，后面扩展用
`         * pReserve传NULL,扩展用
`         * 
`         * 成功返回 NT_ERC_OK
`		 */
`        [DllImport(@"SmartPlayerSDK.dll")]
`        public static extern UInt32 NT_SP_Init(UInt32 flag, IntPtr pReserve);
		
		/*
         * Uninit
         * 
         * 这个是最后一个调用的接口
         * 
         * 成功返回 NT_ERC_OK
		 */  
        [DllImport(@"SmartPlayerSDK.dll")]
        public static extern UInt32 NT_SP_UnInit();

        /*
         * Open
         * 
         * flag目前传0，后面扩展用
         * pReserve传NULL,扩展用
         * hwnd 绘制画面用的窗口
         * 
         * 获取Handle
         * 
         * 成功返回 NT_ERC_OK
         */
        [DllImport(@"SmartPlayerSDK.dll")]
        public static extern UInt32 NT_SP_Open(out IntPtr pHandle, IntPtr hwnd, UInt32 flag, IntPtr pReserve);
		
		/*
         * Close
         * 
         * 调用这个接口之后handle失效
         * 
         * 成功返回 NT_ERC_OK
		 */
		[DllImport(@"SmartPlayerSDK.dll")]
        public static extern UInt32 NT_SP_Close(IntPtr handle);
		
		/*
         * 设置视频大小回调接口
		 */
		[DllImport(@"SmartPlayerSDK.dll")]
        public static extern UInt32 NT_SP_SetVideoSizeCallBack(IntPtr handle, IntPtr callbackdata, SP_SDKVideoSizeCallBack call_back);
		
		/*
         * 开始播放,传URL进去
		 */
		[DllImport(@"SmartPlayerSDK.dll")]
        public static extern UInt32 NT_SP_Start(IntPtr handle, [MarshalAs(UnmanagedType.LPStr)]String url,
            IntPtr callbackdata, SP_SDKStartPlayCallBack call_back);
		
		/*
         * 停止播放
		 */
		[DllImport(@"SmartPlayerSDK.dll")]
        public static extern UInt32 NT_SP_Stop(IntPtr handle);
		
		/*
         * 绘制窗口大小改变时，必须调用
		 */
		[DllImport(@"SmartPlayerSDK.dll")]
        public static extern UInt32 NT_SP_OnWindowSize(IntPtr handle, Int32 cx, Int32 cy);
		
		/*
         * 万能接口, 设置参数， 大多数问题， 这些接口都能解决
		 */
		[DllImport(@"SmartPlayerSDK.dll")]
        public static extern UInt32 NT_SP_SetParam(IntPtr handle, UInt32 id, IntPtr pData);
		
		/*
         * 万能接口, 得到参数， 大多数问题，这些接口都能解决
		 */
		[DllImport(@"SmartPlayerSDK.dll")]
        public static extern UInt32 NT_SP_GetParam(IntPtr handle, UInt32 id, IntPtr pData);	

		/*
         * 设置buffer,最小0ms
		 */
		[DllImport(@"SmartPlayerSDK.dll")]
        public static extern UInt32 NT_SP_SetBuffer(IntPtr handle, Int32 buffer);	
		
		/*
         * 静音接口，1为静音，0为不静音
		 */
		[DllImport(@"SmartPlayerSDK.dll")]
        public static extern UInt32 NT_SP_SetMute(IntPtr handle, Int32 is_mute);

		/*
         * 设置RTSP TCP 模式, 1为TCP, 0为UDP, 仅RTSP有效
		 */
		[DllImport(@"SmartPlayerSDK.dll")]
        public static extern UInt32 NT_SP_SetRTSPTcpMode(IntPtr handle, Int32 isUsingTCP);

		/*
         * 设置秒开, 1为秒开, 0为不秒开
		 */
		[DllImport(@"SmartPlayerSDK.dll")]
        public static extern UInt32 NT_SP_SetFastStartup(IntPtr handle, Int32 isFastStartup);
	}
}`