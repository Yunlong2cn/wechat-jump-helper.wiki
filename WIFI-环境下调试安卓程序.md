通常情况下，通过 usb 用 adb 调试 Android 设备，但随之的问题是你总需要一根线链接着你的手机或者他人的手机，这样的体验可能会让你很糟糕，幸好，万能的 adb 已经为我们准备好了一切，我们可以通过 wifi 来连接 Android 设备

步骤：
1、确认手机和adb(即安装有adb工具的电脑)在同一个网络环境
2、用 USB 链接设备，并确认 usb 模式下的工作状态是否正常
```
// 查看设备
adb devices
```

3、在文章[解读 adb 工具](http://blog.csdn.net/w_yunlong/article/details/79105561)中，可以看到可以通过以下命令启用指定端口的 adb-server
```
// tcpip PORT    restart adb server listening on TCP on PORT
adb tcpip 5555
```
4、查看当前设备IP
5、 adb 通过 connect 方式连接设备，命令如下：
```
adb connect ip[:port] // 端口默认 5555
// 如果授权忘记点或者点错了，导致在 adb devices 时查看设备显示未认证时，可以断开重新链接
// 断开命令如下
adb disconnect ip[:port]
```