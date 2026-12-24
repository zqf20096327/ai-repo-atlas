# daggerhashimoto/openclaw-nerve

⭐ 876 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/daggerhashimoto/openclaw-nerve) · [官网](https://nerve.zone) · 个人维护

**OpenClaw 的实时 Web 控制台：语音、看板、会话与用量管理**

以浏览器界面运行在 OpenClaw 网关之前的控制平面：提供流式聊天、语音输入与 TTS、每个 agent 独立的工作区文件浏览器与编辑器、子代理会话树、kanban 任务板、cron 调度、审批/评审流程，以及 token 用量与成本跟踪。通过 WS/SSE/REST 代理网关接口，绑定 127.0.0.1 运行，支持密码认证。需 Node.js 22+、git 与 openclaw CLI 及一个 OpenClaw 网关，支持本地/混合/云端部署，提供脚本安装与手动源码安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 agent 单一控制平面：工作区、记忆、会话树、看板与审批流
- 语音交互：push-to-talk、唤醒词、本地 Whisper 转写、多 TTS 提供方
- 内联图表、diff、地图、公式等富输出渲染与 live 工作区编辑
- token 用量、成本、上下文压力与 Claude Code/Codex 计划额度可见

## 适用场景

- 在浏览器里集中管理多个 OpenClaw agent 的会话与任务
- 通过看板给 agent 派活并审批其提交的结果
- 跟踪长时间任务的 token 消耗与成本
- 用语音与 agent 对话并获取图表/地图等富格式回复

## 场景标签

`语音合成` `语音识别` · 领域:内容生成

## 证据(README 行号)

> L173: Nerve sits in front of the gateway and gives you a richer operating surface in the browser.
> L183: OpenClaw remains the engine. Nerve gives it a cockpit.
> L118: **Requires:** Node.js 22+ (OpenClaw itself needs 24.16+, so use Node.js 24 where both run), git and the `openclaw`

## 星数曲线

```mermaid
xychart-beta
    title "daggerhashimoto/openclaw-nerve 星数(近 10 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-20", "2026-12-24"]
    y-axis "stars" 870 --> 877
    line [871, 872, 871, 872, 871, 873, 874, 873, 874, 876]
```

2026-11-25 871 → 2026-12-24 876（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `e8ea23f218a4` · [字段定义](../../DATASET.md)*
