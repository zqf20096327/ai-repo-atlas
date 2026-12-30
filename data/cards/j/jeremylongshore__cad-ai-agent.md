# jeremylongshore/cad-ai-agent

⭐ 70 · Python · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/jeremylongshore/cad-ai-agent) · 个人维护

**AEC 从业者用自然语言分析与编辑 DXF/PDF 图纸**

面向建筑、工程与施工（AEC）专业人员的图纸处理平台：上传 DXF 或矢量 PDF（DWG 需另行安装 ODA File Converter），以自然语言描述需求，得到结构化编辑、合规筛查、工程量统计、健康评估、RFI 与图纸摘要。LLM 规划器只返回结构化操作，不直接改写 DXF 数据；带意图双轴分类、受保护图层、另存为工作流与无 API key 的 mock 模式。提供 Windows/Linux 桌面安装包、Python wheel 命令行与 Docker Compose 浏览器版，许可证为 Apache 2.0。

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

- LLM 规划器仅输出结构化操作，原始 DXF 数据不受 AI 直接改动
- 内置 ADA、IBC 2021 与住宅规范合规筛查及整改指引
- 13 种编辑操作，支持标注尺寸再生与编辑回执核验
- mock 模式无需 API key 即可运行完整流程

## 适用场景

- 上传施工图用对话方式做移动、缩放、复制等安全编辑
- 对图纸跑 ADA/IBC 合规检查并生成整改建议
- 从图元自动提取数量、长度与面积做工程量清单
- 对比两个版本的图纸并审阅、应用通过的修改

## 场景标签

 · 领域:建筑工程/CAD 工具

## 证据(README 行号)

> L9: Upload a DXF or vector PDF—or a DWG when the optional ODA File Converter is installed—describe what you need in plai
> L39: **cad-dxf-agent** is a multi-capability platform that handles DXF drawings through natural language. Describe what 
> L58: - **Safe edits** — The LLM planner returns structured operations only. It never touches raw DXF data.

## 星数曲线

```mermaid
xychart-beta
    title "jeremylongshore/cad-ai-agent 星数(近 10 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-12", "2026-12-15", "2026-12-20", "2026-12-22", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30"]
    y-axis "stars" 59 --> 71
    line [60, 61, 62, 63, 64, 65, 66, 68, 70, 70]
```

2026-12-01 60 → 2026-12-30 70（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `d5b6e6a4f423` · [字段定义](../../DATASET.md)*
