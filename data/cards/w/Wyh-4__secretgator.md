# Wyh-4/secretgator

⭐ 111 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Wyh-4/secretgator) · [官网](https://github.com/Wyh-4/secretgator) · 个人维护 · 中文 README

**粘贴日志给 LLM 前的本地脱敏桌面工具**

本地优先的桌面应用，解决把含密钥、内网 IP、手机号等敏感信息的日志/配置粘贴到云端 LLM 的场景：在离线状态下用正则加词典规则将敏感值替换为带类型的稳定占位符（如 <API_KEY_1>），保留类型与身份供模型理解上下文；支持本地 OCR（内置 PP-OCRv4）读取截图、本地抽取 PDF/Word/TXT/Markdown 文本；分析功能 BYOK，用户自配 base URL/模型/API key 直连，无中间代理。另有面向小团队的独立网关模式（OpenAI 兼容客户端指向本地服务器，转发前脱敏）。当前仅提供 Windows 安装包与 macOS/Linux 构建（FAQ 表列出），未签名。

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

- 100% 本地脱敏：离线正则 + 软隐私词典层，稳定占位符编号
- 内置 PP-OCRv4 OCR（模型随安装包打包）与 PDF/Word/Markdown 本地文本抽取
- BYOK 直连：无中间服务器，API key 经 Windows DPAPI 加密存储
- 独立网关模式：OpenAI 兼容客户端接入，服务端转发前脱敏

## 适用场景

- 把报错日志粘贴给 ChatGPT 等模型前先抹掉 API key 与内网地址
- 对截图日志做 OCR 后人工审阅再脱敏
- 小团队在公司网络内部署网关，统一对发往模型供应商的请求脱敏

## 场景标签

`OCR` · 领域:感知与多模态

## 证据(README 行号)

> L18: SecretGator is a local-first desktop app for one very common, very risky moment: you want to paste an
> L26: - 🔌 **Offline by design** — redaction runs 100% locally; unplug the network and it still works.
> L34: - 🔑 **BYOK, no middleman** — you bring the base URL, model and key; nothing is proxied through a server.

## 星数曲线

```mermaid
xychart-beta
    title "Wyh-4/secretgator 星数(近 6 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 32 --> 118
    line [39, 67, 65, 67, 83, 111]
```

2026-12-18 39 → 2026-12-24 111（+72）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `0d6a75494086` · [字段定义](../../DATASET.md)*
