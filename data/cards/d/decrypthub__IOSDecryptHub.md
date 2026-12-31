# decrypthub/IOSDecryptHub

⭐ 170 · C++ · MIT · 推送 2026-12-30 · [GitHub](https://github.com/decrypthub/IOSDecryptHub) · [官网](https://ios.decrypthub.com/) · 组织维护 · 中文 README

**面向 AI Agent 的 iOS 越狱运行时分析平台**

iOS 越狱环境下的运行时分析工具：手机端装 .deb 整包并勾选目标 App，电脑端装 idh CLI，通过 USB 或局域网连接后可用 MCP 接入 Claude Code、Codex、Cursor 等 AI 客户端，分析 App 的加解密、网络请求、Keychain、文件行为与二进制逻辑。提供动态 Hook、QBDI 指令轨迹、FairPlay 脱壳、内存读取与反汇编，按 App 隔离注入，改状态操作需显式确认，仅限授权设备使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- idh mcp 暴露 21 个稳定工具，底层覆盖 99 项能力，内置 7 套分析技能
- 无需代理或证书，运行时记录加解密、网络、Keychain 行为并关联调用栈
- 支持 hook_import/hook_method/hook_inline 与 QBDI 指令轨迹、FairPlay 脱壳
- 按 App 隔离注入，未勾选应用不受影响

## 适用场景

- 分析已授权 iOS App 的加密算法与网络签名逻辑
- 排查 App 的 Keychain 与文件读写行为并获取调用栈证据
- 导出 QBDI/VMP 轨迹到电脑做离线指令级分析

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L11: 面向 **AI Agent** 的 iOS 越狱运行时分析工具。手机端装一个 `.deb` 整包，电脑端装 `idh`，就能直接让 Claude Code、Codex 或 Cursor 分析 App 的加解密、网络、文件、调用栈和
> L18: - **专为 AI 设计**：`idh mcp` 暴露 **21 个稳定工具**（12 个设备/轨迹/技能工具 + 9 个共享 PC 侧 VMP 静态/反汇编/Unicorn 仿真/Oracle 验真 `vmp_*` 工具；底层覆
> L66: idh status --json                                   # 查看连接与在线进程

## 星数曲线

```mermaid
xychart-beta
    title "decrypthub/IOSDecryptHub 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-31"]
    y-axis "stars" 136 --> 173
    line [139, 170]
```

2026-12-28 139 → 2026-12-31 170（+31）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `17db5bec15e0` · [字段定义](../../DATASET.md)*
