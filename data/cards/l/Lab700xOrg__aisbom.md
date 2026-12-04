# Lab700xOrg/aisbom

⭐ 84 · Python · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/Lab700xOrg/aisbom) · [官网](https://www.aisbom.io/) · 个人维护

**给 ML 模型文件做静态安全扫描并生成 AI-BOM 的 CLI**

AIsbom 是 Python CLI 安全扫描器：对 Pickle 字节码、Keras Lambda 层、GGUF Jinja 聊天模板、ONNX 图与 SafeTensors 头做纯静态分析，检测可执行载荷与限制性许可证，全程不加载模型、不执行载荷。输出 CycloneDX v1.7（可降级）与 SPDX 2.3/3.0 格式的 AI-BOM，含 SHA256 哈希与许可证数据，定位为 EU AI Act、CRA、FDA §524B 的证据材料。支持 hf:// 远程头部扫描、HF_TOKEN 私有模型认证、扫描间 diff 漂移检测与退出码 CI 门禁，另有 GitHub Action 与浏览器端查看器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯静态分析：反汇编 Pickle 字节码、检查 Keras Lambda 层与 GGUF 模板，不加载模型不执行载荷
- 生成 CycloneDX/SPDX 格式 AI-BOM，含 SHA256 与许可证，可作 EU AI Act/CRA/FDA §524B 证据
- hf:// 扫描用 HTTP Range 只读头部，零磁盘占用，支持 HF_TOKEN 私有模型
- diff 命令检测风险升级与哈希漂移，退出码适配 CI

## 适用场景

- 加载 Hugging Face 模型前扫描是否存在 pickle 炸弹或 RCE 载荷
- 为合规审计生成 CycloneDX/SPDX 的 AI-BOM 文档
- 在 CI 中对模型文件做安全门禁与版本间漂移检测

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
    x-axis ["2026-11-01", "2026-11-16", "2026-12-04"]
    y-axis "stars" 82 --> 85
    line [83, 84, 84]
```

2026-11-01 83 → 2026-12-04 84（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `d7babac8bbad` · [字段定义](../../DATASET.md)*
