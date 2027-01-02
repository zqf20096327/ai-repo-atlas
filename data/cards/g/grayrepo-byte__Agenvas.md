# grayrepo-byte/Agenvas

⭐ 10 · Java · MIT · 推送 2026-12-19 · [GitHub](https://github.com/grayrepo-byte/Agenvas) · 个人维护 · 中文 README

**自托管 AI 创作画布：文本/图像/视频/音频与 Agent 协作**

面向个人创作者的开源自托管画布工作区，提供节点式创意画布（拖拽、编组、撤销/重做、本地媒体上传）、多模态生成卡片（队列、取消、重生成、版本历史）、AI 剧集工作流（分集规划、配音、导出带字幕 MP4）、导演聊天 Agent（媒体提案需用户审批）以及 14 个工具的 MCP 对外接入。支持 OpenAI 兼容端点、ComfyUI、RunningHub 等集成，API key 加密存储，模型能力需管理员配置真实 key 后方可生成。当前为单管理员开发版构建，数据兼容性不保证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 多模态生成卡片：文本、图像、视频、音频，含队列/取消/版本历史
- 导演聊天 Agent 读取当前画布协作，媒体提案需用户批准
- 通过 MCP（Streamable HTTP + 用户 token）向外部客户端暴露 14 个创作工具
- 角色一致性：项目角色、多外观、图像与声音参考，可追踪受影响镜头

## 适用场景

- 在画布上编排文本/图像/视频/音频生成并管理版本
- 用 AI 剧集工作室从剧本生成带字幕的分集视频
- 把画布工具通过 MCP 接入外部 Agent 客户端
- 用 Ollama 等本地 OpenAI 兼容服务作为文本模型后端

## 场景标签

`图像生成` `视频生成` `多模态` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L7:  A self-hosted AI creative canvas Text, images, video, audio, and agents in one workspace.
> L30: |AI Drama|Start with an idea or a screenplay. Choose a video model and let the studio plan episodes, write shots, p
> L31: |Multimodal generation|Run text, image, video, and audio cards with queues, cancellation, regeneration, and version

## 星数曲线

```mermaid
xychart-beta
    title "grayrepo-byte/Agenvas 星数(近 3 点)"
    x-axis ["2026-10-18", "2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 11
    line [3, 10, 10]
```

2026-10-18 3 → 2027-01-02 10（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `56627b01a90a` · [字段定义](../../DATASET.md)*
