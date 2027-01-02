# decrypthub/IOSDecryptHub

⭐ 175 · C++ · MIT · 推送 2027-01-01 · [GitHub](https://github.com/decrypthub/IOSDecryptHub) · [官网](https://ios.decrypthub.com/) · 组织维护 · 中文 README

**面向 AI Agent 的 iOS 越狱运行时分析平台**

由两部分组成：手机端（iOS 15+ 越狱）通过 Sileo/Zebra 源安装 `.deb` 整包，按 App 勾选注入并重启生效；电脑端安装 `idh` CLI（Python 3.10+），通过 USB 或局域网连接设备。功能包括记录加解密、网络、Keychain 与文件行为并关联调用栈，hook_import/hook_method/hook_inline 动态 Hook，QBDI 指令轨迹追踪，内存读取、符号化、反汇编与 FairPlay 脱壳。通过 `idh mcp` 暴露 24 个 MCP 工具与 7 套内置分析技能，供 Claude Code、Codex、Cursor 等 AI 客户端以自然语言驱动分析。仅限授权设备使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- `idh mcp` 暴露 24 个稳定工具，底层覆盖 101 项运行时能力
- 运行时记录加解密、网络、Keychain 与文件行为并关联调用栈
- QBDI 指令轨迹追踪与离线 VMP 轨迹分析，含 FairPlay 脱壳
- 按 App 隔离注入，未勾选应用不受影响

## 适用场景

- 分析目标 App 的加解密算法与请求签名逻辑并生成可复算的验证脚本
- 对越狱设备上的 App 做 Keychain、文件与网络行为取证
- 追踪指令级轨迹以分析混淆/VMP 保护的二进制逻辑

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L11: 面向 **AI Agent** 的 iOS 越狱运行时分析工具。手机端装一个 `.deb` 整包，电脑端装 `idh`，就能直接让 Claude Code、Codex 或 Cursor 分析 App 的加解密、网络、文件、调用栈和
> L18: - **专为 AI 设计**：`idh mcp` 暴露 **24 个稳定工具**（15 个设备/拉取/轨迹/技能工具 + 9 个共享 PC 侧 VMP 静态/反汇编/Unicorn 仿真/Oracle 验真 `vmp_*` 工具；

## 星数曲线

```mermaid
xychart-beta
    title "decrypthub/IOSDecryptHub 星数(近 4 点)"
    x-axis ["2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 136 --> 175
    line [139, 170, 172, 172]
```

2026-12-28 139 → 2027-01-02 172（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `a6cd84594dbe` · [字段定义](../../DATASET.md)*
