# gal-a/qikly

⭐ 44 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/gal-a/qikly) · [官网](https://www.qikly.com/) · 个人维护

**从验收标准生成测试套件的 Python 变异测试工具**

qikly 是一个 Python 命令行测试工具，核心 `--score` 命令对代码做变异测试：在代码副本中植入故障，运行既有测试判断每个故障是否被捕获，将漏检项转为待回答的行为问题，无需模型和 API key，可运行于 CI。步骤 2-3 则从编码 agent 看不到的验收标准生成测试并写入代码，此部分需要 Gemini、Anthropic 或 OpenAI 的 key。pip 安装，亦可用 uv 免安装运行。README 注明高分不证明代码正确。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 变异测试打分：植入故障检测测试盲区，无需模型与 key，可跑在每次 PR 上
- 漏检故障转为行为问题，--scaffold 生成任务文件、--tasks 写测试
- 支持 --changed-since 仅检查变更行、--json 输出可发布的 CI 评论
- 内置 50 个 Python 库的实测数据：年轻库测试漏检 41%、成熟库 17%

## 适用场景

- 检查现有测试套件漏掉了哪些行为变更
- 让编码 agent 在看不到验收标准的情况下写实现与测试
- 在 pull request 上对变更行做自动化测试质量检查

## 场景标签

 · 领域:开发者工具/软件测试

## 证据(README 行号)

> L45: |**The test**|💨 Smoke goes into a practice copy of the house, one room at a time|**Mutation testing**: each **mutan
> L52: |**In CI**|🔁 An inspection on every change to the house|No model and no key, so it can run on every pull request; s
> L163: 2. **Set one API key**, for steps 2 and 3: Google Gemini (free tier, no card),

## 星数曲线

```mermaid
xychart-beta
    title "gal-a/qikly 星数(近 12 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-21", "2026-12-27", "2026-12-28"]
    y-axis "stars" 24 --> 45
    line [25, 26, 33, 34, 36, 37, 38, 41, 42, 43, 44, 44]
```

2026-11-29 25 → 2026-12-28 44（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `7f5d939fefba` · [字段定义](../../DATASET.md)*
