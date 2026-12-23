# jeremylongshore/cad-ai-agent

⭐ 65 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/jeremylongshore/cad-ai-agent) · 个人维护

**给 AEC 从业者用自然语言分析并安全编辑 DXF/矢量 PDF 图纸**

面向建筑、工程、施工行业的图纸处理平台：上传 DXF 或矢量 PDF（DWG 需另装 ODA File Converter），用自然语言描述需求后执行实体编辑、ADA/IBC 2021 合规筛查、工程量提取、图纸健康报告、RFI 生成、房间区域检测与版本比对。LLM 规划器只返回结构化操作，不直接接触原始 DXF 数据；提供受保护图层、save-as 工作流与无需 API key 的 mock 模式。提供 Windows/Linux 桌面安装包、Python wheel CLI 与 Docker Compose 浏览器工作站，本地 SQLite 存储文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LLM 仅输出结构化操作，原始 DXF 数据不受改动，强制 save-as 保留原文件
- 内置 ADA、IBC 2021 与住宅规范筛查并给出整改建议
- 双版本图纸匹配：SHA-256、页面指纹与图签标签（含本地 OCR）定位与配对
- 可插拔 LLM provider，支持离线 mock 模式与 OpenTelemetry 追踪

## 适用场景

- 用自然语言对施工图做合规筛查并获取整改指引
- 从图纸实体中自动提取工程量（数量、长度、面积）
- 比对两个版本的图纸，确认哪些内容在修订中被保留
- 识别打印 PDF 上的图号/图名并匹配 DXF 图签

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L3: Drawing Intelligence Platform for AEC professionals.
> L5: Upload a DXF or vector PDF—or a DWG when the optional ODA File Converter is installed—describe what you need in plai
> L35: **cad-dxf-agent** is a multi-capability platform that handles DXF drawings through natural language. Describe what 

## 星数曲线

```mermaid
xychart-beta
    title "jeremylongshore/cad-ai-agent 星数(近 10 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-12", "2026-12-15", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 55 --> 66
    line [56, 57, 59, 60, 61, 62, 63, 64, 65, 65]
```

2026-11-24 56 → 2026-12-23 65（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `7188dbfd7a94` · [字段定义](../../DATASET.md)*
