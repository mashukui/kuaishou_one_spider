<div align="center">

# 快手聚合采集软件 · kuaishou_one_spider

[![Release](https://img.shields.io/github/v/release/mashukui/kuaishou_one_spider?style=flat)](https://github.com/mashukui/kuaishou_one_spider/releases) [![最近更新](https://img.shields.io/github/release-date/mashukui/kuaishou_one_spider?style=flat)](https://github.com/mashukui/kuaishou_one_spider/releases) ![平台](https://img.shields.io/badge/%E5%B9%B3%E5%8F%B0-Windows%20%7C%20macOS-blue?style=flat)

</div>

> 快手数据采集工具 / Kuaishou crawler GUI，支持关键词作品采集、评论采集、主页作品采集、视频下载、CSV导出和链接转换。
>
> 支持 Windows/macOS，无需配置Python环境；仓库用于软件介绍、版本发布、使用说明和问题反馈，完整源码暂不公开。
>
> [下载最新版](https://github.com/mashukui/kuaishou_one_spider/releases/) | [使用演示](https://www.bilibili.com/video/BV1psRfBkEot/) | [产品主页](https://mashukui.github.io/kuaishou_one_spider/) | [开通使用](https://mgnb.pro/product/kuaishou)

<p align="center">
  <a href="README.md">简体中文</a> | <a href="README.en.md">English</a>
</p>

## 软件简介

`kuaishou_one_spider` 是一款面向快手数据采集场景的桌面GUI工具，整合了关键词作品采集、评论采集、作品详情采集、主页作品采集、链接转换等常用能力。用户无需配置 Python 环境，下载客户端后登录即可使用。

它适合以下场景：

| 场景 | 说明 |
| --- | --- |
| 获客线索 | 从行业、品牌、竞品相关作品评论区采集潜在用户线索 |
| 舆情分析 | 采集关键词相关作品与评论，用于热点事件、传播趋势和口碑分析 |
| 内容创作 | 分析热门作品的内容风格、话题标签、互动数据和爆款方向 |
| 快手运营 | 进行主页链接、快手号、uid、作品链接等格式转换和数据归档 |

## 目录

- [功能概览](#功能概览)
- [快速开始](#快速开始)
- [支持系统](#支持系统)
- [功能展示](#功能展示)
- [输出字段](#输出字段)
- [技术说明](#技术说明)
- [价格说明](#价格说明)
- [授权规则](#授权规则)
- [更新日志](#更新日志)
- [常见问题](#常见问题)
- [合规声明](#%EF%B8%8F-%E5%90%88%E8%A7%84%E5%A3%B0%E6%98%8E)
- [获取软件](#获取软件)

## 功能概览

| 功能 | 说明 | 输出 |
| --- | --- | --- |
| 关键词作品采集 | 按关键词搜索快手作品，采集作品基础数据 | CSV |
| 评论采集 | 根据关键词搜索结果或指定作品链接采集评论 | CSV |
| 作品详情采集 | 根据作品链接采集作品详情，并支持视频下载 | CSV、视频文件 |
| 主页作品采集 | 根据达人主页链接采集主页作品列表，并支持视频下载 | CSV、视频文件 |
| 链接与 uid 转换 | 支持主页链接、快手号、uid、作品链接之间的转换 | CSV |
| 自动保存 | 每采集一页立即写入 CSV，降低中断丢数风险 | CSV |
| 运行日志 | 自动记录运行过程，便于排查问题 | logs日志文件 |

## 快速开始

1. 打开 [Releases](https://github.com/mashukui/kuaishou_one_spider/releases/) 下载最新版软件。
2. 解压后运行对应系统的客户端。
3. 使用软件内置的「Cookie 小工具」完成 Cookie 配置。
4. 登录软件账号（还没账号？[日卡试用，支付秒开通](#价格说明)）。
5. 选择采集模块，填写关键词、作品链接或主页链接。
6. 点击「开始执行」，等待采集完成。
7. 在软件所在目录查看CSV、视频文件和日志文件。

## 支持系统

| 系统 | 支持情况 |
| --- | --- |
| Windows | 支持，下载Windows客户端即可运行 |
| macOS | 支持，下载macOS客户端即可运行 |

## 功能展示

### 关键词作品与评论采集

关键词作品与评论采集界面：

![运行界面-采集搜索作品及评论](docs/images/readme/ks_01.jpg)

搜索作品结果：

![结果数据-搜索作品](docs/images/readme/ks_02.png)

评论采集结果：

![结果数据-评论](docs/images/readme/ks_03.png)

### 作品详情采集

作品详情采集界面：

![运行界面-采集作品详情](docs/images/readme/ks_04.jpg)

作品详情采集结果：

![结果数据-作品详情](docs/images/readme/ks_05.png)

自动下载的视频文件：

![视频文件-作品详情](docs/images/readme/ks_06.png)

### 主页作品采集

主页作品采集界面：

![运行界面-采集主页作品](docs/images/readme/ks_07.jpg)

主页作品采集结果：

![结果数据-主页作品](docs/images/readme/ks_08.png)

自动下载的主页视频文件：

![视频文件-主页作品](docs/images/readme/ks_09.png)

### 链接与 uid 转换

主页链接转快手号：

![运行界面-主页链接转ks号](docs/images/readme/ks_10.jpg)

![结果数据-主页链接转ks号](docs/images/readme/ks_11.png)

快手号转主页链接：

![运行界面-ks号转主页链接](docs/images/readme/ks_12.jpg)

![结果数据-ks号转主页链接](docs/images/readme/ks_13.png)

App 端作品链接转 PC 端作品链接：

![运行界面-app端作品链接转pc端作品链接](docs/images/readme/ks_14.jpg)

![结果数据-app端作品链接转pc端作品链接](docs/images/readme/ks_15.png)

## 输出字段

软件会根据不同采集模块生成对应的 CSV 文件。字段较多，下面先按数据类型展示主要字段范围；需要完整字段时，可展开查看。

### 搜索作品数据

- 采集信息：关键词、页码
- 作品信息：视频标题、话题标签、视频链接、视频时长、发布时间
- 作者信息：作者昵称、作者 uid、作者主页链接
- 互动数据：点赞数、观看数

<details>
<summary>查看搜索作品完整字段</summary>

关键词、页码、视频标题、话题标签、视频链接、点赞数、观看数、视频时长_秒、发布时间、作者昵称、作者 uid、作者主页链接

</details>

### 评论数据

- 采集信息：作品 id、作品链接、页码
- 评论者信息：用户昵称、用户 id、用户主页
- 评论信息：评论时间、评论点赞数、评论级别、评论内容

<details>
<summary>查看评论完整字段</summary>

作品 id、作品链接、页码、用户昵称、用户 id、用户主页、评论时间、评论点赞数、评论级别、评论内容

</details>

### 作品详情数据

- 采集信息：关键词、作品 id、作品链接
- 作品信息：视频标题、话题标签、发布时间、视频时长、IP 属地、封面链接、视频直链
- 作者信息：作者昵称、作者 uid、作者主页链接
- 互动数据：点赞数、观看数、评论数、收藏数、转发数

<details>
<summary>查看作品详情完整字段</summary>

关键词、作品 id、作品链接、视频标题、话题标签、作者昵称、作者 uid、作者主页链接、发布时间、视频时长_秒、点赞数、观看数、评论数、收藏数、转发数、IP 属地、封面链接、视频直链

</details>

### 主页作品数据

- 采集信息：页码
- 作者信息：作者昵称、uid、作者主页链接
- 作品信息：视频标题、视频标签、视频链接、发布时间、视频时长
- 互动数据：点赞数、收藏数、观看数

<details>
<summary>查看主页作品完整字段</summary>

页码、作者昵称、uid、作者链接、视频标题、视频标签、视频链接、发布时间、视频时长、点赞数、收藏数、观看数

</details>

## 技术说明

软件采用 Python 开发，核心模块包括：

| 模块 | 用途 |
| --- | --- |
| tkinter | GUI 软件界面 |
| playwright | 浏览器自动化采集（真实浏览器环境） |
| json | 响应数据解析 |
| pandas | CSV 数据保存 |
| logging | 运行日志记录 |

软件基于 Playwright 驱动真实浏览器环境采集数据。采集过程中默认按页保存结果，每页间隔约 1-2 秒，便于控制采集节奏并降低异常中断造成的数据损失。

## 价格说明

| 类型 | 使用期限 | 价格 | 适用场景 |
| --- | --- | --- | --- |
| 日卡 | 1 天 | 29 元 | 临时试用、小批量任务 |
| 月卡 | 1 个月 | 149 元 | 短期采集需求 |
| 季卡 | 3 个月 | 349 元 | 中期采集需求 |
| 年卡 | 1 年 | 799 元 | 长期稳定使用 |

开通入口：[https://mgnb.pro/product/kuaishou](https://mgnb.pro/product/kuaishou)

## 授权规则

- 软件采用账号密码登录（购买后获得手机号和密码），一机一码，一个账号仅支持一台电脑使用。
- 一台电脑仅允许运行一个软件实例，不支持多开。
- 软件由作者长期维护，后续版本通过 GitHub Releases 发布。

## 更新日志

| 版本 | 发布日期 | 更新内容 |
|---|---|---|
| v2.3 | 2026-11-07 | 修复二级评论循环采集问题；修正视频时长单位；新增搜索重试机制，提升采集稳定性 |
| v2a2（v2 系列正式版） | 2026-08-24 | 采集方案升级为 Playwright 技术；修复若干问题，提升采集稳定性 |
| v1.1 | 2026-05-11 | 修复 ConnectionResetError 报错（v1.0 为初始版本） |

> 完整更新历史见 [Releases](https://github.com/mashukui/kuaishou_one_spider/releases)

## 常见问题

<details>
<summary>换电脑或重装系统后还能用吗？</summary>

可以。授权采用一机一码，一个账号绑定一台电脑；如需更换设备，请联系[公众号「老男孩的平凡之路」](https://github.com/mashukui/mashukui/blob/main/wechat2.png)后台申请解绑，处理后即可在新电脑登录使用。

</details>

<details>
<summary>软件更新需要重新购买吗？</summary>

不需要。授权有效期内，后续版本均通过 [GitHub Releases](https://github.com/mashukui/kuaishou_one_spider/releases) 免费更新，下载最新版覆盖安装即可。

</details>

<details>
<summary>是否需要安装 Python？</summary>

不需要。软件已打包为桌面客户端，下载对应系统版本后即可运行。

</details>

<details>
<summary>cookie 是做什么用的？</summary>

cookie 用于让软件以当前账号状态访问平台数据。请使用自己的账号 cookie，并妥善保管相关文件。

</details>

<details>
<summary>采集中断后数据会丢失吗？</summary>

软件按页保存 CSV，不是等全部采集结束后才保存。即使中途中断，已完成页的数据通常仍会保留在结果文件中。

</details>

<details>
<summary>结果文件保存在哪里？</summary>

默认保存在软件所在文件夹。CSV、视频文件和日志文件会根据功能模块分别生成。

</details>

<details>
<summary>支持采集多少数据？</summary>

实际可采集数量会受到关键词、账号状态、平台接口返回、网络环境和采集频率等因素影响。建议合理设置采集范围和请求间隔。

</details>

<details>
<summary>软件报错怎么办？</summary>

请优先查看 `logs` 目录下的日志文件，并在反馈时提供以下信息：

- 软件版本
- 操作系统
- 使用的功能模块
- 输入的关键词、主页链接或作品链接
- 报错截图
- 对应时间段的日志内容

</details>

## ⚠️ 合规声明

本软件仅供合法合规的数据分析、学习研究和自有业务场景使用。使用者应自行遵守目标平台服务协议、隐私政策以及所在地法律法规。

请勿将本软件用于以下用途：

- 高频、恶意或破坏性请求
- 未经授权采集、传播或售卖个人敏感信息
- 侵犯平台、作者或用户合法权益的行为
- 违反法律法规或平台规则的其他行为

因使用者不当使用造成的风险和责任，由使用者自行承担。

## 获取软件

- GitHub Releases：[https://github.com/mashukui/kuaishou_one_spider/releases/](https://github.com/mashukui/kuaishou_one_spider/releases/)
- 公众号 `老男孩的平凡之路` 后台回复：`快手`

<img width="573" height="196" alt="二维码-公众号放底部v4" src="https://github.com/user-attachments/assets/7508c875-4df8-4442-a532-a2a9d10b1833" />

---
更多采集工具（抖音 / 小红书 / 微博 / 快手 / 油管）：<a href="https://mgnb.pro">马哥数据采集工坊</a>
