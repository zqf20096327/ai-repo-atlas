# hercyna/hercyna

⭐ 60 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/hercyna/hercyna) · [官网](https://hercyna.org) · 个人维护

**按 Agent 后续决策正确性给记忆产品打分的评测基准**

Hercyna 是一个实验性的 Agent 记忆产品评测基准与 CLI 工具包。每个用例由带日期的历史和一条请求组成，被测记忆产品读取历史后返回一段短视图，仅看该视图的决策模型从五个离散动作中选一，规则 oracle 给出正确答案。指标并列统计错误动作、扣留动作、正确动作，并以决策模型自身全历史噪声底线为参照，另统计账本开销与摄取失败数。行序固定不排名，配对自助检验、预注册协议与可复现的论文数值重建脚本。供记忆产品开发者自测与提交结果。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 错误动作/扣留动作/正确动作三率并列，配全历史噪声底线
- 每决策者配对检验的分离规则与失败摄取数、5% 阈值徽章
- bench CLI 支持 init/check/run/submit，store 只需两个方法的单文件
- 预注册协议与一键离线重建脚本，输出以 SHA-256 摘要校验

## 适用场景

- 为自研的记忆存储跑一轮可复现的基准测试
- 在提交社区页面之前用无密钥的 check 做事实留存检查
- 离线重建并校验论文数值与派生 JSON 文件

## 场景标签

`Agent 记忆` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L5: Hercyna scores agent memory products by the decisions an agent makes from what they return. Each case is a dated his
> L57: |`hercyna check`|Shows which deciding facts of the Study 3 cases are still in what your store returns, beside BM25 
> L58: |`hercyna run`|Has an agent act on your views and counts wrong, withheld and right actions, under a spend cap|Your 

## 星数曲线

```mermaid
xychart-beta
    title "hercyna/hercyna 星数(近 8 点)"
    x-axis ["2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 49 --> 61
    line [51, 50, 55, 59, 60, 59, 60, 60]
```

2026-12-25 51 → 2027-01-02 60（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `695f4357c046` · [字段定义](../../DATASET.md)*
