# replikativ/muschel

⭐ 25 · Clojure · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/replikativ/muschel) · [官网](https://simm.is) · 组织维护

**为 LLM agent 提供带权限控制与沙箱的 bash 解释执行库**

muschel 是一个 Clojure(Script) 库，将 bash/POSIX shell 源码解析为结构化 AST，按 allow/deny 的 permit 规则门控每个副作用，再经可插拔宿主（JVM、babashka、Node.js、浏览器虚拟 FS）执行。安全机制分四层：FS 协议、内建命令宿主、解析时+运行时双重 permit 检查、可选的 Linux bubblewrap 沙箱宿主，另支持资源预算中断与调用追踪。面向构建 LLM agent shell 的开发者，agent 可自然输出 bash 而不获得完整系统权限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 解析真实 bash 为 AST，支持 heredoc、$() 替换、动态分发等门控
- permit 在解析时与运行时双重检查，规则为数据形式（多种匹配器）
- 四类运行时：JVM、babashka、Node.js、浏览器（纯虚拟 FS，无 spawn）
- 可选 Linux bubblewrap 沙箱与 systemd-run 资源上限

## 适用场景

- 为 LLM agent 提供受控的 shell 执行环境
- 替代简单的 argv 白名单工具调用方案
- 在浏览器内以虚拟文件系统运行 agent 的 shell 命令

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L13: Built for LLM agent shells: agents emit bash naturally, and muschel lets
> L27: gate every effect through a permit, and execute through a host you
> L260: Full walkthrough including a worked LLM-agent integration is in

## 星数曲线

```mermaid
xychart-beta
    title "replikativ/muschel 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-12-14", "2026-12-19", "2026-12-22"]
    y-axis "stars" 21 --> 26
    line [22, 23, 25, 25]
```

2026-11-23 22 → 2026-12-22 25（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `2f1f44363e42` · [字段定义](../../DATASET.md)*
