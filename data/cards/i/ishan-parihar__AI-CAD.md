# ishan-parihar/AI-CAD

⭐ 11 · Python · MIT · 推送 2026-11-02 · [GitHub](https://github.com/ishan-parihar/AI-CAD) · 个人维护

**将自然语言描述生成 CAD 户型图并导出 DXF 的平台**

基于 FastAPI 的生成式设计平台：用户以自然语言描述空间需求（如房间数量、面积），LLM 进行空间推理后由 ezdxf 以程序化方式生成尺寸精确的户型图，可导出兼容 AutoCAD、LibreCAD 与 BIM 工具的 DXF 文件。提供 Web 界面实时预览、WebSocket 实时协作编辑、REST API 集成与设计会话持久化。需 Python 3.10+，源码安装运行，未提及 Docker。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自然语言输入生成完整户型图
- ezdxf 程序化几何生成与 DXF 导出
- WebSocket 实时协作与 REST API 集成
- 设计会话的保存/加载/迭代

## 适用场景

- 快速从文字描述生成可编辑的建筑户型草图
- 将户型生成接入设计流水线的 REST API
- 团队实时协作迭代空间方案

## 场景标签

 · 领域:建筑/CAD 工具

## 证据(README 行号)

> L10: AI-CAD is a generative design platform that converts natural language descriptions into production-ready CAD floor 
> L20: - **AI-Driven Layout Generation**: LLM interprets spatial requirements and produces dimensionally accurate layouts
> L28: - **Programmatic CAD**: ezdxf-powered precision geometry generation

## 星数曲线

```mermaid
xychart-beta
    title "ishan-parihar/AI-CAD 星数(近 3 点)"
    x-axis ["2026-12-09", "2026-12-24", "2026-12-25"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-09 10 → 2026-12-25 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `ac40b1ebad09` · [字段定义](../../DATASET.md)*
