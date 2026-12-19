# SerialToIoCHub：把 Windows 串口接到 IoCHub 对端

在 Windows 上将本地 COM 口数据转发给 IoCHub 对端，适合远端采集串口日志或传感器数据。仓库以 CH9114 为例；先在你控制的测试网络里确认双向传输。

## 第一次连接

1. Windows 上先确认 USB 转串口已枚举，在终端列出 COM 口：

   ```powershell
   .\SerialToIoCHub.exe -l
   ```

2. 确认对端 IoCHub 已准备好，记下对端 ID。下面的占位符只用于示例；按设备实际串口参数替换：

   ```powershell
   .\SerialToIoCHub.exe -c COM4 -b 115200 -i YOUR_PEER_ID
   ```

3. 两端各发一段已知文本并确认接收。连不上时，先核对 COM 号、对端 ID、网络可达性与防火墙，再检查串口波特率、校验位和流控。

## 参考与使用边界

- [WCH IoCHub 库](https://www.wch.cn/downloads/WCHIoCHubLib_MultiOS_ZIP.html)与[对端调试工具 TcpIpDebug](https://www.wch.cn/downloads/TcpIpDebug_exe.html)。
- 用 `SerialToIoCHub.exe -h` 查网卡、对端密码和串口格式选项。不要把真实密码写在文档或共享命令中。
- 跨网段能否互通取决于两侧网络环境。不要把可连通当成已经验证传输加密、身份认证或网络隔离。
- CH9114 的最高串口波特率不等于跨网络端到端吞吐率。见 [CH9114 产品资料](https://www.wch.cn/products/CH9114.html) 和[原实测文章](https://blog.csdn.net/qq_43010294/article/details/142853833)。

![串口与 IoCHub 对端的连接示意](README.assets/2006aaf7b6f04dde9e93ae690dd1b151.png)


[更多 OpenChipLab 工具](https://github.com/OpenChipLab)
