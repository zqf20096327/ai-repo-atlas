# alexsosn/AssociationBot

⭐ 18 · Objective-C · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/alexsosn/AssociationBot) · 个人维护

**iOS 端联想游戏聊天机器人：词向量联想+图像识别**

运行于 iOS 的联想游戏聊天机器人。核心机制：联想数据库基于 Word2Vec 神经词嵌入模型构建；图像分类使用 DeepBeliefSDK 卷积神经网络（覆盖 1000 个图像类别）。界面基于 JSQMessagesDemo，集成词典查看（UIReferenceLibraryViewController）、文本转语音（AVSpeechSynthesizer）、词形还原（NSLinguisticTagger），并支持点击图片在 500px.com 检索词条。README 未提供安装运行步骤说明。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Word2Vec 词嵌入驱动的联想数据库
- DeepBeliefSDK 卷积神经网络图像分类（1000 类别）
- AVSpeechSynthesizer 文本转语音与 NSLinguisticTagger 词形还原
- 点击图片跳转 500px.com 检索

## 适用场景

- 在 iOS 设备上玩联想游戏
- 体验基于词嵌入与图像识别的聊天机器人

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L8: - Association database created with the help of Word2Vec neural word embedding model.
> L9: - DeepBeliefSDK used for image classification. Only 1000 image categories for now.

## 星数曲线

```mermaid
xychart-beta
    title "alexsosn/AssociationBot 星数(近 2 点)"
    x-axis ["2026-12-27", "2026-12-28"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-12-27 18 → 2026-12-28 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `03da708a9f19` · [字段定义](../../DATASET.md)*
