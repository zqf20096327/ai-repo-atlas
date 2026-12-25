# techtheist/codeparity

⭐ 3 · Rust · MIT · 推送 2026-12-21 · [GitHub](https://github.com/techtheist/codeparity) · 个人维护

**检测文档、测试与代码不一致的仓库扫描工具**

Rust 编写的 CLI 工具，对仓库运行场景检查：比对文档默认值与代码、核对 agent 指令与 CI、标记失效示例，每条发现指向相关文件和行；提供覆盖率分数展示多少函数有匹配的文档/测试/断言。扫描离线运行、不需要 AI 模型、不执行代码；可选的 `review` 子命令将代码与注释发送给本地聊天服务器（Ollama/vLLM/LM Studio/Laya）做本地 AI 审查。通过 npx 或安装脚本分发，支持 CI 门禁与 MCP 接入。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 离线扫描：不需要 AI 模型，不运行代码或测试
- 每条发现指向相关文件与行，支持 JSON/Markdown 输出
- 可选本地 AI review，支持 Ollama/vLLM/LM Studio/Laya
- MCP 接入编码助手，CI 门禁可设零发现阈值

## 适用场景

- 改名命令后检查 README 是否还写着旧用法
- 分支合并前对比基线找出新引入的不一致
- 让编码助手通过 MCP 调用仓库一致性检查

## 场景标签

 · 领域:开发者工具/文档自动化

## 证据(README 行号)

> L18: Scans work offline. They need no AI model and never run your code or tests.
> L52: codeparity review .                     # Scan the working tree, with local AI

## 星数曲线

```mermaid
xychart-beta
    title "techtheist/codeparity 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-25"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-23 3 → 2026-12-25 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `2b6c2fe98d98` · [字段定义](../../DATASET.md)*
