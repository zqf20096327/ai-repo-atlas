# bethington/ghidra-mcp

⭐ 6,623 · Java · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/bethington/ghidra-mcp) · 个人维护

**给逆向工程师提供连接 Ghidra 与 AI 客户端的 MCP 服务器**

将 Ghidra 逆向工程能力以 MCP 协议暴露给 AI 客户端的服务器，含 Ghidra 扩展（HTTP 服务）与 Python bridge 两个组件，共 229 个工具：反编译、调用图、P-code 仿真、调试器集成、重命名/类型/注释写入、批量操作、跨版本文档传播与 Ghidra Server 协作。写入以事务方式运行，命名规范在工具层自动修正、警告或拒绝，工具按需懒加载。需 Ghidra 12.2 与 Java 25，bridge 须通过 uv 安装，无原生 MCP 服务器（#114 计划中）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 229 个 MCP 工具，含完整写权限、P-code 仿真与实时调试器集成
- 写入事务化与批量操作，命名规范由工具层自动修正/警告/拒绝
- SHA-256 函数哈希匹配实现跨二进制版本文档传播
- 支持 GUI、headless 与 Docker 部署，适配 CI 场景

## 适用场景

- 让 AI 客户端读写 Ghidra 中的函数命名、类型与注释
- 在 Docker/CI 中无 GUI 批量分析二进制
- 多个二进制版本间传播已有的逆向分析成果
- 团队通过共享 Ghidra Server 协同分析

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L26: A production-ready Model Context Protocol (MCP) server that bridges Ghidra's powerful reverse engineering capabilit
> L34: > **You need both.** The extension serves HTTP from inside Ghidra; the bridge is
> L139: - **Full MCP Compatibility** — Complete implementation of Model Context Protocol

## 星数曲线

```mermaid
xychart-beta
    title "bethington/ghidra-mcp 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 6404 --> 6628
    line [6422, 6434, 6445, 6449, 6460, 6472, 6480, 6487, 6495, 6498, 6500, 6501, 6514, 6521, 6529, 6535, 6541, 6550, 6563, 6568, 6571, 6575, 6586, 6595, 6602, 6610, 6610]
```

2026-12-04 6,422 → 2027-01-02 6,610（+188）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `e1bef42ec854` · [字段定义](../../DATASET.md)*
