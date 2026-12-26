# jeremylongshore/cad-ai-agent

⭐ 66 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/jeremylongshore/cad-ai-agent) · 个人维护

**面向 AEC 从业者：自然语言分析并安全编辑 DXF/PDF 图纸**

面向建筑、工程、施工（AEC）从业者的图纸处理平台：上传 DXF 或矢量 PDF（DWG 需另装 ODA File Converter），用自然语言描述需求，平台做双轴意图分类并选择处理管线，输出结构化编辑操作、ADA/IBC 合规筛查、健康报告、工程量统计、图纸摘要、RFI、区域检测与版本对比。安全机制包括 LLM 仅返回结构化操作不触原始数据、保护图层不可编辑、另存为工作流，以及无需 API key 的 Mock 模式。提供 Windows/Linux 桌面安装包、CLI（Python wheel）与 Docker Compose 单用户浏览器工作站，LLM 提供方可插拔。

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

- 13 种实体编辑操作，LLM 规划器只返回结构化操作、不接触原始 DXF 数据
- 内置 ADA、IBC 2021 与住宅规范合规筛查及整改建议
- 图纸版本对比：SHA-256 源哈希、sheet 定位器、PDF/DXF 跨格式配对
- 可插拔 LLM provider、Mock 模式无需 API key、OpenTelemetry 追踪

## 适用场景

- 上传施工图做 ADA/IBC 合规检查并获取整改建议
- 自动提取工程量（数量、长度、面积）
- 对比两个版本的图纸并确认接受的变更
- 通过本地 OCR 读取打印的图号或图名并写入清单

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L5: Upload a DXF or vector PDF—or a DWG when the optional ODA File Converter is installed—describe what you need in plai
> L35: **cad-dxf-agent** is a multi-capability platform that handles DXF drawings through natural language. Describe what 
> L80: |Pluggable LLM provider (bring your own)||

## 星数曲线

```mermaid
xychart-beta
    title "jeremylongshore/cad-ai-agent 星数(近 9 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-12", "2026-12-15", "2026-12-20", "2026-12-22", "2026-12-26"]
    y-axis "stars" 56 --> 67
    line [57, 59, 60, 61, 62, 63, 64, 65, 66]
```

2026-11-27 57 → 2026-12-26 66（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `92cd4e28234c` · [字段定义](../../DATASET.md)*
