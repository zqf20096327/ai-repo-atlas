# Chevey339/kelivo

⭐ 4,910 · Dart · AGPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/Chevey339/kelivo) · [官网](https://kelivo.psycheas.top) · 个人维护 · 中文 README

**跨平台移动与桌面 LLM 聊天客户端，接入多模型与 Agent 工作区**

基于 Flutter 构建的开源 LLM 客户端，覆盖 Android、iOS、macOS、Windows、Linux，并提供 HarmonyOS 版本仓库。用户填入自有 API key 或账号登录即可切换 OpenAI、Gemini、Claude、DeepSeek、OpenRouter 及任意 OpenAI 兼容端点。除聊天外，支持绑定工作区让模型读写文件与执行命令（移动端经 PRoot Linux 沙箱、桌面端经系统 shell）、MCP 服务器接入、技能导入、长期记忆、24 种网页搜索服务与语音识别/合成。会话与设置本地存储，支持 WebDAV/S3 备份。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持原生 OpenAI/Claude/Gemini 协议及任意 OpenAI 兼容端点与自托管模型
- 工作区绑定后模型获得 shell、文件读写等 8 个工具，移动端在 PRoot Linux 沙箱内执行
- 接入 MCP 服务器（Streamable HTTP/SSE/STDIO）并支持 SKILL.md 技能导入
- 多 API key 负载均衡、按提供商代理设置与提示缓存

## 适用场景

- 在手机和桌面用一个应用切换多家模型服务
- 让模型在本地沙箱中读写文件、运行命令完成任务
- 接入 MCP 服务器和自定义技能扩展助手能力
- 会话数据全部留在本地并自行备份

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L26: Kelivo is a cross-platform LLM client built with Flutter for Android, iOS, macOS, Windows and Linux. Connect your o
> L103: - **Native protocols**: OpenAI Chat Completions and Responses API, Google Gemini and Vertex AI, and Anthropic Clau
> L114: - **Workspaces**: bind a conversation to a workspace to give the model eight tools: `shell`, `read_file`, `view_im

## 星数曲线

```mermaid
xychart-beta
    title "Chevey339/kelivo 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 4420 --> 4954
    line [4464, 4477, 4492, 4507, 4523, 4536, 4539, 4545, 4595, 4662, 4681, 4695, 4712, 4737, 4747, 4780, 4797, 4809, 4821, 4832, 4847, 4864, 4874, 4888, 4902, 4910, 4910]
```

2026-11-08 4,464 → 2026-12-08 4,910（+446）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `9785e1f41e15` · [字段定义](../../DATASET.md)*
