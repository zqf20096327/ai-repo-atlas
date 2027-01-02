# sphinxid/ocd

⭐ 35 · Rust · MIT · 推送 2027-01-01 · [GitHub](https://github.com/sphinxid/ocd) · 个人维护

**给 opencode 用户与开发者提供 Rust 重写的同功能 CLI/TUI 终端编码代理**

ocd 将终端 AI 编码代理 opencode v2 用 Rust 重写为单个自包含二进制，兼容上游的 CLI、TUI、HTTP API、配置文件与数据目录，可直接读取 opencode.json、会话、凭据与插件。跟踪 opencode 2.6.7，与上游逐场景对比，617/642 个场景输出一致。提供安装脚本、源码构建（Rust 1.88+ 与 C 编译器）与 ocd upgrade 自升级。共享上游数据目录，提供沙箱模式隔离试用；TUI 插件、语音端点等部分功能尚未支持。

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

- 单个自包含二进制包含 TUI、服务器与 Web UI
- 兼容 opencode 的 CLI/TUI/HTTP API/配置与数据目录
- 617/642 个与上游对比场景输出一致
- macOS、Windows 与 Linux（glibc）多平台发布与 CI 测试

## 适用场景

- 用 Rust 二进制替代原版 opencode 做终端编码工作
- 已有 opencode 配置和会话数据想无缝迁移使用
- 低内存设备上运行终端 AI 编码代理

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **ocd is opencode v2, the terminal AI coding agent, rewritten in Rust.**
> L71: |✅ **Same as upstream**|Sessions and history, the agent loop, permissions, built-in tools, Code Mode, agents/comman

## 星数曲线

```mermaid
xychart-beta
    title "sphinxid/ocd 星数(近 15 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 10 --> 36
    line [12, 13, 14, 15, 17, 20, 23, 24, 26, 27, 30, 31, 32, 34, 34]
```

2026-12-04 12 → 2027-01-02 34（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `3e4459f81367` · [字段定义](../../DATASET.md)*
