# Wyh-4/secretgator

⭐ 136 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Wyh-4/secretgator) · [官网](https://github.com/Wyh-4/secretgator) · 个人维护 · 中文 README

**本地脱敏工具：日志发送给 LLM 前先替换密钥与隐私**

本地优先的桌面应用，解决用户把错误日志粘贴进云端 LLM 前含 API key、内网 IP、密码、手机号等敏感信息的问题。核心机制：本地正则 + 软隐私词典两层流水线，将敏感值替换为带类型和稳定编号的占位符（如 <API_KEY_1>），保持上下文可读；脱敏 100% 离线运行，仅在用户显式点击分析时以 BYOK 方式将脱敏后文本发送到自配的 OpenAI 兼容端点。支持粘贴截图（内置 PP-OCRv4 本地 OCR）与 PDF/Word/TXT/Markdown 文档。另提供 Docker 部署的自托管网关中间件。限制：软隐私为词典+规则而非 NER 模型，发布版仅支持 Windows/Linux，构建未签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地正则+软隐私两层脱敏，占位符保持类型与稳定编号
- 内置 PP-OCRv4 本地 OCR，模型随安装包附带无需联网下载
- BYOK 直连用户自配的 OpenAI 兼容端点，不经中间服务器
- 自托管网关模式：OpenAI 兼容客户端指向网关，请求先脱敏再转发

## 适用场景

- 把报错日志粘贴给 ChatGPT 等模型前先抹掉 API key 和密码
- 脱敏包含客户姓名、手机号的截图或简历文档
- 小团队在服务器侧统一拦截发往模型提供商的请求中的敏感信息

## 场景标签

`OCR` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L22: It replaces those values with typed placeholders (`<API_KEY_1>`, `<IP_ADDRESS_1>`, …) **on your machine,
> L26: - 🔌 **Offline by design** — redaction runs 100% locally; unplug the network and it still works.
> L61: - Any OpenAI-compatible client points `base_url` at `http://<your-server>:8766/v1`.

## 星数曲线

```mermaid
xychart-beta
    title "Wyh-4/secretgator 星数(近 9 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 30 --> 145
    line [39, 67, 65, 67, 83, 111, 135, 136, 136]
```

2026-12-18 39 → 2026-12-27 136（+97）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `9ff82a079852` · [字段定义](../../DATASET.md)*
