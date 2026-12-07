# jeremylongshore/cad-ai-agent

⭐ 61 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/jeremylongshore/cad-ai-agent) · 个人维护

**面向 AEC 从业者的 DXF/PDF 图纸自然语言分析与安全编辑平台**

用户上传 DXF 或矢量 PDF（DWG 需另行安装 ODA File Converter），用自然语言描述需求，平台对意图做双轴分类后选择处理管线，产出结构化编辑操作、合规筛查（ADA/IBC 2021/住宅规则）、工程量统计、图纸健康报告、RFI、分区检测与版本对比。LLM 规划器只返回结构化操作、不接触原始 DXF，支持受保护图层、save-as 保留原文件与无 API key 的 mock 模式。提供 CLI、Web 浏览器（docker compose 单机部署）与 Windows/Linux 桌面应用。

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

- LLM 规划器只输出结构化操作，原始 DXF 不被 AI 直接修改
- 内置 ADA、IBC 2021 与住宅规则合规筛查及整改建议
- PDF 图纸校准测量（长度/面积）、图签 OCR 读取与跨版本图纸匹配
- 可插拔 LLM provider，支持离线 agent 工具循环与自定义 provider

## 适用场景

- 用自然语言对 DXF 图纸执行移动、旋转、缩放等批量编辑
- 对建筑设计做 ADA/IBC 合规预检并获取整改指引
- 从矢量 PDF 校准后测量长度与面积、导出工程量清单
- 对比两版图纸确认变更并在审批后应用编辑

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L5: Upload a DXF or vector PDF—or a DWG when the optional ODA File Converter is installed—describe what you need in plai
> L23: **cad-dxf-agent** is a multi-capability platform that handles DXF drawings through natural language. Describe what 
> L42: - **Safe edits** — The LLM planner returns structured operations only. It never touches raw DXF data.

## 星数曲线

```mermaid
xychart-beta
    title "jeremylongshore/cad-ai-agent 星数(近 9 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-13", "2026-11-18", "2026-11-25", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-07"]
    y-axis "stars" 45 --> 62
    line [46, 56, 55, 56, 57, 59, 60, 61, 61]
```

2026-11-07 46 → 2026-12-07 61（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `dda58a4888b9` · [字段定义](../../DATASET.md)*
