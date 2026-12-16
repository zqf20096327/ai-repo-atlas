# wizrads/MouseSeg

⭐ 4 · Python · NOASSERTION · 推送 2026-11-30 · [GitHub](https://github.com/wizrads/MouseSeg) · [官网](https://mouseseg.joeyschulz.com) · 个人维护

**小鼠 CT 器官与皮下肿瘤 3D 分割命令行工具，CPU 十秒内完成**

面向临床前小动物影像的开源 Python 命令行工具，对小鼠 micro-CT 与锥束 CT 执行 10 个危及器官、皮下肿瘤及去托架全身掩膜的 3D 分割。推理仅需 numpy/scipy/nibabel/onnxruntime，无需 GPU 与 PyTorch，模型权重不足 1 MB；另附零安装的 WebAssembly 浏览器应用。支持在自有扫描仪数据上微调或从头训练 3D U-Net 并导出 ONNX。许可证为 CC BY-NC 4.0，仅限学术与非商业研究使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CPU 推理 10 器官+肿瘤+全身掩膜，<10 秒，无需 GPU 与 PyTorch
- 统一模型 0.96 MB、肿瘤专用模型 0.94 MB 的 INT8 权重内置
- 自动 CT 预处理：RAS 定向、-400 HU 截断空气恢复、0.20 mm 各向同性重采样
- 支持 3–20 例标注数据微调或从头训练，导出带预处理元数据的 .onnx

## 适用场景

- 临床前放疗计划中的小鼠危及器官自动勾画
- 放射性药物剂量学中的器官体积与 HU 统计输出
- 在小鼠肿瘤生长监测影像中批量分割皮下肿瘤
- 用自己的 micro-CT/CBCT 扫描仪数据微调分割模型

## 场景标签

`目标检测` `微调` · 领域:感知与多模态

## 证据(README 行号)

> L3: Open-source 3D murine micro-CT and cone-beam CT (CBCT) segmentation of 10 organs at risk (OARs), subcutaneous xenogr
> L15: - **Zero GPU and zero PyTorch required for inference** (`numpy`, `scipy`, `nibabel`, `onnxruntime` only).

## 星数曲线

```mermaid
xychart-beta
    title "wizrads/MouseSeg 星数(近 3 点)"
    x-axis ["2026-12-13", "2026-12-14", "2026-12-16"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-13 3 → 2026-12-16 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `1348f933d057` · [字段定义](../../DATASET.md)*
