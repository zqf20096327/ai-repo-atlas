# liyaoxin0324/ai-hot-desk

⭐ 3 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/liyaoxin0324/ai-hot-desk) · 个人维护 · 中文 README

**Windows 本地桌面 AI 资讯聚合助手：采集 RSS 与公众号并生成精选日报**

面向 Windows 用户的本地桌面应用：内置 124 个 AI RSS 源，并通过微信读书接口采集微信公众号文章；调用 DeepSeek API 做相关性打分、精选与 120–180 字中文摘要，生成含 Top 10 必读的 Markdown 每日日报并定时推送（可经 Server酱/PushPlus/企业微信推到手机）。纯本地运行，数据存 SQLite，仅依赖 Python 标准库；提供免安装的单文件 exe，也可源码运行；微信公众号正文抓取部分接口依赖 Cookie 有效性，失败时仅保存标题与链接。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双通道采集：124 个内置 AI RSS 源 + 微信公众号（微信读书接口，支持扫码/粘贴链接/手动 ID 三种添加方式）
- DeepSeek API 打分、精选与中文摘要，一键生成每日日报
- 默认每天 08:00 定时采集推送，支持漏推补发与桌面通知卡片
- 纯本地运行：SQLite 存储，仅 Python 标准库，提供单文件 exe

## 适用场景

- 每天定时收到精选 AI 热点日报到电脑和手机微信
- 聚合追踪自己关注的微信公众号新文章
- 不装 Python 环境直接双击 exe 使用本地资讯工具

## 场景标签

 · 领域:信息聚合/桌面工具

## 证据(README 行号)

> L3: 一款开箱即用的 **Windows 本地桌面软件**：自动聚合 **124 个 AI 资讯 RSS 源** 和你关注的 **微信公众号**，调用 **DeepSeek API** 进行相关性打分、精选和中文摘要，并支持一键生成每日 
> L5: 纯本地运行、数据存本地 SQLite，不依赖服务器、Docker 或虚拟机；运行仅依赖 Python 标准库（tkinter 界面），不装 Python 也能直接下载 exe 使用。

## 星数曲线

```mermaid
xychart-beta
    title "liyaoxin0324/ai-hot-desk 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-25 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `8f92a754674a` · [字段定义](../../DATASET.md)*
