# yuseferi/token-defrag

⭐ 32 · Go · MIT · 推送 2027-01-01 · [GitHub](https://github.com/yuseferi/token-defrag) · [官网](https://github.com/yuseferi/token-defrag) · 个人维护

**为 Claude Code/OpenCode 会话压缩重复上下文的 CLI 代理，降低 token 成本**

Go 编写的本地 CLI：在 Claude Code CLI 之外提供代理模式，在提示缓存过期后对较早对话轮次做摘要以缩短重发的上下文；另提供 OpenCode V2 插件缩短大型工具输出、Pi 实验性启动器，以及 Codex CLI/Pi 的离线只读用量估算（estimate/doctor/stats）。运行在本机、无遥测；live 重写为可选且实验性，短会话或无中断的会话收益小，摘要会丢失部分细节导致额外重读请求。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI 代理在缓存过期后摘要旧轮次，实测长会话按清单价格省 24.6%–86.7% 成本
- OpenCode 插件缩短命令输出与失败日志，保留退出状态
- estimate/doctor/stats 离线只读估算历史会话的可节省量
- 本地 dashboard 展示节省趋势与集成设置

## 适用场景

- 长 Claude Code 会话中断后返回时降低重发缓存成本
- 为 OpenCode 安装插件压缩大型工具输出
- 离线估算自己历史会话的 token 节省空间

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L1: TokenDefrag: less re-reading, more building. For long Claude Code CLI sessions, OpenCode and Pi.
> L40: again. TokenDefrag summarizes older turns at that moment, so Claude rebuilds a shorter one.
> L44: |**Claude Code CLI with the proxy**|Command output and older turns|Long sessions you return to after a break. Littl

## 星数曲线

```mermaid
xychart-beta
    title "yuseferi/token-defrag 星数(近 9 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-10", "2026-12-14", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 19 --> 32
    line [21, 20, 22, 23, 24, 29, 30, 31, 31]
```

2026-12-04 21 → 2027-01-02 31（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `dbb33d4111b9` · [字段定义](../../DATASET.md)*
