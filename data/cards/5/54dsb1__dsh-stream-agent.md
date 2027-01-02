# 54dsb1/dsh-stream-agent

⭐ 11 · TypeScript · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/54dsb1/dsh-stream-agent) · [官网](https://www.npmjs.com/package/@hugesb/dsh-stream-agent) · 个人维护 · 中文 README

**为 DeepSeek Harness 提供单流 agent 协议的插件**

DeepSeek Harness 的 Cordis 插件，将宿主的回合制工具调用改为单流协议：一次请求内写完全部命令、闭合即派发、独立命令并行。提供标准通道（tf-* 命令 + 验收闸）与 PTC 兼容模式（run_code 程序化执行）两条通道，配套上下文治理（句柄化观测、确定性压缩、前缀缓存续接）、29 键上限配置、17 条命令协议与三入口控制面。仅 Node ≥22.18 运行，零 npm 依赖，须装入宿主专用 profile。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单流协议：一次请求写完全部命令、闭合即派发、独立命令并行
- 双通道：标准 tf-* 命令带验收闸，PTC 兼容模式让位宿主执行
- 上下文治理：结果句柄化、确定性压缩、前缀缓存重置点续接
- 29 键上限配置与终端/CLI/桌面三入口控制面

## 适用场景

- 在 DeepSeek Harness 中运行长会话 agent 任务并控制上下文与 token 预算
- 需要流式工具调用与变更回执、回滚台账的文件操作任务
- 对前缀缓存命中与重复请求成本敏感的 agent 会话管理

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L10: **给 DeepSeek Harness 换一颗单流的心。** 把"模型看到什么、何时被打断"从回合制改成单流协议：
> L18: |宿主|DeepSeek Harness ≥ `0.2.2-rc.1`（类型锚点 / 运行时实测 rc.3）|
> L19: |运行时|Node ≥ 22.18（原生类型擦除，零 npm 依赖）|

## 星数曲线

```mermaid
xychart-beta
    title "54dsb1/dsh-stream-agent 星数(近 8 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-10", "2026-12-14", "2026-12-24", "2026-12-28", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 11
    line [3, 5, 6, 7, 8, 9, 10, 10]
```

2026-12-04 3 → 2027-01-02 10（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `0b331f3431f9` · [字段定义](../../DATASET.md)*
