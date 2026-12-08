# Chevey339/kelivo

⭐ 4,930 · Dart · AGPL-3.0 · 推送 2026-12-07 · [GitHub](https://github.com/Chevey339/kelivo) · [官网](https://kelivo.psycheas.top) · 个人维护 · 中文 README

**面向手机与桌面的开源多平台 LLM 聊天客户端**

基于 Flutter 的跨平台 LLM 客户端，覆盖 Android、iOS、macOS、Windows 与 Linux（HarmonyOS 版在独立仓库维护）。用户接入自己的 API key 或登录订阅账号后使用模型；支持 OpenAI/Gemini/Claude 原生协议及任意 OpenAI 兼容端点，含自托管模型。模型可调用 MCP 服务器、导入技能、联网搜索，并可绑定工作区读写文件与执行命令（移动端经 PRoot/iSH 的 Linux 沙盒，桌面端走系统 shell）。数据本地存储，无自有账号系统，支持 WebDAV/S3 备份。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 接入 OpenAI、Gemini、Claude 协议及任意 OpenAI 兼容端点，含自托管模型
- 工作区提供 8 个工具（shell/读写文件/grep 等），移动端在 Linux 沙盒内运行
- MCP 支持（Streamable HTTP/SSE/STDIO）与 SKILL.md 技能导入
- 长期记忆后台管线：提取、去重、合并为四类记忆

## 适用场景

- 在手机和电脑上用一个客户端切换多个模型服务商
- 让模型在工作区里读写文件并执行命令完成任务的 Agent 使用
- 通过 MCP 服务器与自定义技能扩展客户端能力
- 本地存储对话与设置，自行备份到 WebDAV/S3

## 场景标签

`聊天机器人` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L5: **An open-source LLM client for mobile and desktop.**
> L26: Kelivo is a cross-platform LLM client built with Flutter for Android, iOS, macOS, Windows and Linux. Connect your o
> L28: Kelivo goes beyond chat. Models can search the web, call MCP servers, follow skills and remember what matters to yo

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `1e05b7f5b8bd` · [字段定义](../../DATASET.md)*
