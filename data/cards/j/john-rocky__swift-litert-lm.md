# john-rocky/swift-litert-lm

⭐ 32 · Swift · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/john-rocky/swift-litert-lm) · [官网](https://john-rocky.github.io/) · 个人维护

**开发者在 iPhone 上以 Swift 包形式运行 Gemma 等端侧模型**

对 Google LiteRT-LM 运行时的社区 Swift 封装：一行 SwiftPM 依赖即可让 iOS 应用下载 .litertlm 模型并在 Metal GPU 上推理，支持文本、图片、音频与视频帧输入，含内存检查与首次下载约 2.6 GB 的模型缓存机制。还可作为 Apple Foundation Models API 的自定义后端（iOS 27），支持 @Generable 输出与工具调用；音频视频仅 Easy 模式可用。提供 SwiftUI 示例应用，物理设备需至少 7 GB 内存。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SwiftPM 一行依赖接入，5 行代码流式聊天
- Metal GPU 推理，支持文本+图片+音频+视频帧
- 可作为 Apple Foundation Models API 的自定义后端
- 内置模型下载、内存检查与缓存复用机制

## 适用场景

- 在 iOS 应用中集成端侧 Gemma 模型对话
- 为图片生成说明文字或回答图片相关问题
- 离线转录并总结音频内容
- 通过 Foundation Models 会话在端侧调用工具

## 场景标签

`推理引擎` `多模态` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L9: This is a community package over Google's LiteRT-LM runtime. It downloads the model, checks that the device has the 
> L13: The simplest way in is `LiteRTChat`. In Xcode, paste the repo URL into **File → Add Package Dependencies…** and add

## 星数曲线

```mermaid
xychart-beta
    title "john-rocky/swift-litert-lm 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-11-30", "2026-12-12", "2026-12-19"]
    y-axis "stars" 30 --> 33
    line [32, 31, 32, 32]
```

2026-11-20 32 → 2026-12-19 32（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `7734f565dfa1` · [字段定义](../../DATASET.md)*
