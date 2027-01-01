# verseles/codewalk

⭐ 195 · Dart · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/verseles/codewalk) · 个人维护

**多端客户端：在手机/桌面/浏览器跟进并操控编码 agent**

用 Flutter 构建的跨平台（Android/Linux/macOS/Windows/Web）客户端，连接运行在用户自己电脑或服务器上的编码 agent（OpenCode、Codex、Claude Code、Antigravity）。机制：通过 SSH 或服务端口配对服务器，实时展示对话流、工具调用与命令，可从任意设备审批命令、追加提示；支持 Mermaid 图表渲染、语音听写（本地模型或在线服务）、模型配额查看、Git worktree 分支会话、文件浏览与终端。服务器端须已安装对应 CLI 并登录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Android/桌面/Web 三类构建，通过 QR 码或配对链接连接服务器
- 实时会话：流式回复、命令审批、排队/插话、撤销与分叉
- 语音输入：本地 ASR 模型（tinyasr/Parakeet v3）或 OpenAI 兼容在线服务
- 显示模型订阅配额与余额（OpenRouter、DeepSeek 等）

## 适用场景

- 在手机上跟进并审批桌面电脑上运行的编码 agent 任务
- 浏览器直接访问自建 OpenCode 服务器
- 开车时用语音与 agent 对话

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5: **A native client for OpenCode, Codex, Claude Code and Antigravity, on your phone, desktop, and browser.**
> L11: Your computer or server runs the agents; CodeWalk lets you follow and steer them from any device. Start a task at y

## 星数曲线

```mermaid
xychart-beta
    title "verseles/codewalk 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-07", "2026-12-12", "2026-12-18", "2027-01-01"]
    y-axis "stars" 190 --> 196
    line [191, 192, 193, 194, 195, 195]
```

2026-12-03 191 → 2027-01-01 195（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `a9ecb28ec510` · [字段定义](../../DATASET.md)*
