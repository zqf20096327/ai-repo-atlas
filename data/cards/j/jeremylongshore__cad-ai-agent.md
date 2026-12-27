# jeremylongshore/cad-ai-agent

⭐ 68 · Python · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/jeremylongshore/cad-ai-agent) · 组织维护

**面向 AEC 从业者的 DXF 图纸自然语言分析与安全编辑平台**

通过自然语言驱动 DXF 与矢量 PDF 图纸处理：意图分类后选择处理管线，输出结构化编辑操作、合规筛查（ADA/IBC 2021/住宅规范）、工程量统计、图纸体检、RFI 生成、房间区域检测与版本对比。LLM 规划器只返回结构化操作、不接触原始 DXF，内置受保护图层与另存工作流，Mock 模式可在无 API key 下运行全管线。提供 Windows/Linux 桌面安装包、Python wheel CLI 与 Docker Compose 浏览器工作台；DWG 需另行安装 ODA File Converter，3D 实体与原生 DWG 编辑暂不支持。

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

- LLM 只产出结构化操作，受保护图层与另存流程保证原文件不被改动
- 合规筛查、工程量统计、RFI 生成、区域检测等多管线由两轴意图分类调度
- 无 API key 的 Mock 模式可运行完整管线
- 尺寸标注重生成后的依赖核查回执（dimension receipt）机制

## 适用场景

- 上传 DXF 图纸后用自然语言提出修改并预览审批
- 对建筑图做 ADA/IBC 合规筛查并获取整改建议
- 从图纸实体自动提取数量、长度与面积做工程量清单
- 对比两个 DXF 版本并应用经批准的变更

## 场景标签

 · 领域:AEC/CAD 工具

## 证据(README 行号)

> L9: Upload a DXF or vector PDF—or a DWG when the optional ODA File Converter is installed—describe what you need in plai
> L39: **cad-dxf-agent** is a multi-capability platform that handles DXF drawings through natural language. Describe what 
> L58: - **Safe edits** — The LLM planner returns structured operations only. It never touches raw DXF data.

## 星数曲线

```mermaid
xychart-beta
    title "jeremylongshore/cad-ai-agent 星数(近 9 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-03", "2026-12-12", "2026-12-15", "2026-12-20", "2026-12-22", "2026-12-26", "2026-12-27"]
    y-axis "stars" 58 --> 69
    line [59, 60, 61, 62, 63, 64, 65, 66, 68]
```

2026-11-28 59 → 2026-12-27 68（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `1e18d7643cfa` · [字段定义](../../DATASET.md)*
