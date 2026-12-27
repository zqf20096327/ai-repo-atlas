# wtnbgo/muse-gadget-ios

⭐ 3 · Swift · MIT · 推送 2026-12-20 · [GitHub](https://github.com/wtnbgo/muse-gadget-ios) · 个人维护

**把闲置 iPhone 变成 Muse 个人 AI 代理的专用对话终端**

Swift/SwiftUI 实现的 iOS 应用：因官方 Gadget SDK 无 iOS 版，作者按官方文档与 Linux 版 Python 实现重写了 Gadget 协议（BLE 配对、Noise 加密、链接连接）。按住大按钮说话即发送给用户自己的 Muse，回答以文字显示并可朗读；支持拍照提问（设备内转写）、头像同步、display.text 卡片推送与设备内 TTS（chibi-tts/chibi-yomi，Apache-2.0）。需 Mac+Xcode 构建、另一台装 Muse 应用的手机配对；前台运行时连接才保持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Swift 重实现 Muse Gadget 协议（BLE 配对、Noise 加密、链接连接）
- 按住说话/松开发送，回答文字显示并支持设备内朗读
- 拍照后语音提问，问题在设备内完成文字转写
- Muse 头像状态同步（待机/录音中/思考中/回答）

## 适用场景

- 把闲置 iPhone 改造为 Muse 的语音对话专用设备
- 用相机拍摄物品后向 Muse 语音提问
- 接收 Muse 主动推送的文本/图片卡片与简报

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L9: するプロジェクトです。大きなボタンを押して話しかけると、自分の Muse が
> L19:  Muse に届き、回答がテキスト表示され、声でも読み上げられます

## 星数曲线

```mermaid
xychart-beta
    title "wtnbgo/muse-gadget-ios 星数(近 2 点)"
    x-axis ["2026-12-26", "2026-12-27"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-26 3 → 2026-12-27 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `8c5708dac41a` · [字段定义](../../DATASET.md)*
