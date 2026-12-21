# sphinxid/ocd

⭐ 24 · Rust · MIT · 推送 2026-12-20 · [GitHub](https://github.com/sphinxid/ocd) · 个人维护

**为 opencode 用户提供 Rust 重写的同接口终端 AI 编码代理**

将终端 AI 编码代理 opencode v2 用 Rust 重写为单一自包含二进制，宣称包含 TUI、HTTP 服务器与 Web UI。保持与上游相同的 CLI、TUI、HTTP API、配置文件与数据目录（读取 opencode.json、会话、凭据、插件），跟踪上游 2.5.1 版本并以 502 个并排场景做一致性对比（476 个输出一致）。提供 install.sh 脚本安装、 Releases 的 Windows zip、cargo 源码构建路径，以及 ocd upgrade 自升级。共用上游数据目录，提供 sandbox 隔离试用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制包含 TUI、服务器与 Web UI，支持 ocd upgrade 自升级
- 与 opencode 2.5.1 并排对比：476/502 场景输出一致
- 兼容上游的配置、会话、凭据、插件与 MCP servers
- 附带自测的启动时间与内存占用数据表

## 适用场景

- 在终端用 TUI 与 AI 编码代理协作开发项目
- 通过 HTTP API 与 Web UI 集成编码代理到工作流
- 在低配机器上以占用更少资源的二进制运行同类代理

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **ocd is opencode v2, the terminal AI coding agent, rewritten in Rust.**
> L68: |✅ **Same as upstream**|Sessions and history, the agent loop, permissions, built-in tools, Code Mode, agents/comman

## 星数曲线

```mermaid
xychart-beta
    title "sphinxid/ocd 星数(近 14 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-04", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 6 --> 25
    line [7, 8, 9, 10, 11, 12, 13, 14, 15, 17, 20, 23, 24, 24]
```

2026-11-22 7 → 2026-12-21 24（+17）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `f2bdbc9b17fd` · [字段定义](../../DATASET.md)*
