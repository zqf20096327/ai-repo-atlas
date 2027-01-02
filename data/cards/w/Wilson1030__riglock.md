# Wilson1030/riglock

⭐ 181 · Python · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/Wilson1030/riglock) · [官网](https://wilson1030.github.io/riglock/) · 个人维护 · 中文 README

**为编码 Agent 提供 8 层任务路由、冷启动防自审与零 token Git 门禁**

面向使用编码 Agent 的开发者：RigLock 在编排层将工作分发到 8 个确定性层级，强制要求作者与验证者使用不同 dispatch（cold-start 反自审），协调者用 HMAC-SHA256 签名并持有合并权限；本地脚本执行零 token 的静态与 Git 门禁，不强制安装 Git hooks。支持 Claude Code、Codex CLI、Cursor 等宿主，提供 GitHub Action 与 CLI（npm/脚本/源码安装），需 Python 3.10+ 与 Git，默认零遥测、auto_update 默认关闭。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 冷启动验证：author_dispatch_id != verifier_dispatch_id 才接受通过判定
- 零 token 静态与 Git 门禁，gate-only 模式无需任何 LLM 提供商
- 协调者 HMAC-SHA256 签名，密钥存于 Git 树之外
- 验证产物逐字节相同碰撞检查，fail-closed 设计

## 适用场景

- 阻止编码 Agent 审批自己写的代码改动
- 按订阅的模型数量在 8 层确定性路由间降级运行
- 在 CI 中校验 riglock-proof-v1 证明信封

## 场景标签

`多智能体` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L44: Coding agents frequently verify their own edits, skip checks under context pressure, or run expensive models on tri
> L154: |`TIER_VERIFY`|Independent Verifier|Independently retest a high-risk candidate from a cold start using the audit b

## 星数曲线

```mermaid
xychart-beta
    title "Wilson1030/riglock 星数(近 7 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 69 --> 191
    line [79, 109, 142, 163, 169, 181, 181]
```

2026-12-26 79 → 2027-01-02 181（+102）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `58b3ad656c9f` · [字段定义](../../DATASET.md)*
