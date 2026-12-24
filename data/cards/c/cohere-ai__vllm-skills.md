# cohere-ai/vllm-skills

⭐ 10 · Apache-2.0 · 推送 2026-06-24 · [GitHub](https://github.com/cohere-ai/vllm-skills) · 组织维护

**为 vLLM 长期维护 fork 的 AI agent 技能集：自动 rebase 与验证**

五个可组合的 SKILL.md 技能，供 AI 编码 agent 读取并交互执行，用于长期维护 vLLM fork：检测上游新版本、将自定义提交 rebase 到新基线、利用上游 diff 上下文解决冲突，并迭代运行用户定义的测试/基准/评测直至通过。技能遵循 Agent Skills 格式，仅依赖 shell、文件系统与 git。前置工具包括 uv、已认证的 gh、Hugging Face token 与 upstream remote；本地测试在 NVIDIA GPU 上运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五个技能覆盖检测、rebase、冲突解决、测试验证到端到端编排
- 遵循 Cursor 使用的 Agent Skills 格式，其他能读 Markdown 指令的编码 agent 亦可使用
- 本地复现 Buildkite CI 等价测试并解析 .buildkite/test_areas 配置
- 附带 Cohere 转录模型 v0.19.1 案例的复现文档

## 适用场景

- 让编码 agent 自动将我的 vLLM fork 同步到上游新版本
- fork 与上游冲突时借助上游 diff 上下文解决合并冲突
- 在 NVIDIA GPU 上本地运行与 CI 等价的测试验证

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: > AI agent skills for keeping a long-lived vLLM fork in sync with upstream — automated rebase, conflict resolution, 
> L16: Each skill is a `SKILL.md` markdown file with YAML frontmatter (`name`, `description`), following the Agent Skills 

## 星数曲线

```mermaid
xychart-beta
    title "cohere-ai/vllm-skills 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-24"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-23 10 → 2026-12-24 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `9e3a339e3249` · [字段定义](../../DATASET.md)*
