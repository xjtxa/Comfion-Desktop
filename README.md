# Comfion Desktop

Comfion 的 Windows x64 主程序发布仓库。[下载最新版本](https://github.com/xjtxa/Comfion-Desktop/releases/latest)。
插件单独安装；QQ 和小屋均不随主程序分发。[插件仓库](https://github.com/xjtxa/Comfion-Plugins)。

## 首次启动

1. 安装 Microsoft [.NET 8 Desktop Runtime (x64)](https://dotnet.microsoft.com/download/dotnet/8.0)。
   语音输入等内嵌网页功能需要 [WebView2 Evergreen Runtime](https://developer.microsoft.com/microsoft-edge/webview2/)。
2. 将整个 ZIP 解压到自己的、可写的固定目录，例如 `D:\Comfion`。不要在压缩包里运行。
3. 双击 `Start.cmd`，在应用内配置模型服务商和密钥。首次使用本地语音识别时需要联网获取模型。

## 更新与备份

在「设置 → 软件更新」中检查新版本，再点击「更新并重启」。数据留在原安装位置；
更新不解压覆盖整个安装目录，不会重新导入角色或重装插件。更新前请完成正在运行的任务。
不要将本发行包覆盖到旧版非 DSH 程序或开发工作区。

备份时请先退出 Comfion，然后备份整个安装目录。Windows 凭据受当前账户保护；
换电脑后可能需要重新填写密钥和登录插件。这个发行版不包含跨电脑的聊天或记忆同步服务。
