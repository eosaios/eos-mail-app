# EOS Mail

[English](./README.en.md) | [中文](./README.md)

本地优先的桌面邮箱客户端，基于 Tauri 2 + Rust + React。已同步的邮件可在本机阅读和搜索；收发邮件、获取未下载内容，以及可选 AI、账号和更新服务需要联网。

> **本仓库是 EOS Mail 的公开门户**，提供安装包、问题反馈和多平台构建。
> EOS Mail 是闭源商业软件，**源码不在本仓库**。
> 产品能力与下载入口以[官网详情](https://eosaios.com/zh/products/mail/)和对应版本说明为准。

## 下载与安装

[最新正式版和文件校验值](https://github.com/eosaios/eos-mail-app/releases/latest)

| 平台 | 当前正式版下载 |
|---|---|
| macOS · Apple Silicon | [官网下载](https://eosaios.com/download/eos-mail/darwin-arm64) |
| Windows · x64 | [官网下载 `.exe`](https://eosaios.com/download/eos-mail/windows-amd64) |
| Linux · x64 | [官网下载 `.deb`](https://eosaios.com/download/eos-mail/linux-amd64) |

Windows 官网安装包未签署 Authenticode，SmartScreen 可能提示未知发布者。

请核对下载来源、系统和架构，按操作系统正常安装流程操作。遇到系统安全提示时，请保留提示和版本信息并反馈，不要通过关闭安全检查或清除隔离属性来绕过。更新或卸载前，请自行备份重要邮件、附件及导出文件；卸载不等于删除所有本地副本或服务商邮箱数据。

## 邮箱与功能

- **多账户**：连接支持 IMAP / SMTP 的邮箱，使用服务商允许的认证方式及 TLS 加密连接。
- **Gmail 手动绑定**：使用 Google 应用专用密码通过 IMAP 收信、SMTP 发信。请先开启 Google 两步验证，再[生成应用专用密码](https://myaccount.google.com/apppasswords)，不要填写 Google 主密码。能否生成取决于账号资格及组织管理策略，详见 [Google 官方说明](https://support.google.com/accounts/answer/185833)。
- **离线使用**：阅读、搜索已下载的邮件；新邮件同步、发信及未下载的内容仍需联网。
- **搜索**：按关键词和附件条件搜索已同步邮件，不代表对所有附件正文建立全文索引。
- **安全渲染**：HTML 邮件消毒后在无脚本沙箱内显示；远程图片默认拦截。
- **钓鱼防护**：发件人仿冒、链接域名不一致和可疑附件提醒。
- **写作与界面**：撰写邮件、草稿和已发送管理，明暗主题及中英文界面。

## EOS 统一会员与联网

EOS 统一会员从 Plus 起包含 EOS Mail 的 AI 助手。使用受支持的自备 API Key 时由模型服务商计费；EOS 托管 AI 消耗 EOS 共享积分。当前权益与定价见 [EOS Mail 产品页](https://eosaios.com/zh/products/mail/)。

“本地优先”不代表“完全离线”或“只连接邮箱服务器”。账号登录、权益验证、更新以及启用的 AI / 语义索引等服务可能联网。AI 或语义索引可能将相关邮件内容和上下文发送至配置的服务；本地模型和云端模型的数据路径不同。请在启用前确认服务配置及[隐私政策](https://eosaios.com/zh/privacy)，不要把手动绑定 Gmail 理解为已获得所有云端 AI 处理权限。

## 隐私与凭据

- 凭据使用本地凭据存储。当前 macOS 版本采用本地加密文件后端，并非“只存系统钥匙串”；密钥与密文受操作系统用户权限保护，不能防御同一用户权限下的恶意进程。
- 凭据加密不代表整个邮件数据库已加密。本机保存已同步邮件与附件副本；连接 EOS 自营邮箱时，EOS 邮件中心作为邮箱服务商在服务器上保存邮件。
- 本机移除账号、删除服务商邮箱内容、清理附件或备份、取消订阅是不同操作，不能相互替代。
- 数据流、第三方处理与删除方式请参阅[隐私政策](https://eosaios.com/zh/privacy)。

## 反馈指南

请在 [Issues](https://github.com/eosaios/eos-mail-app/issues) 附上操作系统、EOS Mail 版本、邮箱服务商、错误提示及复现步骤。请先脱敏，**不要提交密码、应用专用密码、令牌或邮件原文**。遇到与上述隐私说明不一致的行为，也请反馈。

## 许可

© 2026 EOSAIOS. All rights reserved. 未经授权不得复制或再分发本软件。
