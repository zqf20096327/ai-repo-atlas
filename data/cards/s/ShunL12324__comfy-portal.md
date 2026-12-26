# ShunL12324/comfy-portal

⭐ 95 · TypeScript · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/ShunL12324/comfy-portal) · [官网](https://comfyportal.com) · 个人维护 · 中文 README

**在 iPhone/iPad/Android 上连接自有 ComfyUI 服务器运行工作流**

Comfy Portal 是连接用户自建 ComfyUI 服务器的移动客户端：读取服务器上的工作流，提供单页参数控制（提示词、模型、尺寸、种子、LoRA）、运行预览、队列与按日期排序的图库，生成过程在用户服务器上完成，应用本身不含 AI 模型。内置 agent 可诊断运行失败原因、修改工作流并复查服务器，使用用户自选 AI 提供商的 API key，密钥存于 Keychain。iOS 版通过 App Store 分发，Android 提供 APK；仓库另含 2.0 原生版源码与 Expo/React-Native 代码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 连接用户自有 ComifyUI 服务器，应用本身不含模型
- 工作流参数单页控制、运行预览与多任务队列
- agent 诊断失败运行并可撤销其对工作流的修改
- 图库集中保存图像与视频并记录生成参数

## 适用场景

- 在手机或平板上查看和运行家里/云端的 ComfyUI 工作流
- 生成中途离开应用，回来后继续查看结果
- 通过 agent 排查工作流失败原因

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L13: Comfy Portal connects to the ComfyUI server you run: at home, in the studio or in the cloud. Open a workflow, set w
> L15: You need your own ComfyUI server. The app does not include one, and it contains no AI models.
> L33: The agent finds out why a run failed, changes the workflow and checks the server. You can undo the edits it makes t

## 星数曲线

```mermaid
xychart-beta
    title "ShunL12324/comfy-portal 星数(近 7 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-09", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-26"]
    y-axis "stars" 89 --> 96
    line [90, 91, 92, 93, 94, 95, 95]
```

2026-11-27 90 → 2026-12-26 95（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `25db30088b73` · [字段定义](../../DATASET.md)*
