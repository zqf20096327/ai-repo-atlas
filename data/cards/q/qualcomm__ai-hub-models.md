# qualcomm/ai-hub-models

⭐ 1,301 · Python · BSD-3-Clause · 推送 2026-12-31 · [GitHub](https://github.com/qualcomm/ai-hub-models) · [官网](https://aihub.qualcomm.com/models) · 组织维护

**面向高通设备部署的优化机器学习模型集合**

Qualcomm AI Hub Models 是一个针对 Qualcomm 设备做部署优化（延迟、内存等）的机器学习模型集合，覆盖生成式 AI 与计算机视觉等类别。提供 Python CLI 浏览模型目录、查看性能与评估数据、下载可部署资产；通过 AI Hub Workbench 完成量化、编译、云端真机 profile 与评估；本地可经 PyTorch CPU/GPU 运行端到端 demo。部署依赖 Qualcomm 账号与 API token，目标运行时包括 AI Engine Direct、LiteRT、ONNX。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 CLI 浏览目录、查看性能/评估结果并下载可部署资产（tflite 等）
- 通过 AI Hub Workbench 在云端 Qualcomm 真机上量化、编译、profile 与评估
- 每个模型带 Python 端到端 demo（预处理/推理/后处理），本地 PyTorch CPU/GPU 可运行
- 声明支持的芯片组包括 Snapdragon 8/X 系列、汽车与 IoT 平台

## 适用场景

- 为 Snapdragon 手机/PC 选取并下载优化好的模型部署
- 在云端真机上 profile 模型的延迟与内存表现
- 量化导出 LiteRT/ONNX 格式模型并做真机评估

## 场景标签

`推理引擎` `模型量化` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L8: The Qualcomm® AI Hub Models are a collection of
> L9: state-of-the-art machine learning models optimized for deployment on Qualcomm® devices.
> L88: 1. If applicable, **Quantize** the model (see: Quantization on AI Hub Workbench)
> L131: 2. Run **model inference** either locally via PyTorch-CPU, or on a cloud-hosted Qualcomm® device.

## 星数曲线

```mermaid
xychart-beta
    title "qualcomm/ai-hub-models 星数(近 17 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-24", "2026-12-25", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 1276 --> 1303
    line [1278, 1280, 1282, 1283, 1284, 1285, 1286, 1288, 1289, 1291, 1292, 1296, 1297, 1298, 1299, 1301, 1301]
```

2026-12-02 1,278 → 2027-01-01 1,301（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `2a5baf181ea3` · [字段定义](../../DATASET.md)*
