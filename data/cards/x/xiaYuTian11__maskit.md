# xiaYuTian11/maskit

⭐ 369 · Python · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/xiaYuTian11/maskit) · 个人维护 · 中文 README

**给 AI 编程工具加密数据出站的本地脱敏网关**

运行在本地的 LLM 代理网关：请求外发前将密钥、数据库连接串、PII 等替换为结构化占位符，图片敏感区域做像素级涂黑，并在流式响应返回时实时还原占位符。提供 22 条内置规则与自定义词表、本地 ONNX NER 模型（中文与中英混合两个离线模型）、OpenAI/Anthropic/Gemini 等多协议接管与 SSE/WebSocket 逐帧还原。桌面端支持 Windows/macOS/Linux 安装包与 Docker 部署，声明 100% 本地运行、零遥测，许可证为 AGPL-3.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 22 条内置脱敏规则加自定义词表与 re: 正则，同值跨轮复用同一占位符
- 本地 NER 双模型（中文 ~98MB、AstrLink Guard ~36MB）经 ONNX Runtime 在 CPU 运行
- 覆盖 OpenAI/Anthropic/Gemini 等协议的 SSE 流式与 WebSocket 逐帧还原
- 五种接入路径：反向代理、显式代理、CLI 包装、浏览器扩展、文件工作台

## 适用场景

- 让 Cursor/Claude Code 等工具在保留真实凭证使用的同时不外泄密钥
- 团队通过 Docker/NAS 共享网关统一拦截敏感数据出站
- 对 Word/PPT/PDF/截图中的敏感信息做本地批量脱敏
- 合规要求下审计并记录高风险 shell 命令

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L23: **Maskit's Mission**: A zero-overhead local privacy gateway between your developer tools and external LLMs — **mask
> L109: - **Broad protocol coverage**: OpenAI Chat / Completions / Responses / Assistants, Anthropic Messages (including `
> L117: |**Multi-port reverse proxy (default)**|Any client with a configurable Base URL: Cursor, Claude Code, Codex, Pi, O

## 星数曲线

```mermaid
xychart-beta
    title "xiaYuTian11/maskit 星数(近 17 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 353 --> 370
    line [354, 355, 356, 357, 356, 357, 358, 359, 360, 361, 363, 364, 365, 367, 368, 369, 369]
```

2026-12-04 354 → 2027-01-02 369（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `91f0d8470fc2` · [字段定义](../../DATASET.md)*
