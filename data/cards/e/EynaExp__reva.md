# EynaExp/reva

⭐ 46 · JavaScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/EynaExp/reva) · [官网](https://github.com/EynaExp/reva#readme) · 组织维护

**自托管逆向工程工作台：AI 分析师驱动工具分析二进制**

REVA 是自托管的逆向工程工作台：上传二进制、固件、脚本或压缩包后，在隔离的 Docker 沙箱中运行真实逆向工具，由 AI 模型通过 MCP 工具链驱动反编译、反汇编、交叉引用、字符串搜索、加密检查、漏洞发现等操作，并在工作区保留证据与结论。支持 ELF/PE/Mach-O/APK/WASM/固件等多平台格式，结论可映射 MITRE ATT&CK 并导出 JSON/Markdown/SARIF。未配置 AI provider 时仍可运行本地 REA 分析。安装需 Docker Compose v2.17+ 与 Bash。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每会话独立 Docker 沙箱，默认无网络、无宿主挂载
- REA MCP 工具链覆盖反编译、反汇编、xrefs、SBOM、脱壳与模拟执行
- 支持 ELF/PE/Mach-O/APK/WASM/固件等多平台格式自动识别
- 结论映射 MITRE ATT&CK，导出 JSON/Markdown/SARIF

## 适用场景

- 在隔离沙箱中安全分析可疑二进制与固件
- 让 AI 分析师代为执行逆向工具并保留证据链
- 将分析结论映射到 MITRE ATT&CK 并导出报告
- CTF 场景下的 web/crypto/逆向题目分析

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L6:  A self-hosted reverse engineering workbench with an AI analyst, a per-file Docker sandbox and the REA MCP toolchain
> L10: Upload a binary, firmware, package, script or archive. REVA opens it in an isolated sandbox, runs real reverse-engi
> L27: - **Let an AI analyst do the work.** Tool calling, multi-step investigation, goal checking, evidence citations and 


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `6b30ba08c008` · [字段定义](../../DATASET.md)*
