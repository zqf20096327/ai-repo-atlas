# nextain/naia-shell

⭐ 18 · TypeScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/nextain/naia-shell) · [官网](https://www.naia.land) · 组织维护

**给任意 AI agent 加上虚拟形象与语音的开源可视化外壳与本地工作区**

基于 Tauri/Rust 与 Web 的可视化 agent 外壳：将 Character Card（.png/.json/.charx）转换为 .nva 视频形象与 .naia 主题，无需 3D 绑定，浏览器内支持 WebGPU/WebLLM 本地推理与 OPFS 本地文件存储。通过 naia-bridge（连接订阅 CLI、本地 OpenAI 兼容端点、SSH）与 naia-mcp（记忆/知识库 MCP 服务）让 Claude Code、Codex 等外部 agent 驱动形象与语音。桌面端完整路径需额外的 naia-agent 仓库；形象/主题的 AI 生成管线属闭源 SaaS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Character Card 转 .nva 形象，无需 3D/Live2D 绑定
- 浏览器内 WebGPU/WebLLM 本地推理，文件存于 OPFS
- naia-bridge + naia-mcp 让外部 agent 获得形象与语音
- Brain/Body/Environment 分层，brain 进程可替换

## 适用场景

- 为自己的 CLI agent 配置可视化形象与语音输出
- 浏览器内本地运行 LLM 并处理本地文件与幻灯片
- 为 agent 挂载记忆与知识库 MCP 工具

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L24: pages, or give your own AI agent (Claude Code, Codex, OpenCode, Antigravity,
> L47: |`packages/naia-bridge` (`@nextain/naia-bridge`)|Local bridge: subscription CLIs and local OpenAI-compatible endpoi
> L117: - **Brain** (cognition): what to say, which tools to use — `naia-agent`, separate process.

## 星数曲线

```mermaid
xychart-beta
    title "nextain/naia-shell 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-22", "2026-12-24"]
    y-axis "stars" 16 --> 19
    line [17, 18, 18]
```

2026-12-18 17 → 2026-12-24 18（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `ec0310a46a36` · [字段定义](../../DATASET.md)*
