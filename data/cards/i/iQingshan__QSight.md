# iQingshan/QSight

⭐ 4 · Python · 推送 2027-01-01 · [GitHub](https://github.com/iQingshan/QSight) · 个人维护

**面向安全测试人员的证据优先自主安全评估平台**

以状态机形式运行的安全评估平台（Beta）：将评估任务外化为可恢复的单一状态，按 observed→candidate→verified→impact-proven→outcome 的证据阶梯逐级验证发现，每条结论附带溯源且不可由执行器自我声明。由规划器每轮产出单一类型化 NextAction，配合范围 fail-closed、逐跳出口检查、沙箱隔离与高风险审批等边界控制。前后端一体分发，生产静态前端随包捆绑，部署无需 Node.js，支持 Windows/Linux 脚本与 Docker Compose 启动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 证据阶梯：每个发现区分观察/推断/验证/影响证明状态
- 任务状态持久化于数据库，进程重启后可恢复
- 内置安全边界：作用域 fail-closed、逐跳出口检查、沙箱与审批
- AI 应用测试能力：prompt 注入、RAG 租户隔离、工具调用等

## 适用场景

- 对授权目标做 Web/API 渗透测试并产出带证据的报告
- 测试 AI 应用的提示注入与租户隔离问题
- 长时间运行的评估任务在重启后继续执行

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L1: QSight — Evidence-first autonomous security assessment
> L22: **QSight is a runtime for turning incomplete security reasoning into verifiable outcomes.**

## 星数曲线

```mermaid
xychart-beta
    title "iQingshan/QSight 星数(近 3 点)"
    x-axis ["2026-12-21", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-21 3 → 2027-01-02 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `26b5185d5a1d` · [字段定义](../../DATASET.md)*
