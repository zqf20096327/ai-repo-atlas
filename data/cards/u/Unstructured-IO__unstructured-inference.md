# Unstructured-IO/unstructured-inference

⭐ 212 · Python · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/Unstructured-IO/unstructured-inference) · 组织维护

**为开发者提供文档版面解析模型的推理代码库**

unstructured-inference 是 Unstructured 的版面解析模型托管推理代码库，作为 unstructured 包分区功能的一部分通过 API 调用。流程为：用检测模型定位页面文本元素，再经直接提取、OCR 及可选表格推理模型抽取内容。内置 Detectron2 与 YOLOX 等检测模型，可用关键字构造开箱模型，也可通过实现 UnstructuredObjectDetectionModel 接口封装自定义模型。要求 Python >=3.11,<3.15；layoutparser 模型 zoo 所需的 Detectron2 需单独从源码安装，且 Windows 非官方支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 Detectron2 与 YOLOX 等版面检测模型的推理管线
- 检测+OCR+可选表格推理的文档元素抽取流程
- 支持通过 UnstructuredObjectDetectionModel 封装任意自定义检测模型
- DocumentLayout.from_file 读取 PDF 并输出元素，元素可转为 dict

## 适用场景

- 对 PDF 文档做版面元素检测与文本抽取
- 为 unstructured 分区流程提供模型推理后端
- 接入自己的检测模型处理文档版面

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L8: The `unstructured-inference` repo contains hosted model inference code for layout parsing models.
> L70: The inference pipeline operates by finding text elements in a document page using a detection model, then extractin
> L72: We offer several detection models including Detectron2 and YOLOX.

## 星数曲线

```mermaid
xychart-beta
    title "Unstructured-IO/unstructured-inference 星数(近 5 点)"
    x-axis ["2026-11-11", "2026-11-12", "2026-12-02", "2026-12-03", "2026-12-10"]
    y-axis "stars" 209 --> 213
    line [210, 211, 210, 212, 212]
```

2026-11-11 210 → 2026-12-10 212（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `4fb731c9bca2` · [字段定义](../../DATASET.md)*
