# EynaExp/reva

⭐ 240 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/EynaExp/reva) · [官网](https://github.com/EynaExp/reva#readme) · 组织维护

**自托管逆向工程工作台：AI 分析师驱动工具解析二进制与固件**

自托管的逆向工程工作台：上传二进制、固件、APK、脚本或压缩包后，系统在无网络、无宿主挂载的独立 Docker 沙箱中运行 REA MCP 工具链，由 AI 模型调用工具完成反编译、反汇编、交叉引用、字符串搜索、加密检查、漏洞发现等任务，并把证据与发现保存在同一工作区，可导出 JSON/Markdown/SARIF 并映射 MITRE ATT&CK。安装需 Docker Compose v2.17+ 与 Bash，提供安装脚本、.deb、tarball 与 Windows 客户端包；不配置 AI 提供商时仍可运行本地 REA 分析与确定性工具路由。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每会话独立 Docker 沙箱，默认无网络、无宿主挂载
- REA MCP 工具链覆盖反编译、反汇编、xrefs、加密检查、SBOM、模拟与脱壳
- 覆盖 ELF/PE/Mach-O/APK/WASM/固件/GGUF 等多平台格式的自动检查
- 发现可映射 MITRE ATT&CK 并导出 JSON/Markdown/SARIF

## 适用场景

- 在隔离沙箱中安全分析不明二进制或固件样本
- 让 AI 分析师多步骤调查函数调用关系与漏洞
- 给漏洞发现建立证据链并导出 SARIF 报告
- 团队自托管部署统一的逆向分析工作台

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L6:  A self-hosted reverse engineering workbench with an AI analyst, a per-file Docker sandbox and the REA MCP toolchain
> L10: Upload a binary, firmware, package, script or archive. REVA opens it in an isolated sandbox, runs real reverse-engi
> L27: - **Let an AI analyst do the work.** Tool calling, multi-step investigation, live reasoning and tool activity in th

## 星数曲线

```mermaid
xychart-beta
    title "EynaExp/reva 星数(近 7 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 27 --> 259
    line [46, 72, 191, 234, 238, 240, 240]
```

2026-12-26 46 → 2027-01-02 240（+194）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `e0257bb94528` · [字段定义](../../DATASET.md)*
