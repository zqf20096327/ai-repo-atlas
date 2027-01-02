# jeremylongshore/cad-ai-agent

⭐ 70 · Python · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/jeremylongshore/cad-ai-agent) · 个人维护

**面向 AEC 专业人员的 DXF/PDF 图纸自然语言分析与编辑平台**

面向 AEC（建筑/工程/施工）专业人员的图纸处理平台：上传 DXF 或矢量 PDF（DWG 需另装 ODA File Converter），用自然语言描述需求，平台对意图做双轴分类后选择处理管线，输出结构化编辑操作、合规筛查（ADA/IBC 2021/住宅规范）、工程量提取、图纸体检报告、RFI 生成与摘要。LLM 规划器只返回结构化操作，不接触原始 DXF 数据；支持受保护图层、另存工作流、无 API key 的 Mock 模式，以及可插拔的 LLM provider。提供 Windows/Linux 桌面安装包、Python wheel CLI 与 Docker Compose 网页版。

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

- 自然语言驱动 13 种 DXF 编辑操作，LLM 仅返回结构化操作、不接触原始文件
- 内置 ADA、IBC 2021 与住宅规范合规筛查及整改建议
- 自动工程量提取（数量/长度/面积）、区域检测、RFI 生成与图纸摘要
- 尺寸标注依赖核查与回执验证，支持版本对比与受保护图层

## 适用场景

- 对 DXF 图纸做 ADA/IBC 合规筛查并获取整改建议
- 用自然语言提出编辑请求并逐项审核后应用
- 从图纸自动提取工程量清单
- 对比两个版本的 DXF 并审核应用已批准的修改

## 场景标签

 · 领域:AEC/工程设计与图纸处理

## 证据(README 行号)

> L9: Upload a DXF or vector PDF—or a DWG when the optional ODA File Converter is installed—describe what you need in plai
> L39: **cad-dxf-agent** is a multi-capability platform that handles DXF drawings through natural language. Describe what 
> L58: - **Safe edits** — The LLM planner returns structured operations only. It never touches raw DXF data.

## 星数曲线

```mermaid
xychart-beta
    title "jeremylongshore/cad-ai-agent 星数(近 9 点)"
    x-axis ["2026-12-04", "2026-12-12", "2026-12-15", "2026-12-20", "2026-12-22", "2026-12-26", "2026-12-27", "2026-12-28", "2027-01-02"]
    y-axis "stars" 60 --> 71
    line [61, 62, 63, 64, 65, 66, 68, 70, 70]
```

2026-12-04 61 → 2027-01-02 70（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `917b9983d389` · [字段定义](../../DATASET.md)*
