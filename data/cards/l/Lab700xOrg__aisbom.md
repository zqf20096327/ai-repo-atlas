# Lab700xOrg/aisbom

⭐ 84 · Python · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/Lab700xOrg/aisbom) · [官网](https://www.aisbom.io/) · 组织维护

**静态扫描 ML 模型文件的恶意载荷并生成 AI-BOM 的安全工具**

面向 AI 供应链安全的命令行扫描器：纯静态反汇编 Pickle 字节码、检查 Keras Lambda 层、解析 GGUF 模板与 ONNX 图，检测 RCE 类载荷与许可风险，全程不加载模型、不执行载荷。扫描输出风险表与 CycloneDX/SPDX 格式的 AIBOM，含 SHA256 哈希与模型卡信息。支持 hf:// 远程扫描（HTTP Range 只读头部）、CI 退出码门禁、私有模型 token 认证与扫描 diff。提供 pipx/pip 安装与免依赖独立二进制。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 反汇编 Pickle 字节码检测危险全局与间接执行 gadget
- 生成 CycloneDX v1.7/SPDX 2.3/3.0（含 AI Profile）合规 AIBOM
- HTTP Range 远程扫描 Hugging Face 模型头部，零磁盘占用
- aisbom diff 检测两次扫描间的风险漂移与哈希完整性

## 适用场景

- 加载模型文件前静态排查 pickle 炸弹与 Keras Lambda RCE
- CI 流水线中按退出码拦截含 CRITICAL 风险的模型资产
- 为 EU AI Act / CRA 合规准备 CycloneDX/SPDX AIBOM 证据
- 审计离线/气隙系统中的模型文件供应链风险

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L10: **Detect malware and license risks hidden inside ML model files — statically, before you load them.**
> L12: AIsbom disassembles Pickle bytecode, inspects Keras configs for code-executing `Lambda` layers, reads GGUF chat tem
> L50: A compliant `sbom.json` (CycloneDX v1.7 / ECMA-424) including SHA256 hashes and license data is generated in your w

## 星数曲线

```mermaid
xychart-beta
    title "Lab700xOrg/aisbom 星数(近 3 点)"
    x-axis ["2026-10-27", "2026-11-16", "2026-11-30"]
    y-axis "stars" 82 --> 85
    line [83, 84, 84]
```

2026-10-27 83 → 2026-11-30 84（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `1d2c787d0e06` · [字段定义](../../DATASET.md)*
