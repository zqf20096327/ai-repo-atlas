# mengysun/DataParasite

⭐ 101 · JavaScript · BSD-3-Clause · 推送 2026-12-14 · [GitHub](https://github.com/mengysun/DataParasite) · 个人维护

**面向科研者的 LLM 并行在线实体数据采集框架**

利用现成编码 agent（如 Cursor-agent CLI、Codex CLI）作为编排器，把长清单实体信息采集拆解为可并行的独立子任务：单个 Python 脚本按 CSV 输入与 YAML 配置（任务结构、提示词、schema）执行并行 agentic 网络搜索，也可由 agent 先在线策展实体列表再运行管线。支持人工在环、纯手动 CLI 流程，以及用 ChatGPT 网页版起草配置。输出 JSONL 记录含计时、token 用量与成本估算。README 注明结果中的 URL 可能指向搜索起始页或失效，需人工核验来源。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 以编码 agent 为编排器，避免自建多 agent 框架
- 并行 agentic 网络搜索处理长实体清单
- 零输入引导：联网 agent 可先在线策展实体列表
- JSONL 记录含计时、token 用量与成本估算

## 适用场景

- 批量采集多位学者的学术履历数据
- 从公开网页策展实体清单后进入提取管线
- 计算社会科学研究中的可复现数据策展

## 场景标签

`网页抓取` `科研工具` · 领域:效率与自动化

## 证据(README 行号)

> L5: DataParasite is a simple yet versatile context engineered for scalable online data collection with LLMs. The project
> L13: Implementing parallel collection of entity information typically demands sophisticated multi-agent orchestration sy
> L30: 2. Ensure Python 3.10+ and install dependencies: `pip install -r requirements.txt`.

## 星数曲线

```mermaid
xychart-beta
    title "mengysun/DataParasite 星数(近 3 点)"
    x-axis ["2026-11-18", "2026-11-30", "2026-12-17"]
    y-axis "stars" 100 --> 103
    line [102, 101, 101]
```

2026-11-18 102 → 2026-12-17 101（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `6b8845af05e3` · [字段定义](../../DATASET.md)*
