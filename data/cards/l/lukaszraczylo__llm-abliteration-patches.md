# lukaszraczylo/llm-abliteration-patches

⭐ 6 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/lukaszraczylo/llm-abliteration-patches) · 个人维护

**为 LLM 推理引擎提供运行时 abliteration 补丁的仓库**

为 vLLM、TensorFold 等推理引擎提供补丁，在推理运行时从残差流中移除拒答方向；原始模型权重不变，改动保存在 18-66 KB 的小型编辑文件中，可通过环境变量关闭或调整强度。仓库按 模型/GPU/引擎 组织补丁目录，含 Qwen、GLM、DeepSeek、Inkling 等模型的部署清单（含 In service / Parked 状态）与编辑文件的二进制格式说明。背景与方法以 ITNEXT 文章形式提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 运行时移除拒答方向的 abliteration 补丁，原始权重不变
- 编辑文件 18-66 KB，通过环境变量开关与调强
- 补丁按 模型/GPU/引擎 目录组织，含部署状态清单
- 编辑文件格式跨引擎通用（TensorFold 与 vLLM 插件）

## 适用场景

- 在自建 vLLM 推理服务中启用运行时 abliteration
- 无需下载重新训练的 abliterated 模型权重
- 在特定 GPU 环境下按部署清单应用对应补丁

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L3: Patches that add runtime abliteration to LLM inference engines. The engine
> L31: Three vLLM directories (Qwen3.8-27B, Qwen4-35B-A3B and GLM-5.3-Flash) hold

## 星数曲线

```mermaid
xychart-beta
    title "lukaszraczylo/llm-abliteration-patches 星数(近 5 点)"
    x-axis ["2026-12-14", "2026-12-15", "2026-12-16", "2026-12-21", "2026-12-25"]
    y-axis "stars" 2 --> 7
    line [3, 4, 5, 6, 6]
```

2026-12-14 3 → 2026-12-25 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 high · 依据 README sha `31be205257d1` · [字段定义](../../DATASET.md)*
