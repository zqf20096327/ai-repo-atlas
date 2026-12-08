# Kirill89/reviewcerberus

⭐ 32 · Python · MIT · 推送 2026-11-16 · [GitHub](https://github.com/Kirill89/reviewcerberus) · 个人维护

**AI 代码审查 CLI/GitHub Action：分析 git 分支差异生成审查报告**

以 CLI、Docker 镜像与 GitHub Action 三种形式提供的代码审查工具：检测当前 git 分支，收集变更文件、commit 信息与 diff，交给带工具调用能力的 AI agent 分析，输出含严重级别分组的结构化 markdown 报告，可在 PR 上发内联评论。支持自定义审查指令、实验性的 Chain-of-Verification 置信度打分与 OpenGrep SAST 预扫描。运行需 Python 3.11+、Git 及至少一个模型服务凭证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 覆盖逻辑、安全（OWASP）、性能、代码质量等七类分析
- 支持 AWS Bedrock、Anthropic、Ollama、Moonshot、OpenAI 多后端
- 实验性 CoVe 验证模式：每条问题附 1-10 置信分
- GitHub Action 自动审查 PR 并发内联评论，可作质量门禁

## 适用场景

- 让 GitHub Action 在每次 PR 自动生成结构化审查评论
- 本地对功能分支与 main 的差异做上线前审查
- 结合 fail_on 设置按严重级别阻断合并
- 用自定义 guidelines.md 融入团队审查规范

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L5: AI-powered code review tool that analyzes git branch differences and generates
> L14: - **Multi-Provider**: AWS Bedrock, Anthropic API, Ollama, Moonshot, or OpenAI
> L123: 3. **Analyzes** using AI agent with access to:

## 星数曲线

```mermaid
xychart-beta
    title "Kirill89/reviewcerberus 星数(近 2 点)"
    x-axis ["2026-11-08", "2026-12-08"]
    y-axis "stars" 31 --> 33
    line [32, 32]
```

2026-11-08 32 → 2026-12-08 32（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `8f585a157d97` · [字段定义](../../DATASET.md)*
