# microsoft/Huabu

⭐ 215 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/microsoft/Huabu) · [官网](https://microsoft.github.io/Huabu/) · 组织维护 · 中文 README

**让个人与多个 AI agent 在共享画布上协作思考的工作空间**

微软发布的桌面与 Web 应用：用户导入笔记、文件、网页等素材并自由排布在 Space 画布中，接入已有的 agent（Claude、Codex、Gemini、GitHub Copilot，部分需 ACP 适配器）让其在画布上探索、更新进度、生成草图等内容。产品本身不提供模型服务，沿用 agent 自身的账号、工具与权限，费用由各 provider 收取。数据存于用户所选 Home 文件夹，桌面应用凭据经操作系统加密存储，不向微软发送遥测。定位为研究/实验用途，支持桌面、Web 及多设备服务器部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 共享画布 Space：人与 agent 一起整理、批注笔记/图像/PDF/网页/AI 回复
- 接入已有 agent 并保留其模型、工具与权限，不提供模型服务
- 支持桌面、Web 与服务器多设备部署
- 本地存储与凭据加密，无遥测

## 适用场景

- 把笔记和文件放到画布上与 agent 协作梳理思路
- 多设备场景下通过浏览器访问同一工作空间
- 研究与实验性人机协作知识工作

## 场景标签

`知识库管理` `AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L17: Huabu is available on desktop and web. Connect the agents you already use and keep their models, tools, and permiss
> L33: 1. Install an agent and sign in to it, such as Claude, Codex, Gemini, or GitHub Copilot. Claude and Codex also need
> L39: Huabu does not provide a model service. Your agent keeps its own account, and its provider may charge for use. See 

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/Huabu 星数(近 14 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-17", "2026-12-18", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 186 --> 217
    line [188, 190, 191, 192, 193, 194, 196, 200, 207, 209, 211, 214, 215, 215]
```

2026-11-27 188 → 2026-12-26 215（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `802ee1cd3626` · [字段定义](../../DATASET.md)*
