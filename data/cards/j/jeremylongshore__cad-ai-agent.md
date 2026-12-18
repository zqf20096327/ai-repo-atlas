# jeremylongshore/cad-ai-agent

⭐ 63 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/jeremylongshore/cad-ai-agent) · 个人维护

**面向 AEC 从业者：自然语言分析并安全编辑 DXF/矢量 PDF 图纸**

面向 AEC 专业人员的图纸智能平台：上传 DXF 或矢量 PDF（DWG 需另装 ODA File Converter），用自然语言描述需求，平台对意图做两轴分类后选择处理管线，输出结构化编辑操作、合规筛查（ADA/IBC 2021/住宅规范）、工程量统计、健康报告、RFI 与图纸摘要。LLM 规划器只返回结构化操作，不接触原始 DXF 数据；支持受保护图层、另存为工作流，以及无需 API key 的 Mock 模式。提供 Windows/Linux 桌面安装包、CLI 工具与 Docker Compose 浏览器工作台。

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

- LLM 规划器只返回结构化操作，原始文件经另存为流程保留
- 内置 ADA、IBC 2021 与住宅规范合规筛查及整改建议
- 支持 DXF 版本对比、图纸清单定位与跨修订版图纸匹配
- Mock 模式下完整管线无需 API key 即可运行

## 适用场景

- 用自然语言对建筑图纸做编辑、统计与合规检查
- 对比图纸修订版本并确认保留的修改
- 批量识别 PDF 图纸的图号与图名标签

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L5: Upload a DXF or vector PDF—or a DWG when the optional ODA File Converter is installed—describe what you need in plai
> L35: **cad-dxf-agent** is a multi-capability platform that handles DXF drawings through natural language. Describe what 
> L54: - **Safe edits** — The LLM planner returns structured operations only. It never touches raw DXF data.

## 星数曲线

```mermaid
xychart-beta
    title "jeremylongshore/cad-ai-agent 星数(近 8 点)"
    x-axis ["2026-11-19", "2026-11-25", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-12", "2026-12-15", "2026-12-18"]
    y-axis "stars" 55 --> 64
    line [56, 57, 59, 60, 61, 62, 63, 63]
```

2026-11-19 56 → 2026-12-18 63（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `869a8fc3fe55` · [字段定义](../../DATASET.md)*
