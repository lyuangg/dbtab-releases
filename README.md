<p align="center"><img src="./dbtab.png" width="92" height="92" alt="DBTab"></p>
<h1 align="center">DBTab</h1>
<p align="center">
  <a href="https://github.com/lyuangg/dbtab-releases/releases">
    <img src="https://img.shields.io/github/downloads/lyuangg/dbtab-releases/total?style=flat-square&amp;label=%E7%B4%AF%E8%AE%A1%E4%B8%8B%E8%BD%BD&amp;color=007ec6" alt="累计下载" title="所有发布附件的累计下载次数，包含校验文件">
  </a>
</p>
<p align="center">在一个桌面应用里写 SQL、编辑数据、制作报表。</p>
<p align="center"><a href="https://github.com/lyuangg/dbtab-releases/releases">下载版本</a> · <a href="https://github.com/lyuangg/dbtab-releases/issues">反馈问题</a> · <a href="./LICENSE">使用许可</a></p>

DBTab 支持 MySQL、MariaDB、PostgreSQL 和 SQLite，提供简体中文和英文界面。个人及企业内部均可免费使用。

![DBTab 主界面，展示连接列表、添加连接入口、快捷操作和键盘快捷键](./dbtab-screenshot.png)

## 下载安装

在 [Releases](https://github.com/lyuangg/dbtab-releases/releases) 中按系统和处理器选择应用包。系统要求、签名状态和校验方法见对应版本说明。

| 系统 | 处理器 | 下载文件名后缀 |
| --- | --- | --- |
| Windows | Intel 或 AMD 64 位 | `Windows-x64.zip` |
| Windows | ARM64（如高通骁龙） | `Windows-arm64.zip` |
| macOS | Apple 芯片（M 系列） | `macOS-arm64.zip` |
| macOS | Intel | `macOS-x64.zip` |
| Linux | Intel 或 AMD 64 位 | `Linux-x64.deb` / `Linux-x64.rpm` |
| Linux | ARM64 | `Linux-arm64.deb` / `Linux-arm64.rpm` |

- **Windows**　解压后运行 **DBTab.exe**。当前 Windows 预览版未做代码签名，尚未在 Windows 实机上测试。
- **macOS**　可在苹果菜单  →「关于本机」查看芯片型号。解压后将 **DBTab.app** 拖到「应用程序」。
- **Linux**　Ubuntu、Debian 选 DEB，Fedora 选 RPM。使用系统软件包管理器安装后，在应用菜单打开 DBTab。需要 GTK 4 和 WebKitGTK 6.0。

GitHub 自动生成的 Source code 压缩包仅含本页、图标和许可文件。要运行 DBTab，请下载版本附件中的应用包。

## 用 DBTab 做什么

- **查询数据**。在不同连接间切换，使用表名、列名补全，查看执行计划，对比多个查询结果。
- **编辑数据**。筛选结果、修改单元格，在提交前确认生成的 SQL。常用连接可设为只读。
- **查看表结构**。浏览字段、索引和外键关系，生成 ER 图。MySQL 还支持可视化改表。
- **制作报表**。把 SQL 结果做成表格或图表，添加筛选条件，保存为本地 YAML 文件。
- **按需使用 AI**。可以接入自己的模型服务，辅助解释 SQL 或生成报表。日常数据库操作无需配置 AI。

## 数据与隐私

连接信息、查询历史和工作区状态保存在本机。保存的数据库密码和模型密钥会写入本地配置数据库，未单独加密。请保护好本机账户、配置目录和备份。

使用 AI 时，问题、表结构、编辑器内容及工具返回的查询结果等可能发给你配置的服务。处理敏感数据前，请确认服务和数据范围符合你的授权。使用外部 MCP 客户端前，请检查允许其访问的数据库连接。

遇到问题时可[提交反馈](https://github.com/lyuangg/dbtab-releases/issues/new)。请附上系统版本、DBTab 版本、数据库类型和复现步骤。请先移除密码、密钥、连接地址和真实业务数据。

## 使用许可

DBTab 为闭源软件。个人和企业内部使用免费，包括企业内部的商业用途。未经事先书面许可，不得转售、捆绑或向第三方再分发。欢迎分享官方下载页链接。

[中英文许可全文](./LICENSE) · [macOS 第三方许可及源码获取方式](./THIRD_PARTY_NOTICES.txt)

Windows 版的第三方声明见 ZIP 内的 `THIRD_PARTY_NOTICES.txt`，Linux 版的声明安装在 `/usr/share/doc/dbtab/THIRD_PARTY_NOTICES.txt`。

Copyright © 2026 DBTab. All rights reserved.
