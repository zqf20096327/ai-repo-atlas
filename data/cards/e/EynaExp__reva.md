# EynaExp/reva

⭐ 240 · JavaScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/EynaExp/reva) · [官网](https://github.com/EynaExp/reva#readme) · 组织维护

**自托管逆向工程工作台：AI 分析师驱动真实工具分析二进制**

自托管的逆向工程工作台，用户上传二进制、固件、包、脚本或归档后，文件进入无网络、默认不挂载主机的 Docker 沙箱，AI 模型通过 MCP 工具链调用反编译、反汇编、交叉引用、字符串、加密检测、SBOM、脱壳与模拟等真实工具，产出带证据引用的发现并可映射到 MITRE ATT&CK、导出 JSON/Markdown/SARIF。每会话独立沙箱与 MCP 容器；不配置 AI 提供商时仍可运行本地 REA 分析与确定性工具路由。安装途径包括 install.sh 脚本、.deb 包、tarball 与 Windows 客户端 zip。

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

- 每会话独立 Docker 沙箱，默认无网络、无主机挂载
- REA MCP 工具链覆盖反编译、xrefs、加密检测、SBOM、脱壳与模拟
- 支持 ELF/PE/Mach-O/APK/WASM/固件/GGUF 等多格式自动识别
- 发现可映射 MITRE ATT&CK 并导出 JSON/Markdown/SARIF

## 适用场景

- 在隔离沙箱中安全分析可疑二进制或固件
- 用 AI 驱动 Ghidra/radare2 类工具完成多步逆向调查
- 对 APK、Electron 应用或固件镜像做格式化检查
- 把逆向发现整理成 MITRE ATT&CK 映射报告

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L6:  A self-hosted reverse engineering workbench with an AI analyst, a per-file Docker sandbox and the REA MCP toolchain
> L27: - **Let an AI analyst do the work.** Tool calling, multi-step investigation, live reasoning and tool activity in th

## 星数曲线

```mermaid
xychart-beta
    title "EynaExp/reva 星数(近 6 点)"
    x-axis ["2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 27 --> 259
    line [46, 72, 191, 234, 238, 240]
```

2026-12-26 46 → 2027-01-01 240（+194）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `bc494a5dc3ab` · [字段定义](../../DATASET.md)*
