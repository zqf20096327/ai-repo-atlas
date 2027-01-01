# shinshin86/comfy-agent

⭐ 26 · TypeScript · MIT · 推送 2026-12-03 · [GitHub](https://github.com/shinshin86/comfy-agent) · [官网](https://www.npmjs.com/package/comfy-agent) · 个人维护

**无 GPU 创作者经 CLI/AI Agent 调用任意 ComfyUI 服务器生成图像/视频/音乐**

面向无本地 GPU 的个人创作者的 ComfyUI 命令行客户端：通过 connect 绑定任意可达的 ComfyUI 服务器（本机、Google Colab、RunPod、家庭 GPU 隧道），以 preset 形式导入并提交工作流，输出保存于本地 .comfy-agent 目录。内置 52 个环境 kit（含最低 GPU 型号与验证状态）、Colab cloudflared 隧道启动脚本、角色记忆（character/brief）、生成历史与离线 verify。为 Claude Code、Codex、Cursor、Gemini CLI、OpenClaw 等 agent 提供可安装的 skill 与 playbook，接口约定仅退出码 0/2/3 与结构化 JSON 错误。要求 Node.js 22+ 与可达的 ComfyUI 服务器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- connect 一次验证并记忆服务器 URL，preset 与输出在服务器重置后保留在本地
- 52 个 kit 以机器可读数据暴露 GPU、体积、安装时长与 E2E 验证证据
- comfy-agent skill install 为 Claude Code/Codex/Cursor/Gemini CLI/OpenClaw 安装捆绑技能
- 统一退出码（0/2/3）与 --json 结构化错误契约，便于 agent 分支处理

## 适用场景

- 没有本地 GPU 时在 Colab 上运行 ComfyUI 并把生成文件留在本地
- 让 Claude Code 等 AI agent 按结构化错误码自动驱动图像/视频/音乐生成
- 维护可复用角色（提示词/参考图/LoRA）跨会话持续创作
- 按 kit 目录中 GPU 与验证状态挑选合适的生成运行时

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L8: Comfy Agent is a CLI for GPU-less individual creators to delegate image, video,
> L43: ## For AI agents (Claude Code, Codex, Cursor, Gemini CLI, OpenClaw)
> L167: |`connect`|Verify and remember a ComfyUI URL.|

## 星数曲线

```mermaid
xychart-beta
    title "shinshin86/comfy-agent 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-09", "2026-12-18", "2026-12-31", "2027-01-01"]
    y-axis "stars" 22 --> 27
    line [23, 24, 25, 26, 26]
```

2026-12-02 23 → 2027-01-01 26（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `6959359f27ee` · [字段定义](../../DATASET.md)*
