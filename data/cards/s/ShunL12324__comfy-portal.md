# ShunL12324/comfy-portal

⭐ 95 · TypeScript · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/ShunL12324/comfy-portal) · [官网](https://comfyportal.com) · 个人维护 · 中文 README

**在 iPhone/iPad 上连接自有 ComfyUI 服务器生成图像与视频**

Comfy Portal 是一款 iOS/iPadOS（及 Android）客户端应用，连接用户自建的 ComfyUI 服务器：导入或模板创建工作流、固定常用参数、查看逐步生成预览、排队多次运行，并将图片视频按日期归档到图库，可保存或分享。生成在用户服务器上执行，应用本身不包含 AI 模型。内置排错 agent，可分析失败原因、修改工作流并检查服务器，使用用户自选 AI 提供商的 API key，密钥存于 Keychain。分发方式为 App Store 与 Releases 中的 APK；开发需 Xcode 或 Node.js/Android Studio。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 连接自有 ComfyUI 服务器运行工作流，生成在服务器端执行，应用不含 AI 模型
- 工作流参数定制控件、逐步预览与多次运行排队
- 图片视频统一图库按日期归档，含生成参数，可保存到 Photos 或分享
- 排错 agent：分析失败原因、修改工作流、检查服务器，操作可撤销

## 适用场景

- 在 iPhone/iPad 上远程操作家中或云端 ComfyUI 服务器生成图片视频
- 通过配套 ComfyUI 扩展直接读取服务器上已保存的工作流
- 生成失败时让 agent 排查并自动修改工作流

## 场景标签

`图像生成` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L13: Comfy Portal connects to the ComfyUI server you run: at home, in the studio or in the cloud. Open a workflow, set w
> L15: You need your own ComfyUI server. The app does not include one, and it contains no AI models.

## 星数曲线

```mermaid
xychart-beta
    title "ShunL12324/comfy-portal 星数(近 6 点)"
    x-axis ["2026-11-28", "2026-12-09", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-27"]
    y-axis "stars" 90 --> 96
    line [91, 92, 93, 94, 95, 95]
```

2026-11-28 91 → 2026-12-27 95（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `fa92c9564f57` · [字段定义](../../DATASET.md)*
