# Aathi-27/multimodal-document-tampering-detection

⭐ 32 · Python · MIT-0 · 推送 2026-12-17 · [GitHub](https://github.com/Aathi-27/multimodal-document-tampering-detection) · 个人维护

**面向银行文档欺诈检测：CV+OCR 六信号融合与 PDF 结构分析工具**

面向银行文档欺诈检测的本地工具：一条确定性 PDF 结构分析通道（解析修订、残留文本、字体、日期不一致、签名后对象，仅用标准库、不依赖模型），一条 6 信号 CV+OCR 融合管线（ELA、Grad-CAM、MC Dropout、OCR 空间 IoU、补丁热图，另含 copy-move 第七信号），输出分级风险评分。通过 Streamlit 应用与 FastAPI 后端本地运行，附 React 仪表盘与 HTML/JSON 报告。限制：结构通道无法检测打印重建的 PDF 与无文本层扫描件，签名仅按字节范围报告。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT-0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PDF 结构确定性分析：14 类命名 finding，仅标准库解析原始字节
- 6 信号 CV+OCR 融合管线，批量推理与并行执行
- FastAPI 后端、Streamlit 应用与 React 仪表盘三种交付形态
- TFLite INT8/FP16 与 ONNX 导出的模型优化脚本

## 适用场景

- 检测工资单、银行流水等文档图像是否被篡改
- 审计 PDF 在签发后是否被编辑（如金额改写、签名后追加对象）
- 本地部署文档欺诈检测 API 并接入邮件/Slack 告警

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: Real-time bank document fraud detection using an **optimized 6-signal CV+OCR fusion pipeline** with parallel executi
> L42: `pdf_structure.py` reads a PDF as bytes and reports what the file's own structure says about editing.

## 星数曲线

```mermaid
xychart-beta
    title "Aathi-27/multimodal-document-tampering-detection 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 31 --> 33
    line [32, 32]
```

2026-11-20 32 → 2026-12-19 32（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f7826a0072e9` · [字段定义](../../DATASET.md)*
