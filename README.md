# Clasp 拾贴

**v1.0.0 · 首个正式版**　[官网](https://clasp.mantou.store/) · [发行说明与 SHA-256 校验](https://github.com/j1903059993/Clasp-Releases/releases/tag/v1.0.0)

拾贴是一款 Windows 本地剪贴板管理器。按 **Alt + V** 打开历史，找到文字、链接、图片或文件，单击即可粘贴回原来的应用。

**[下载便携版](https://github.com/j1903059993/Clasp-Releases/releases/download/v1.0.0/Clasp-v1.0.0-windows-x64.zip)** · **[下载安装版](https://github.com/j1903059993/Clasp-Releases/releases/download/v1.0.0/Clasp-Setup-v1.0.0-windows-x64.exe)** · **[使用说明](docs/USAGE.md)** · **[反馈问题](https://github.com/j1903059993/Clasp-Releases/issues)**

![拾贴面板演示](docs/images/preview.png)

## 下载与运行

日常使用推荐安装版。希望解压后直接运行，可选择便携版。

- **便携版**：下载 ZIP，解压到可写入的文件夹，双击 `Clasp.exe`。
- **安装版**：运行 Setup，按向导选择安装目录和快捷方式，完成后启动。

支持 **Windows 10/11 x64**，需要 **.NET Framework 4.8**。程序暂未进行代码签名。请下载上方的安装包或便携包，GitHub 自动生成的 `Source code` 压缩包仅含公开仓库的文档与配图。

面板透明度和模糊程度均可在 0%–100% 之间调节，默认值分别为 20% 和 55%。动画默认关闭，可在设置中选择底部滑入或轻盈缩放。[查看更新日志](CHANGELOG.md)。

## 可以做什么

- 记录文字、网页链接、图片和文件，按内容、来源或文件名搜索。
- 鼠标移入搜索框即可展开，移开时保留已输入的搜索词。按 **Ctrl + F** 可直接开始搜索。
- 固定常用内容，使用快捷键快速粘贴。
- 预览图片，支持缩放、拖动和最大化。
- 保存文件副本，原文件移动后仍可使用已备份的内容。
- 自定义唤醒快捷键、面板透明度、模糊程度、数据目录、动画和开机自启。

默认按 **Alt + V** 打开面板，单击卡片或按 **Enter** 粘贴，按 **Esc** 收起。快捷键冲突时可在设置中修改。

## 数据与升级

无需账号，剪贴板记录保存在本机，无上传、无遥测。数据目前未加密，处理敏感内容时可暂停记录。

默认数据位于程序旁的 `Data` 文件夹，也可在设置中迁移。从预览版迁移时，请先从托盘退出拾贴，备份并保留 `Data`、`settings.json` 和自定义数据目录，再覆盖安装或解压。详细操作见[使用说明](docs/USAGE.md)。

## 反馈

遇到问题请在 [Issues](https://github.com/j1903059993/Clasp-Releases/issues) 提供应用版本、Windows 版本和复现步骤。

本仓库仅提供官方应用下载与使用说明，不包含应用源码。

## 许可证

本项目不开源。允许下载官方发布的应用用于非商业用途，不允许修改或商用。详见[应用使用许可](LICENSE.txt)。
