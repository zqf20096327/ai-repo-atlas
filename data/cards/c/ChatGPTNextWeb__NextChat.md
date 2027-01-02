# ChatGPTNextWeb/NextChat

⭐ 88,969 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/ChatGPTNextWeb/NextChat) · [官网](https://nextchat.club) · 组织维护 · 中文 README

**给个人与企业用户的多模型 AI 聊天客户端，跨平台部署**

基于 Next.js 的 AI 聊天助手应用，可一键部署到 Vercel，也提供约 5MB 的桌面客户端（Linux/Windows/macOS）与 iOS App。通过环境变量接入多家模型服务（OpenAI、Azure、Gemini、Claude、DeepSeek、百度、字节、阿里、讯飞、ChatGLM、SiliconFlow、302.AI 等），支持访问密码控制、聊天历史自动压缩、提示词模板（mask）、MCP 功能开关与自定义模型列表。数据默认存于浏览器本地，企业版另提供品牌定制、权限控制与私有部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 3.0 天,年发版 0,262 位贡献者
- 涨星:近 1 天 **-2**(自 20261016 起算)
- 下载:GitHub Release 附件 累计 698,515(77 个 release)
- 平台:WINDOWS / MACOS / LINUX / IOS / WEB · 协议:OPENAI-API / MCP

## 能力要点

- 通过环境变量接入 OpenAI/Azure/Gemini/Claude/DeepSeek/百度/字节/阿里/讯飞/ChatGLM/SiliconFlow/302.AI 等多家服务
- Vercel 一键部署与 Docker/Shell 部署方式
- 支持 MCP（需设置 ENABLE_MCP=true 并配置 CODE）
- 聊天历史自动压缩、提示词模板、自定义模型列表（CUSTOM_MODELS）

## 适用场景

- 自部署一个网页版多模型聊天助手
- 在桌面端/移动端统一使用多家模型服务
- 企业私有化部署并做权限与知识库管理

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L11: ✨ Light and Fast AI Assistant,with Claude, DeepSeek, GPT4 & Gemini Pro support.
> L69: - Fully compatible with self-deployed LLMs, recommended for use with RWKV-Runner or LocalAI
> L67: - **Deploy for free with one-click** on Vercel in under 1 minute

## 星数曲线

```mermaid
xychart-beta
    title "ChatGPTNextWeb/NextChat 星数(近 25 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 88963 --> 89002
    line [88999, 88996, 88985, 88981, 88984, 88985, 88982, 88983, 88979, 88976, 88973, 88977, 88971, 88974, 88980, 88986, 88979, 88984, 88981, 88984, 88976, 88972, 88966, 88969, 88969]
```

2026-12-03 88,999 → 2027-01-02 88,969（-30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `5d5d756feeb7` · [字段定义](../../DATASET.md)*
