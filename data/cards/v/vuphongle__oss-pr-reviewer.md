# vuphongle/oss-pr-reviewer

⭐ 110 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/vuphongle/oss-pr-reviewer) · 个人维护

**给开源维护者用 LLM 自动审查 GitHub PR 并输出结构化报告**

TypeScript CLI 与可选 GitHub Action：拉取 PR 元数据与补丁，应用受信基线规则与忽略配置，将可审查文本分批送入模型，校验并过滤模型发现，产出 Markdown 或 JSON 的建议性报告，由维护者决定修复或合并。默认走 OpenAI 适配器，支持 OpenAI-compatible 网关与实验性 Anthropic Messages；提供 --dry-run 预览、--since-head 增量审查与 --max-batches 上限。模型仅见补丁与元数据，不克隆仓库、不运行测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI 与 GitHub Action 双形态，输出 Markdown/JSON 结构化审查报告
- 默认 OpenAI 适配器，支持 openai-compatible 网关与实验性 Anthropic 适配器
- --dry-run 离线预览批次计划，无需模型或 API key
- 受信基线规则、忽略配置与批次预算（8 文件/40,000 字符）控制审查范围

## 适用场景

- 开源维护者为收到的 PR 生成建议性审查报告
- 在 CI 中对 pull_request 事件自动产出限幅的 job summary 与评论
- 用 --dry-run 校验仓库审查配置与批次覆盖范围
- 通过 --since-head 只审查上次审查后变更的文件

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: Review a GitHub pull request and save an advisory Markdown or JSON report. The CLI fetches PR metadata and patches, 
> L56: The default OpenAI adapter in the CLI and Action uses `gpt-6-luna`. Use `--model` or the Action's `model` input to 
> L128: - The model sees supplied metadata, repository guidance, and patches, rather than the full repository. The CLI doe

## 星数曲线

```mermaid
xychart-beta
    title "vuphongle/oss-pr-reviewer 星数(近 5 点)"
    x-axis ["2026-11-23", "2026-11-27", "2026-12-03", "2026-12-21", "2026-12-22"]
    y-axis "stars" 109 --> 114
    line [113, 112, 111, 110, 110]
```

2026-11-23 113 → 2026-12-22 110（-3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `8f863fe44b74` · [字段定义](../../DATASET.md)*
