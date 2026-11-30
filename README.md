<p align="center">
  <img src="resources/app.png" alt="Sticky Todo" width="96" height="96" />
</p>

# Sticky Todo

轻量、纯本地、离线的桌面便签待办。没有账号、没有云同步、没有联网请求，像一张淡黄色便利贴一样贴在桌面上。

当前 **正式版是 v0.1.5**，同时提供 **v1.0.0-rc.1 预发布**（功能更多，但仍在候选期）。可在本仓库 [Releases](https://github.com/Rookie-M-Xr/sticky-todo/releases) 或站点 [silasmeng.club/software](https://silasmeng.club/downloads/sticky-todo) 下载。

## 下载

| 系统 | 正式版 v0.1.5 | 预发布 v1.0.0-rc.1 |
| --- | --- | --- |
| Windows 10/11 64 位 | [zip](https://github.com/Rookie-M-Xr/sticky-todo/releases/download/v0.1.5/StickyTodo-Windows-x86_64-v0.1.5.zip) | [zip](https://github.com/Rookie-M-Xr/sticky-todo/releases/download/v1.0.0-rc.1/StickyTodo-Windows-x86_64-v1.0.0-rc.1.zip) |
| Linux x86_64 | [tar.gz](https://github.com/Rookie-M-Xr/sticky-todo/releases/download/v0.1.5/StickyTodo-linux-x86_64-v0.1.5.tar.gz) | [tar.gz](https://github.com/Rookie-M-Xr/sticky-todo/releases/download/v1.0.0-rc.1/StickyTodo-linux-x86_64-v1.0.0-rc.1.tar.gz) |

日常使用建议选正式版。想提前体验托盘快速添加、完成撤销、数据损坏恢复等能力，再选预发布。

## 开始使用（Windows）

绿色包，**不用安装、不用管理员**。

1. 解压到有写权限的目录（不要放进 `Program Files`）。
2. **双击 `Start StickyTodo.cmd` 启动**。不要把直接双击 `StickyTodo.exe` 当作推荐方式，否则可能没有托盘图标。
3. 首次运行若出现「Windows 已保护你的电脑」：点 **更多信息** → **仍要运行**。这是未签名绿色包的常见提示，不是病毒。

Linux 解压后阅读包内 `README.md`，用 `./run.sh` 启动。

## 能做什么

- 桌面便签式待办：新增、完成、编辑、搜索、按日期分组
- 贴边收起：拖到屏幕左右边缘，收成一条窄标签
- 系统托盘：隐藏到托盘、开机自启、全局快捷键唤出
- 日报 / 周报 / 月报：今日完成快照，可编辑后一键复制
- 定时提醒与番茄钟（软件开着才会响）
- 数据全部存在本机，损坏时可从备份恢复

## 日常操作

| 操作 | 方式 |
| --- | --- |
| 新增待办 | 底部输入框输入后按 `Enter` |
| 完成 / 恢复 | 点左侧复选框 |
| 编辑 | 双击文字，或选中后按 `F2` / `Enter` |
| 改日期 | 点右侧日期胶囊 |
| 删除 | 鼠标移到行上，点删除；短时间内可撤销 |
| 搜索 | 顶部搜索框，`Esc` 清空 |
| 贴边 | 把窗口拖到屏幕左/右边缘 |

`Ctrl+N` 聚焦新增，`Ctrl+F` 聚焦搜索。有托盘时点标题栏 `×` / `—` 会藏进托盘；退出请用托盘菜单「退出 Sticky Todo」。

## 数据与隐私

- 默认写在程序同级的 `config` 目录；目录不可写时会回退到 `%LOCALAPPDATA%\StickyTodo\data`
- 不包含网络模块、遥测、广告或账号
- 卸载：运行包内 `uninstall.cmd`，再删除整个文件夹。连数据一起删可加 `-RemoveData`

## 开发者

构建环境、目录结构、提交约定与发版流程见 [docs/DEVELOPMENT.md](docs/DEVELOPMENT.md)。绿色包内的详细运行说明仍以 [dist/README.md](dist/README.md) 为准。
