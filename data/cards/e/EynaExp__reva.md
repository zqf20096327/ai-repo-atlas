# EynaExp/reva

⭐ 191 · JavaScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/EynaExp/reva) · [官网](https://github.com/EynaExp/reva#readme) · 个人维护

**自托管逆向工程工作台：AI 分析师驱动沙箱内二进制分析**

自托管的逆向工程工作台：上传二进制、固件、包、脚本或压缩包后，为每个会话创建默认无网络、无宿主挂载的独立 Docker 沙箱，由 AI 模型调用 REA MCP 工具链执行反编译、反汇编、函数映射、交叉引用、字符串搜索、加密检查、SBOM、脱壳与仿真，并将证据与发现保存在同一工作区，支持映射到 MITRE ATT&CK 并导出 JSON/Markdown/SARIF。通过安装脚本以 Docker Compose 部署，管理员面板可配置用户、模型策略、AI provider 与 MCP 服务器；未配置 AI provider 时仍可运行本地 REA 分析与确定性工具路由。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每会话独立 Docker 沙箱，默认无网络、无宿主挂载
- REA MCP 工具链覆盖反编译、反汇编、xrefs、crypto、SBOM、脱壳与仿真
- 覆盖 ELF/PE/Mach-O/APK/WASM/固件等多平台格式自动识别
- 发现可映射 MITRE ATT&CK 并导出 JSON/Markdown/SARIF

## 适用场景

- 在隔离沙箱中安全分析可疑二进制与固件
- 让 AI 分析师多步调查并给出带证据引用的发现
- 为二进制生成 SBOM 并检查保护与漏洞
- 在 CTF 场景中扩展 web/crypto/Windows/Android 镜像

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L6:  A self-hosted reverse engineering workbench with an AI analyst, a per-file Docker sandbox and the REA MCP toolchain
> L105: Add an AI provider under **Admin panel → AI models** to enable the conversational analyst. Without one, REVA still
> L27: - **Let an AI analyst do the work.** Tool calling, multi-step investigation, goal checking, evidence citations and 

## 星数曲线

```mermaid
xychart-beta
    title "EynaExp/reva 星数(近 4 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 32 --> 205
    line [46, 72, 191, 191]
```

2026-12-26 46 → 2026-12-29 191（+145）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `8eff5a160774` · [字段定义](../../DATASET.md)*
