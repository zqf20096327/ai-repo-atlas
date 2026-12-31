# nicremo/gguf-check

⭐ 18 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/nicremo/gguf-check) · 个人维护

**扫描本地 LLM 模型文件以发现隐藏恶意内容的只读工具**

静态扫描本地模型文件（GGUF、Safetensors、ONNX、Pickle、HDF5 等）以查找警告迹象，检查元数据、张量布局、聊天模板、runner 清单及宿主机残留痕迹。以只读方式运行，不加载模型、不执行模板，本地扫描不发起网络请求（仅 --hf 主动拉取远端仓库数据）。提供交互式 TUI 与 CLI 三种扫描强度（quick/standard/deep），输出 JSON 报告并定义退出码语义。需要 Python 3.8+，仅用标准库；README 自述为实验性，OK 结果不代表模型安全。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 支持 GGUF v2/v3、Safetensors、ONNX、Pickle、Keras/HDF5 等格式的静态检查
- 自动发现 Ollama、LM Studio、Hugging Face、llama.cpp 等运行器的模型目录
- 只读且离线：不加载模型、不评估模板、本地扫描无网络请求
- 提供 --strict JSON 输出、自检（CLI 20 项检查）与德英双语 TUI

## 适用场景

- 下载陌生 GGUF 模型后先做静态检查再使用
- 审计本机多个 LLM 运行器目录中的模型文件
- 在自动化流水线中用 --strict JSON 对扫描结果判定

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: > **Experimental** static scanner for local model files on macOS, Linux and Windows. An OK result means the selected
> L56: - **GGUF v2/v3** checks metadata, tensor dimensions and offsets, padding, gaps, appended data, chat templates, sele
> L64: The scanner opens inputs read-only. It never loads a model, evaluates a template or runs files from an archive. Exp

## 星数曲线

```mermaid
xychart-beta
    title "nicremo/gguf-check 星数(近 10 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-09", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-28", "2026-12-31"]
    y-axis "stars" 3 --> 19
    line [4, 6, 8, 9, 11, 13, 16, 17, 18, 18]
```

2026-12-03 4 → 2026-12-31 18（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `3c20e8f8e39a` · [字段定义](../../DATASET.md)*
