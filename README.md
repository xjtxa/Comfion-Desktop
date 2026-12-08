# Comfion Desktop

Comfion 的 Windows x64 主程序发布仓库。[下载最新版本](https://github.com/xjtxa/Comfion-Desktop/releases/latest)。
插件单独安装；QQ 和小屋均不随主程序分发。[插件仓库](https://github.com/xjtxa/Comfion-Plugins)。

## 首次启动

1. [下载并运行完整安装包 Comfion-Setup.exe](https://github.com/xjtxa/Comfion-Desktop/releases/latest/download/Comfion-Setup.exe)。0.3.3 起只需这一个文件，包含程序和 .NET 桌面运行库，可以离线安装。
2. 首次安装选空目录。已有 Comfion 发布版可从托盘退出后选择原安装目录升级，不改变个人数据位置。语音输入等内嵌网页功能另需 [WebView2 Evergreen Runtime](https://developer.microsoft.com/microsoft-edge/webview2/)。
3. 0.3.5 起，安装后程序会自动启动，以后在 Windows 开始菜单搜索 **Comfion** 即可。也可双击安装目录内的 `Start.cmd`。首次使用本地语音识别时需要联网获取模型。

## 更新与备份

在「设置 → 软件更新」中检查新版本，再点击「更新并重启」。从 0.3.2 起，只下载主程序和有变更的运行组件；不支持分段下载时退回完整 ZIP。0.3.1 升级到新版需要最后下载一次完整 ZIP。数据留在原安装位置；
更新不解压覆盖整个安装目录，不会重新导入角色或重装插件。更新前请完成正在运行的任务。
不要将本发行包覆盖到旧版非 DSH 程序或开发工作区。

旧版自动更新若在 `dsh-experimental-inspector` 等深层目录提示找不到文件，请从托盘退出，使用 0.3.4 或更新的完整安装包选择原目录。不需要开启 Windows 长路径策略。

备份时请先退出 Comfion，然后备份整个安装目录。Windows 凭据受当前账户保护；
换电脑后可能需要重新填写密钥和登录插件。这个发行版不包含跨电脑的聊天或记忆同步服务。

## 卸载或重装

在 Windows「设置 → 应用 → 已安装的应用」找到 **Comfion**，点「卸载」。默认只卸载程序，并移除快捷方式和应用登记；以后运行完整安装包会优先使用保留数据的原目录。若需同时清除角色、聊天、记忆、模型和工作区，勾选删除数据并再次确认。不会卸载系统 WebView2、其他程序使用的共享组件，或删除安装目录顶层的无关文件。

从 0.3.4 或更早版本通过应用内更新、或手动解压 ZIP 的用户：在「设置 → 软件更新」点一次「添加到开始菜单和已安装的应用」即可，无需重装。安装包尚未代码签名，请从上述官方 GitHub 发布页下载，不要关闭 Windows 安全功能。
