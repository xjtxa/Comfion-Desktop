# Comfion Desktop

Comfion 的 Windows x64 主程序发布仓库。[下载最新版本](https://github.com/xjtxa/Comfion-Desktop/releases/latest)。
插件单独安装；QQ 和小屋均不随主程序分发。[插件仓库](https://github.com/xjtxa/Comfion-Plugins)。

## 首次启动

1. 安装 Microsoft [.NET 8 Desktop Runtime (x64)](https://dotnet.microsoft.com/download/dotnet/8.0)。
   语音输入等内嵌网页功能需要 [WebView2 Evergreen Runtime](https://developer.microsoft.com/microsoft-edge/webview2/)。
2. [下载并运行 Comfion-Setup.exe](https://github.com/xjtxa/Comfion-Desktop/releases/latest/download/Comfion-Setup.exe)，选择可写的新目录或空目录。安装器会自动下载、校验并安装，无需手动解压。离线安装时，将同一版本的 `Comfion-win-x64.zip` 放在安装器旁即可。
3. 安装后程序会自动启动，以后也可双击安装目录内的 `Start.cmd`。在应用内配置模型服务商和密钥。首次使用本地语音识别时需要联网获取模型。

## 更新与备份

在「设置 → 软件更新」中检查新版本，再点击「更新并重启」。从 0.3.2 起，只下载主程序和有变更的运行组件；不支持分段下载时退回完整 ZIP。0.3.1 升级到新版需要最后下载一次完整 ZIP。数据留在原安装位置；
更新不解压覆盖整个安装目录，不会重新导入角色或重装插件。更新前请完成正在运行的任务。
不要将本发行包覆盖到旧版非 DSH 程序或开发工作区。

备份时请先退出 Comfion，然后备份整个安装目录。Windows 凭据受当前账户保护；
换电脑后可能需要重新填写密钥和登录插件。这个发行版不包含跨电脑的聊天或记忆同步服务。
