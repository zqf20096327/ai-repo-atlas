# Ta0p1/ResolveLab

⭐ 104 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/Ta0p1/ResolveLab) · 个人维护 · 中文 README

**为 LLM agent 提供带故障注入与副作用判分的评估环境**

ResolveLab 向真实 HTTP 服务注入丢失确认、412 冲突、429 限流、权限撤销等故障，运行 agent 后依据服务器状态、提交日志与读取版本对整个回合判分，而非采信 agent 的自我声明；同一环境提供经回放验证的教师标签，可产出训练数据（BC/DAgger）。以 Python 包分发，含 CLI 与本地退款沙箱、CaseDesk 基准，离线回放无需模型或 API key；支持 pytest 夹具、JUnit/JSON 报告与发布研究的哈希锁定审计。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 注入会改变正确下一步动作的故障（502 后提交写、If-Match 冲突、Retry-After、权限撤销）
- 基于服务器状态与提交日志的副作用判分：重复提交、错误记录写入、无依据升级均判失败
- 预注册研究、哈希锁定输入，发布回合可在真实 HTTP 上无 GPU 回放审计
- 内置 CaseDesk 基准与本地退款沙箱，脚本化回放无需模型或 API key

## 适用场景

- 评估我的 agent 在故障注入场景下是否重复执行写操作
- 为 tool-calling agent 后训练生成经回放验证的 DAgger 标签
- 在 CI 中运行 agent 测试套件并输出 JUnit 报告
- 复算并审计已发布研究结果的可复现性

## 场景标签

`模型评测` · 领域:评测与运维

## 证据(README 行号)

> L3: **Would your agent refund twice after a 502?** ResolveLab injects failures into HTTP
> L109: injects those failures, and grades the episode from server state, the commit log and read
> L243: Transformers (`hf:`), Ollama, OpenAI-compatible servers, DeepSeek and Claude are supported.

## 星数曲线

```mermaid
xychart-beta
    title "Ta0p1/ResolveLab 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 103 --> 105
    line [104, 104]
```

2026-12-03 104 → 2027-01-02 104（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `fd23e57cff2e` · [字段定义](../../DATASET.md)*
