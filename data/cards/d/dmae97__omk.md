# dmae97/omk

⭐ 156 · TypeScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/dmae97/omk) · 个人维护 · 中文 README

**终端里的开源多模型编码 Agent CLI，目标以自定检查通过才算完成**

TypeScript 编写的 MIT 许可终端 AI 编码 Agent 与终端 IDE 工作区。核心机制：/goal verify 由用户定义验收命令，每轮结束重跑、退出码为 0 才算完成，--lock-tests 可锁定测试文件防篡改；同一会话内用 /model 在订阅、API key 与本地 OpenAI 兼容模型间切换；内置 bash 默认运行于 fail-closed 的 OS 沙箱（macOS sandbox-exec / Linux bwrap），断网并有写范围限制。默认仅启动单 Agent 工具循环，子代理、MCP、技能与扩展均需显式配置加载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- /goal verify 验收门：自定义检查命令通过才算完成，--lock-tests 锁定测试文件
- 单会话内 /model 切换 Claude、Codex、Gemini、Grok、Kimi、GLM、DeepSeek 或本地模型
- 内置 bash 默认在 fail-closed OS 沙箱运行，默认禁网并有破坏性命令防护
- 终端 IDE 工作区：文件树侧栏、行号预览抽屉（拦截密钥文件）、只读 /plan 模式

## 适用场景

- 在终端里用多个模型完成同一编码任务而不切换工具
- 要求修复必须通过指定测试命令才接受完成
- 在无网络的 OS 沙箱中本地运行 Agent 操作仓库

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L129: OMK (Open Multi-Agent Kit) is a lightweight, MIT-licensed open-source AI coding
> L137: An AI saying “done” is not an acceptance check. With `/goal verify`, you choose
> L224:  or a local OpenAI-compatible model (Ollama, vLLM). An existing Claude Code or

## 星数曲线

```mermaid
xychart-beta
    title "dmae97/omk 星数(近 6 点)"
    x-axis ["2026-11-12", "2026-11-14", "2026-11-30", "2026-12-02", "2026-12-09", "2026-12-11"]
    y-axis "stars" 151 --> 157
    line [152, 153, 154, 155, 156, 156]
```

2026-11-12 152 → 2026-12-11 156（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `f655c32a4964` · [字段定义](../../DATASET.md)*
