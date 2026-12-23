# Wyh-4/secretgator

⭐ 83 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/Wyh-4/secretgator) · [官网](https://github.com/Wyh-4/secretgator) · 个人维护 · 中文 README

**本地脱敏桌面工具：日志送 LLM 前先抹掉密钥与隐私**

本地优先的桌面应用，针对把含 API key、内网 IP、手机号等敏感信息的日志/配置粘贴到云端 LLM 的场景：在离线状态下用正则层加软隐私层（词典+规则）将敏感值替换为类型化稳定占位符，映射表仅存本机内存；内置 PP-OCRv4 离线 OCR 处理截图，支持 PDF/Word/TXT/Markdown 本地抽取文本；用户配置自己的 base URL/模型/key 后方可将已脱敏文本流式发送分析。当前以 Windows 为主，另有 Linux/macOS Apple Silicon 包；软隐私非 NER 模型，精确率优先于召回。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 离线正则+软隐私两级脱敏，类型化稳定占位符保持上下文
- 内置 PP-OCRv4 离线 OCR，截图转可编辑草稿
- BYOK 流式分析，无中间服务器，/api/analyze 二次扫描拦截
- API key 经 Windows DPAPI 加密存储

## 适用场景

- 把报错日志发给 ChatGPT 等模型前抹掉密钥和客户信息
- 对终端截图或简历等文档做本地脱敏
- 团队内分享日志前快速检查敏感信息

## 场景标签

`OCR` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L22: It replaces those values with typed placeholders (`<API_KEY_1>`, `<IP_ADDRESS_1>`, …) **on your machine,
> L26: - 🔌 **Offline by design** — redaction runs 100% locally; unplug the network and it still works.
> L34: - 🔑 **BYOK, no middleman** — you bring the base URL, model and key; nothing is proxied through a server.

## 星数曲线

```mermaid
xychart-beta
    title "Wyh-4/secretgator 星数(近 5 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 35 --> 87
    line [39, 67, 65, 67, 83]
```

2026-12-18 39 → 2026-12-23 83（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `5961c6206d61` · [字段定义](../../DATASET.md)*
