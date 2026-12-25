# DrHazemAli/image-studio

⭐ 38 · TypeScript · MIT · 推送 2026-11-12 · [GitHub](https://github.com/DrHazemAli/image-studio) · [官网](https://imgst.dev) · 个人维护

**基于 Azure AI 服务的网页端图像生成与编辑工作室**

社区开发的图像生成与编辑平台（v1.0.3），通过 Azure OpenAI Service 与 Azure AI Foundry 接入 DALL-E 3、GPT-Image-1、FLUX 1.1 Pro 等模型，提供文本生图、图像编辑、inpainting/outpainting、背景移除、批量生成等能力。前端为 Next.js + Fabric.js 分层画布的 Studio 界面，附带可选 CLI 用于批量生成、资产与项目管理。需 Node.js 18+ 与 Azure 订阅，每个模型需单独配置端点；明确声明非微软官方产品。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 接入 Azure OpenAI（DALL-E 3、GPT-Image-1）与 Azure AI Foundry（FLUX 系列）
- Fabric.js 分层画布 Studio：图层管理、资产库、历史记录
- 支持文生图、图生图、inpainting/outpainting、背景移除、批量生成
- 附带 CLI 工具支持批量生成、项目模板与导出/导入

## 适用场景

- 通过网页界面用自然语言生成和编辑图像
- 搭建自动化图像生成流水线（CLI 批量处理）
- 用分层画布做专业级图像修整与导出

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L33: AI Image Studio is a community-developed, production-ready platform that integrates with Azure AI services to provi
> L105: - **Azure OpenAI Service** - AI model integration
> L106: - **Azure AI Foundry** - FLUX model integration

## 星数曲线

```mermaid
xychart-beta
    title "DrHazemAli/image-studio 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-24", "2026-12-25"]
    y-axis "stars" 36 --> 39
    line [37, 38, 38]
```

2026-12-18 37 → 2026-12-25 38（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `0ac3af5815e0` · [字段定义](../../DATASET.md)*
