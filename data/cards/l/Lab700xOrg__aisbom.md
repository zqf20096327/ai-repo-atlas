# Lab700xOrg/aisbom

⭐ 86 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/Lab700xOrg/aisbom) · [官网](https://www.aisbom.io/) · 个人维护

**给开发者静态扫描 ML 模型文件并生成 AI-BOM 的安全工具**

对 ML 模型文件做纯静态分析的命令行扫描器：反汇编 Pickle 字节码、检查 Keras Lambda 层、读取 GGUF 模板的 Jinja 沙箱逃逸、遍历 ONNX 图与 SafeTensors 头部，检测 RCE 载荷与许可风险；全程不加载模型、不执行载荷。支持目录/单文件/hf:// 仓库/HTTPS URL 目标，通过 HTTP Range 只读头部；输出 CycloneDX v1.7 与 SPDX（2.3/3.0 AI Profile）格式 SBOM，含 SHA256 哈希、许可与模型卡块，作为 EU AI Act、CRA、FDA §524B 的证据材料。另有 GitHub Action 与纯客户端 SBOM 查看器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 纯静态分析：不加载模型、不执行/渲染/反序列化任何载荷
- 覆盖 Pickle/joblib/dill/NumPy/Keras/GGUF/ONNX/SafeTensors 等 10 类格式
- 生成 CycloneDX/SPDX AIBOM，含 hf 模型卡块与稳定 bom-ref
- hf:// 扫描仅用 HTTP Range 读头部，无需下载权重；支持 HF_TOKEN 访问私有模型

## 适用场景

- 在加载模型文件前静态检测其中的恶意载荷与许可风险
- 为合规审计生成 CycloneDX/SPDX 格式的 AI-BOM 证据
- 在 CI 中以退出码门禁扫描 Hugging Face 模型仓库
- 离线/气隙环境下用独立二进制审计模型文件

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L10: **Detect malware and license risks hidden inside ML model files — statically, before you load them.**
> L12: AIsbom disassembles Pickle bytecode, inspects Keras configs for code-executing `Lambda` layers, reads GGUF chat tem
> L50: A compliant `sbom.json` (CycloneDX v1.7 / ECMA-424) including SHA256 hashes and license data is generated in your w

## 星数曲线

```mermaid
xychart-beta
    title "Lab700xOrg/aisbom 星数(近 5 点)"
    x-axis ["2026-11-14", "2026-11-16", "2026-12-06", "2026-12-12", "2026-12-13"]
    y-axis "stars" 82 --> 87
    line [83, 84, 85, 86, 86]
```

2026-11-14 83 → 2026-12-13 86（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `7a051743253c` · [字段定义](../../DATASET.md)*
