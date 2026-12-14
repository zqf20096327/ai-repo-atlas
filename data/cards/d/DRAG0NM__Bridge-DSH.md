# DRAG0NM/Bridge-DSH

⭐ 3 · TypeScript · MIT · 推送 2026-12-12 · [GitHub](https://github.com/DRAG0NM/Bridge-DSH) · [官网](https://www.npmjs.com/package/@drag0nm/bridge-dsh) · 个人维护 · 中文 README

**为 DeepSeek Harness 提供可视控制面板与 TLS 固定 MCP 桥接**

以 DeepSeek Harness 插件形式分发的管理工具：在 Harness 界面右下角内嵌 Settings/Tasks/Doctor 三个控制面板，通过 tls-pinned-v3 本地 TLS 1.3 管道（Windows 命名管道/Unix socket）连接 MCP 客户端，用于锁定模型与 provider 路由、设置新会话权限预设、实时查看或取消后台任务、跨重启恢复空闲 [MCP] 会话。提供 16 个 MCP 工具，覆盖诊断、任务执行与会话生命周期。要求 Node.js 22.19+ 与 DeepSeek Harness 0.2.2+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- mutual TLS 1.3 固定管道（tls-pinned-v3），基于 $DSH_HOME 令牌的角色派生密钥
- 16 个 MCP 工具：诊断发现（4）、任务执行（7）、会话生命周期（5）
- 支持 web 与 desktop 两种 profile，单一 dist-package 分发
- 重启后空闲会话自动恢复（route/approval 策略匹配时），传输失败自动重试一次

## 适用场景

- 锁定编码代理会话使用的模型与 provider，防止中途换模型
- 在浏览器/桌面界面实时查看、取消后台代理任务
- MCP 客户端与 Harness 之间的本地安全桥接接入

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L15: **Bridge-DSH** places a native bottom-right control panel (`Settings`, `Tasks`, `Doctor`) directly inside DeepSeek 
> L57: Requirements: Node.js **22.19+** and DeepSeek Harness **0.2.2+** (`>=0.2.2-rc.1 <0.2.3`). Install the prebuilt `@dr

## 星数曲线

```mermaid
xychart-beta
    title "DRAG0NM/Bridge-DSH 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-14"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-12 3 → 2026-12-14 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `c4d7f5c308e2` · [字段定义](../../DATASET.md)*
