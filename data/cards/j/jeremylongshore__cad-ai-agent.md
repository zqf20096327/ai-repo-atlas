# jeremylongshore/cad-ai-agent

⭐ 61 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/jeremylongshore/cad-ai-agent) · 个人维护

**AEC 从业者的 CAD 图纸智能分析平台：用自然语言分析与安全编辑 DXF/PDF 图纸**

面向建筑/工程/施工专业的多能力平台：上传 DXF 或矢量 PDF（DWG 需另装 ODA File Converter），用自然语言描述需求即可获得结构化编辑、合规检查（ADA/IBC/自定义规则）、工程量统计、健康报告、RFI 生成与图纸摘要。安全机制上，LLM 规划器只返回结构化操作、不接触原始 DXF 数据，配置的保护图层不可编辑，采用 save-as 工作流保留原文件；支持 mock 模式无 API key 运行，LLM 提供方可插拔自选。提供 Docker 浏览器应用、CLI 与 Windows/Linux 桌面应用。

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

- 两轴意图分类（做什么/为什么）选择处理管线，输出结构化结果
- LLM 规划器仅返回结构化操作，保护图层（TITLE/SEAL 等）在验证器与工具执行层双重强制
- Mock 模式全程无 API key 可运行；LLM 提供方可插拔自带
- 图纸修订对比、sheet 匹配、OCR 读图签与 PDF 校准测量（长度/面积）

## 适用场景

- 对建筑图纸做 ADA/IBC 合规检查并获取整改建议
- 自动提取实体数量、长度、面积生成工程量清单
- 比较图纸两个修订版本的变更并应用批准的编辑
- 用自然语言汇总或编辑 DXF 图纸内容

## 场景标签

`数据分析` `文档解析` · 领域:效率与自动化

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `c5321d77b122` · [字段定义](../../DATASET.md)*
