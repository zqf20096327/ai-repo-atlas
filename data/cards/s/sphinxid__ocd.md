# sphinxid/ocd

⭐ 34 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/sphinxid/ocd) · 个人维护

**opencode v2 的 Rust 重写版：同接口的终端 AI 编码代理**

将终端 AI 编码代理 opencode v2 用 Rust 重写为单个自包含二进制，保持与上游相同的 CLI、TUI、HTTP API、配置文件、数据目录与会话凭据，可直接读取 opencode.json 等现有数据。跟踪上游 2.6.7 版本并做 642 个场景的并排对比（617 个输出一致）。含 TUI、后台服务器与 Web UI，支持 ocd upgrade 自升级；README 给出启动时间与内存占用的对照测量数据。Linux/macOS/Windows 均提供安装脚本或安装包，源码构建需 Rust 1.88+ 与 C 编译器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 与 opencode 共享数据目录、配置、凭据与插件的 drop-in 替换
- 单二进制包含 TUI、服务器与 Web UI，支持 ocd upgrade 自升级
- 642 个并排兼容场景中 617 个输出一致（README 声明）
- CI 在 macOS、Windows、Linux ARM 上运行完整测试套件

## 适用场景

- 在终端用 AI 代理解释、修改当前代码仓库
- 已有 opencode 会话与配置时切换运行时而不迁移数据
- 通过 HTTP API 与 Web UI 提供编码代理服务

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: **ocd is opencode v2, the terminal AI coding agent, rewritten in Rust.**
> L68: |✅ **Same as upstream**|Sessions and history, the agent loop, permissions, built-in tools, Code Mode, agents/comman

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `4c93a3c708bf` · [字段定义](../../DATASET.md)*
