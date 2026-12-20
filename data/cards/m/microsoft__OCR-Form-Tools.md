# microsoft/OCR-Form-Tools

⭐ 540 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/microsoft/OCR-Form-Tools) · 组织维护

**为 Azure Form Recognizer 提供表单标注、训练与分析的标注工具**

Form OCR Test Toolset（FOTT）中的开源标注工具，为 Microsoft Azure Form Recognizer 与 OCR 服务配套使用。以 React + Redux + TypeScript 构建的 Web 应用，也可作为桌面应用运行。核心流程：对 PDF/JPEG/TIFF 表单运行 OCR 并标注文本元素，通过 Form Recognizer 服务用标注数据训练自定义模型，再对单个表单进行预测/分析以提取键值对。仅支持 Azure Blob 存储作为数据源与标签导出目标；MAIN 分支为预览版，非最稳定版本，另有 GA 版本单独发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 对 PDF/JPEG/TIFF 表单运行 OCR 并绘制文本元素边界框进行标注
- 通过 Form Recognizer 用标注数据训练自定义模型并查看逐标签准确率
- 对未参与训练的表单做预测/分析并输出键值与置信度
- 支持多个已训练模型合并（Compose）为一个模型

## 适用场景

- 为同类型的表单文档标注键值对以训练提取模型
- 用训练好的模型对单个表单做键值预测分析
- 将标注项目通过安全令牌保存并在其他浏览器恢复

## 场景标签

`OCR` `文档解析` `模型训练` · 领域:知识与检索

## 证据(README 行号)

> L9: An open source labeling tool for Form Recognizer, part of the Form OCR Test Toolset (FOTT).
> L23: * **Label** forms in PDF, JPEG or TIFF formats.
> L24: * **Train** model with labeled data through Form Recognizer
> L25: * **Predict/Analyze** a single form with the trained model, to extract key-value predictions/analyses for the form.

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/OCR-Form-Tools 星数(近 2 点)"
    x-axis ["2026-12-18", "2026-12-20"]
    y-axis "stars" 539 --> 541
    line [540, 540]
```

2026-12-18 540 → 2026-12-20 540（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `6ba29bdacfd1` · [字段定义](../../DATASET.md)*
