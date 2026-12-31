# vuphongle/oss-pr-reviewer

⭐ 111 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/vuphongle/oss-pr-reviewer) · 个人维护

**面向开源维护者的 AI PR 审查 CLI 与 GitHub Action**

TypeScript CLI 与可选 GitHub Action：读取 GitHub PR 的元数据与补丁，按可信 base-commit 规则过滤并忽略无关文件，将可审文本分批送入 LLM，对模型结果做校验与过滤，输出 Markdown 或 JSON 的建议性审查报告，由维护者自行决定修复或合并。默认走 OpenAI 适配器（gpt-6-luna），支持 OpenAI 兼容网关与实验性的 Anthropic Messages 适配器；模型只见补丁与元数据，不克隆仓库、不运行测试。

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

- CLI 与 GitHub Action 两种运行方式，输出 Markdown 或 JSON 报告
- 支持 OpenAI 默认适配器、OpenAI 兼容网关与实验性 Anthropic 适配器
- --dry-run 预览与 --since-head 增量审查，无需模型密钥即可预览
- 附六模型在同一批 14 个公开 PR 上的回放对比数据与离线评分命令

## 适用场景

- 开源项目维护者对收到的 PR 自动生成结构化审查建议
- 在 GitHub Action 中对 pull_request 事件产出有界摘要或评论
- 对大体积 PR 分批审查并按严重级别过滤发现
- 对比不同模型在同一批 PR 上的审查表现

## 场景标签

`代码审查` · 领域:编码与开发

## 证据(README 行号)

> L3: Review a GitHub pull request and save an advisory Markdown or JSON report. The CLI fetches PR metadata and patches, 
> L66: The default OpenAI adapter in the CLI and Action uses `gpt-6-luna`. Use `--model` or the Action's `model` input to 

## 星数曲线

```mermaid
xychart-beta
    title "vuphongle/oss-pr-reviewer 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-21", "2026-12-30", "2026-12-31"]
    y-axis "stars" 109 --> 113
    line [112, 111, 110, 111, 111]
```

2026-12-02 112 → 2026-12-31 111（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `1bac79e71ddd` · [字段定义](../../DATASET.md)*
