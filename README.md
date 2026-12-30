# joeyli08.github.io

开发者的[个人主页站点](https://joeyli08.github.io)，用来发布自己做的项目和产品。目前已上线 **GetDone** 和 **GetLog**，以后还会陆续加入新的项目。

## 已有项目

### GetDone

以完成为目标的待办事项记录应用：数据保存方式由你做主。

- 官网与介绍：<https://joeyli08.github.io/GetDone/>
- 使用教程（中文）：<https://joeyli08.github.io/GetDone/guide/>
- 使用教程（English）：<https://joeyli08.github.io/GetDone/en/guide/>
- 在线体验：<https://joeyli08.github.io/GetDone/app/>
- 源码与下载：<https://github.com/Joeyli08/GetDone>

### GetLog

用 Rust 编写的串口调试与日志记录工具：单文件免安装，操作习惯参考 SSCOM，支持 Windows、macOS 与 Linux。

- 官网与介绍：<https://joeyli08.github.io/GetLog/>
- 源码与下载：<https://github.com/Joeyli08/GetLog>
- 最新版本：<https://github.com/Joeyli08/GetLog/releases/latest>

## 目录

| 路径 | 说明 |
| --- | --- |
| `index.html` | 个人主页，介绍自己并列出发布的项目（GetDone、GetLog） |
| `GetDone/` | GetDone 的官网、教程与在线体验页（构建产物，随 GetDone 仓库发布） |
| `GetLog/` | GetLog 的官网（源在 GetDone 仓库的 `deploy/getlog`，随官网发布） |

## 发布方式

站点内容由 [GetDone](https://github.com/Joeyli08/GetDone) 仓库的 `deploy/site.sh` 构建并推送：个人主页源在 `deploy/pages-index.html`，GetLog 官网源在 `deploy/getlog`。新的项目上线后会按项目路径放在本仓库下。
