# opensec-git/Pi-Bolt

⭐ 1,371 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/opensec-git/Pi-Bolt) · [官网](https://pi-bolt.opensec.in) · 组织维护

**为开发者提供 Pi 编码代理的 AOT 原生可执行版本**

将 Pi 编码代理预编译为单一原生可执行文件：Bun 打包为 JavaScriptCore 字节码，AOT 编译器将全部函数转为机器码，配合预构建堆与训练配置文件降低启动触页。命令、会话、设置、provider 登录与 Pi 扩展沿用原配置。提供子代理并行、扩展编译进二进制、内置 grep/find、ACP/MCP 接入编辑器与其他代理、Android 应用远程控制、可回滚更新。覆盖 macOS/Linux/Windows/ARM64/Android(Termux)。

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

- AOT 编译为单一原生可执行文件，启动与运行指标以基准数据呈现
- 复用 ~/.pi/agent 配置，Pi 扩展无需改动即可运行
- pi-bolt --acp 接入 Zed/JetBrains/VS Code/Neovim，--mcp 提供 MCP 服务
- 支持 Homebrew/Nix/npm/Scoop 与 curl 脚本多渠道安装及回滚更新

## 适用场景

- 在终端项目中运行编码代理并缩短启动等待
- 在 Zed、JetBrains、VS Code 等编辑器中接入编码代理
- 通过 Android 应用在局域网或隧道内跟随和操控会话
- 资源受限设备（如 Termux）上运行编码代理

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L5:  The Pi coding agent, compiled ahead of time to native code.
> L30: Then run `pi-bolt` in any project. New to Pi? `/login` connects a provider; your `~/.pi/agent` is used as is.
> L67: - **Editors and other agents.** `pi-bolt --acp` runs in Zed, JetBrains IDEs, VS Code and Neovim; `pi-bolt --mcp` se

## 星数曲线

```mermaid
xychart-beta
    title "opensec-git/Pi-Bolt 星数(近 25 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 840 --> 1419
    line [888, 889, 890, 897, 898, 901, 923, 948, 954, 958, 963, 966, 973, 974, 1050, 1133, 1178, 1199, 1229, 1300, 1321, 1357, 1365, 1371, 1371]
```

2026-12-04 888 → 2027-01-02 1,371（+483）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `d19a8deb6508` · [字段定义](../../DATASET.md)*
