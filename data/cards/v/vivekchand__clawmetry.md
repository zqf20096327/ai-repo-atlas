# vivekchand/clawmetry

⭐ 447 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/vivekchand/clawmetry) · [官网](https://clawmetry.com) · 个人维护

**为 AI agent 运行时提供会话、工具调用、token 与成本的观测治理面板**

以独立守护进程读取本机各 agent 运行时已有的会话文件与日志，无需 SDK 或代码改动，输出会话时间线、逐工具回放、token 与费用分解、循环/重复失败等轨迹信号，并汇总为按运行时/模型/天计的成本视图；提供可选的 LLM 调用 HTTP 拦截器与工具调用审批控制。开源版读取 OpenClaw、NVIDIA NemoClaw、Goose、Qwen Code 四种运行时，其余 29 种由闭源 companion 包在付费计划下读取。物理 AI 部分处于早期限定范围试点，不提供安全认证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 读取 33 种 agent 运行时的会话文件，零改动接入（session-file tailing）
- 按 provider 分别设定上下文窗口尺子并标注 provenance（model_table/explicit_marker/observed_floor/default）
- 可选 HTTP 拦截器与审批/工具风险策略、OTel 导出与防篡改审计日志（Pro）
- 桌面应用（macOS/Windows/Linux）与 pip 安装两种途径，本地数据默认不出机器

## 适用场景

- 在同一台开发机上集中查看多个 agent 运行时的 token 消耗与费用
- 排查 agent 循环、重复失败与上下文溢出问题
- 对高风险工具调用设置预算上限与运行前审批

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L15: **Observability and governance for digital agents and physical AI.** Follow
> L54: |**What it does**|Reads the session files and logs your agents already write. No SDK, no code change, no instrument
> L56: |**What's free**|`pip install clawmetry` reads **OpenClaw, NVIDIA NemoClaw, Goose and Qwen Code** with no account, 

## 星数曲线

```mermaid
xychart-beta
    title "vivekchand/clawmetry 星数(近 8 点)"
    x-axis ["2026-12-03", "2026-12-07", "2026-12-10", "2026-12-26", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 439 --> 448
    line [440, 441, 443, 444, 445, 446, 447, 447]
```

2026-12-03 440 → 2027-01-01 447（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `99e794f0324d` · [字段定义](../../DATASET.md)*
