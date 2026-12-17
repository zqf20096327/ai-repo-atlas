# Wyh-4/secretgator

⭐ 39 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Wyh-4/secretgator) · [官网](https://github.com/Wyh-4/secretgator) · 个人维护 · 中文 README

**给把日志/配置粘贴给 LLM 的人本地脱敏的桌面应用**

面向想把错误日志粘贴给云端 LLM 的开发者与普通用户：在本地用正则+软隐私规则将 API key、IP、手机号、证件号等替换为类型化占位符，支持粘贴截图走本地 OCR（PP-OCRv4 模型内置）、上传 PDF/Word/TXT/Markdown 抽取文本。占位符编号稳定，映射表仅存内存。仅当用户显式点击 analyze 时，才把已脱敏文本用自带 API key 发送到用户配置的模型。提供 Windows 安装包，源码需 Node+Python 构建。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地正则+软隐私两层脱敏，占位符类型化且编号稳定
- 内置 PP-OCRv4 模型的本地 OCR，截图转可编辑草稿
- 两阶段门禁：/api/analyze 服务端复检拒绝含强格式密钥的文本
- BYOK 自带 base URL/model/key，无中间代理服务器

## 适用场景

- 粘贴报错日志给 LLM 前先抹掉密钥和客户信息
- 对终端截图做 OCR 后审查并脱敏
- 处理包含个人信息的简历/文档再交模型分析

## 场景标签

`OCR` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L18: SecretGator is a local-first desktop app for one very common, very risky moment: you want to paste an
> L34: - 🔑 **BYOK, no middleman** — you bring the base URL, model and key; nothing is proxied through a server.
> L115: |Core|Python 3.13 + FastAPI/uvicorn, PyInstaller single-file|regex + soft-privacy pipeline, config/DPAPI, BYOK str


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `008335ae1985` · [字段定义](../../DATASET.md)*
