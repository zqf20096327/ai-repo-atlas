# youngbryan97/aura

⭐ 157 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/youngbryan97/aura) · 个人维护

**在单台 Mac 上本地运行的认知架构 AI 系统研究项目**

Aura 是一个运行于单台 Apple Silicon Mac 的 AI 系统研究软件：系统自身持有持久记忆与目标，由确定性推理程序主导问题解析、答案获取与校验，语言模型仅在程序无法解决时兜底。支持关闭后保留记忆、通过观察学习游戏、以鼠标键盘操作应用、在沙箱中构建和试运行小程序并先在副本中测试自修复。附 24 项预注册'计算主体性'测试、三篇预印本、演示视频及一个面向人类与 AI 助手的只读研究目录网关（MCP 端点）。作者声明其仍处研究加固阶段，本地运行时回退面宽、可能脆弱。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 程序主导而非语言模型主导的推理架构，含答案校验与模型兜底路径
- 持久记忆、游戏观察学习、沙箱代码构建与自修复流水线
- 预注册 24 项测试（seed 101，commit aeefdca31）及可复现证据包（pytest/proof-bundle）
- 内置 φ（IIT 启发的整合度估计）、资源预算与权限系统日志记录

## 适用场景

- 在 Apple Silicon Mac 上本地研究认知架构与推理程序设计
- 复现或审计预注册的'计算主体性'测试实验
- 研究带权限治理与操作日志的本地自主 agent
- 通过只读研究网关检索该项目论文、演示与结果边界

## 场景标签

`Agent 记忆` `GUI 自动化` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L3: Aura is an AI system that runs on one Mac laptop. It has its own memory, its
> L108: Later work used Aura's resident 27B model and trained readers of its hidden
> L211: - **Hardware.** The target is Bryan's M5-class Apple Silicon Mac with 64 GB

## 星数曲线

```mermaid
xychart-beta
    title "youngbryan97/aura 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 156 --> 158
    line [157, 157]
```

2026-12-31 157 → 2027-01-02 157（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `160397e8f8ca` · [字段定义](../../DATASET.md)*
