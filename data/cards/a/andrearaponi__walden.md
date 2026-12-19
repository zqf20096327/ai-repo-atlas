# andrearaponi/walden

⭐ 67 · Go · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/andrearaponi/walden) · [官网](https://andrearaponi.github.io/walden/) · 个人维护

**给开发团队以规格驱动的可验证交付流程 CLI**

Go 编写的确定性 CLI，将功能开发约束在 Requirements→Design→Tasks→Execute 四阶段审批门内：需求以 EARS 验收标准书写，设计须覆盖全部条目，每个任务附带可执行验证证明，完成后记录绑定规范与代码的证据；变更后通过新鲜度指纹暴露失效项，walden release check 作为 CI 发布门。多数团队通过编码代理使用其 AI 技能（草拟需求、设计架构、驱动 CLI），人工审批保留给用户。二进制零外部依赖，提供 GitHub Releases 安装脚本、go install 源码安装及 Windows 下载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 四阶段审批门工作流与 EARS 验收标准（100% 可追溯覆盖）
- staleness 机制：规范或代码变更后标记不再成立的证明
- walden release check 作为 CI 发布门，Strict 模式绑定提交
- AI 技能经 Skills CLI 安装到 Claude Code/Codex/Copilot/OpenCode

## 适用场景

- 功能开发从需求到发布走规范化审批流程
- CI 中阻止规范与代码不一致的功能发布
- 存量仓库用 walden adopt 检查并补跑既有规范的证明

## 场景标签

 · 领域:软件开发工具/需求工程

## 证据(README 行号)

> L8: Walden proves that your code meets its spec, and shows what is no longer proven when either one changes. It is an op
> L31: Most teams run Walden through a coding agent. The AI skill handles the non-deterministic half — asking clarifying q
> L163: |The skill authors|The CLI enforces|

## 星数曲线

```mermaid
xychart-beta
    title "andrearaponi/walden 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-11-27", "2026-12-06", "2026-12-18", "2026-12-19"]
    y-axis "stars" 61 --> 68
    line [62, 63, 65, 67, 67]
```

2026-11-20 62 → 2026-12-19 67（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `15161f0f0a83` · [字段定义](../../DATASET.md)*
