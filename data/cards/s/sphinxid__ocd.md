# sphinxid/ocd

⭐ 30 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/sphinxid/ocd) · 个人维护

**为终端 AI 编码代理用户提供 Rust 重写的 opencode 直接替代品**

ocd 是 opencode v2（终端 AI 编码代理）的 Rust 重写版，提供同一套 CLI、TUI、HTTP API、配置文件与数据目录，读取用户的 opencode.json、会话、凭据、插件和 OPENCODE_* 变量，可原地替换使用。产品为单个自包含二进制（含 TUI、server 与 web UI），支持 oc d upgrade 自升级，并持续跟踪上游 opencode 2.5.1，以 502 个并排场景做兼容性比对（476 个输出一致）。未覆盖项包括 TUI 插件、语音模型、内联图片视频等实验特性。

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

- Drop-in 兼容：读取 opencode 的配置、会话、凭据与插件，仅二进制名不同
- 单个自包含二进制包含 TUI、server 与 web UI，支持 ocd upgrade 自升级
- 502 个并排场景中 476 个与 opencode 2.5.1 输出一致，并有 CI 全平台测试
- README 附带与上游的启动时间与内存占用测量数据

## 适用场景

- 想在终端里继续使用 opencode 工作流但换用 Rust 实现
- 需要同时运行 TUI、HTTP API 与 web UI 而不装多个组件
- 依赖 opencode 配置、会话与插件数据并希望无缝迁移

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **ocd is opencode v2, the terminal AI coding agent, rewritten in Rust.**
> L68: |✅ **Same as upstream**|Sessions and history, the agent loop, permissions, built-in tools, Code Mode, agents/comman

## 星数曲线

```mermaid
xychart-beta
    title "sphinxid/ocd 星数(近 15 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-04", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 6 --> 32
    line [8, 9, 10, 11, 12, 13, 14, 15, 17, 20, 23, 24, 26, 27, 30]
```

2026-11-25 8 → 2026-12-24 30（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `e447ddc07dc2` · [字段定义](../../DATASET.md)*
