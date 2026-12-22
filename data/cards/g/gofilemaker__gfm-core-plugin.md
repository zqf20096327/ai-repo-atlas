# gofilemaker/gfm-core-plugin

⭐ 3 · C++ · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/gofilemaker/gfm-core-plugin) · [官网](https://gofilemaker.de/en/plugins/gfm-core/) · 组织维护 · 中文 README

**FileMaker 开源插件：电子发票、邮件、OCR 与本地 AI 等 243 个函数**

面向 Claris FileMaker Pro 与 FileMaker Server 的免费开源插件，以统一的 GFM("Module.Function") 调用方式提供 34 个模块共 243 个函数：ZUGFeRD/Factur-X 与 XRechnung 电子发票、PDF/A-3 转换、SMTP/IMAP/POP3 邮件、MySQL/MariaDB 直连、SEPA 支付文件、条码与二维码、系统 OCR、以及通过 Ollama 等端点调用本地 AI 模型的 AI 模块，还包括为自有 FileMaker 方案做许可证管理的 License 模块。错误以 JSON 对象返回便于脚本检查。提供 macOS（Apple silicon 与 Intel，已公证）、Windows x64 与 Linux（FileMaker Server）安装包，附电子发票与本地 AI 示例文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 34 个模块 243 个函数，统一 GFM 调用方式，0.15.1 起支持单独函数名
- AI 模块经 Ollama、Schall AI Local Connector 或 OpenAI 兼容端点提供聊天、JSON 输出、视觉、嵌入、工具调用与后台流式任务
- 电子发票覆盖 EN 16931：XRechnung、ZUGFeRD/Factur-X 的创建、校验、读取
- License 模块通过许可证服务器激活、续期、试用与订阅管理自有方案

## 适用场景

- 在 FileMaker 应用中生成与校验 ZUGFeRD/XRechnung 电子发票
- FileMaker 方案内通过本地 Ollama 模型实现聊天与语义检索
- 通过许可证服务器销售与授权自己开发的 FileMaker 解决方案
- 从 FileMaker 直连 MySQL/MariaDB 或收发邮件

## 场景标签

`OCR` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L3: **Free, open-source plug-in for Claris FileMaker Pro and FileMaker Server.** E-invoicing with ZUGFeRD/Factur-X and X
> L22: |`AI`|Local AI models via Ollama, the Schall AI Local Connector or any OpenAI-compatible endpoint: chat, JSON outpu
> L114: gFM Core was developed for the ERP software gFM-Business, to replace several commercial plug-ins with one consiste

## 星数曲线

```mermaid
xychart-beta
    title "gofilemaker/gfm-core-plugin 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-22"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-22 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `647885025605` · [字段定义](../../DATASET.md)*
