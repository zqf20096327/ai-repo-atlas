# Wyh-4/secretgator

⭐ 136 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Wyh-4/secretgator) · [官网](https://github.com/Wyh-4/secretgator) · 个人维护 · 中文 README

**本地脱敏桌面工具：日志送 LLM 前先抹掉密钥与隐私**

本地优先的桌面应用（Electron + Python 后端），在文本进入云端 LLM 前于本机完成脱敏：regex 层先移除 API key、JWT、连接串、IP 等强格式机密，再用字典+线索规则处理人名/机构/地址等软隐私，替换为类型化稳定占位符并保留上下文；映射表仅存于本机内存。支持截图本地 OCR（PP-OCRv4，模型内置）、PDF/Word/Markdown 文件读取，用户自行配置 base URL/模型/API key（BYOK）后流式分析。另有 OpenAI 兼容的自托管网关模式供团队在服务器端脱敏。当前提供 Windows 安装包、Linux AppImage/deb 与 macOS Apple Silicon 包；软隐私非 NER 模型，罕见实体可能漏检。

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

- regex + 软隐私双层管线，输出类型化稳定占位符，映射仅存本机内存
- 内置 PP-OCRv4 本地 OCR（模型随安装包分发，无需联网下载），支持 PDF/Word/TXT/Markdown
- BYOK 流式分析：自配 base URL/模型/key，不经中间服务器
- 自托管 OpenAI 兼容网关：服务器端脱敏后转发，带网关 key、IP 白名单与审计日志

## 适用场景

- 粘贴报错日志到 LLM 前抹掉 API key、内网 IP、数据库密码
- 对截图日志本地 OCR 后逐项脱敏再送分析
- 小团队部署网关，让机密不出公司网络

## 场景标签

`OCR` `文档解析` · 领域:知识与检索

## 证据(README 行号)

> L18: SecretGator is a local-first desktop app for one very common, very risky moment: you want to paste an
> L134: - **Two physically separated stages.** `/api/redact` accepts raw text and never talks to the network;
> L128: paste log ──► regex layer ──► soft-privacy layer ──► placeholder map ──► safe text

## 星数曲线

```mermaid
xychart-beta
    title "Wyh-4/secretgator 星数(近 9 点)"
    x-axis ["2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2027-01-02"]
    y-axis "stars" 30 --> 145
    line [39, 67, 65, 67, 83, 111, 135, 136, 136]
```

2026-12-18 39 → 2027-01-02 136（+97）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `a1a195defd79` · [字段定义](../../DATASET.md)*
