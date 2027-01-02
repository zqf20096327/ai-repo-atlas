# ai-action/setup-ollama

⭐ 19 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/ai-action/setup-ollama) · [官网](https://github.com/marketplace/actions/setup-ollama) · 组织维护

**在 GitHub Actions 工作流中安装 Ollama CLI 的 Action**

一个 GitHub Actions 组件，用于在工作流运行环境中安装 Ollama CLI，使 CI 中可直接执行 ollama 命令（如运行模型提示）。提供 version 与 name 两个输入项，默认版本为 0.40.26。README 给出缓存模型目录以加速 CI 的配置示例，并说明自托管 Linux runner 缺少 zstd 时的故障排查方法。以 uses: ai-action/setup-ollama@v2 方式引用，MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 通过 uses: ai-action/setup-ollama@v2 在工作流中安装 Ollama CLI
- 支持 version 输入指定 CLI 版本，默认 0.40.26
- 提供模型目录缓存示例（配合 actions/cache）
- 包含自托管 runner 缺 zstd 的 FAQ 处理方案

## 适用场景

- 在 CI 流水线中运行本地模型的推理提示
- 自动化测试涉及 Ollama CLI 的工作流
- 缓存模型以缩短 CI 运行时间

## 场景标签

 · 领域:CI/CD / LLM 基础设施

## 证据(README 行号)

> L9: 🦙 Set up GitHub Actions workflow with Ollama.
> L25: - uses: ai-action/setup-ollama@v2

## 星数曲线

```mermaid
xychart-beta
    title "ai-action/setup-ollama 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-18", "2027-01-01", "2027-01-02"]
    y-axis "stars" 16 --> 20
    line [17, 18, 19, 19]
```

2026-12-04 17 → 2027-01-02 19（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `8256bb1a2a31` · [字段定义](../../DATASET.md)*
