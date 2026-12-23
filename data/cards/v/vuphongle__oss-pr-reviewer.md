# vuphongle/oss-pr-reviewer

⭐ 110 · TypeScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/vuphongle/oss-pr-reviewer) · 个人维护

**给开源维护者的 AI PR 审查 CLI 与 GitHub Action**

TypeScript 编写的命令行工具与 GitHub Action，读取 GitHub PR 的元数据和补丁，按可信的 base-commit 规则与忽略配置过滤，将可审查文本分批送入 LLM，对模型返回的发现做校验和过滤，输出 Markdown 或 JSON 的建议性审查报告。默认使用 OpenAI 适配器，支持 OpenAI 兼容网关与实验性的 Anthropic Messages 适配器。模型只看到补丁与元数据，不克隆代码、不运行测试；分批有文件数与字符数预算上限；附带 --dry-run 预览、--since-head 增量审查与离线评分命令。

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

- 读取 GitHub PR 补丁并分批发送模型，输出 Markdown/JSON 结构化审查发现
- 支持 OpenAI、OpenAI 兼容网关与实验性 Anthropic Messages 三种适配器
- --dry-run 预览无需模型凭据，--since-head 基于上次 head SHA 做增量审查
- 附带离线评分命令与六个模型的对比基准数据

## 适用场景

- 开源仓库维护者让 AI 对 pull request 生成审查报告
- CI 中通过 GitHub Action 在 pull_request 事件时产出审查摘要
- 对不同模型在真实 PR 上的审查表现做对比评测

## 场景标签

`代码审查` `模型评测` · 领域:编码与开发

## 证据(README 行号)

> L3: Review a GitHub pull request and save an advisory Markdown or JSON report. The CLI fetches PR metadata and patches, 
> L68: The default OpenAI adapter in the CLI and Action uses `gpt-6-luna`. Use `--model` or the Action's `model` input to 

## 星数曲线

```mermaid
xychart-beta
    title "vuphongle/oss-pr-reviewer 星数(近 5 点)"
    x-axis ["2026-11-24", "2026-11-27", "2026-12-03", "2026-12-21", "2026-12-23"]
    y-axis "stars" 109 --> 114
    line [113, 112, 111, 110, 110]
```

2026-11-24 113 → 2026-12-23 110（-3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `5c2434114096` · [字段定义](../../DATASET.md)*
