# atatess/Volaire

⭐ 4 · Swift · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/atatess/Volaire) · 个人维护

**macOS 语音助手：说出指令，AI 操作鼠标键盘完成**

原生 Swift 编写的 macOS 助手，持续监听且无唤醒词，通过屏幕截图加单循环指令控制真实鼠标与键盘，可在任意应用中工作。本地 305 KB 神经网络先判断语句是否为请求，不确定时交由用户自有 ChatGPT 账号复核。发送、删除、购买、发布等操作需用户确认，规则以代码形式实现。需要 Apple silicon、macOS 14+ 与 ChatGPT plan；自称早期原型，提供磁盘镜像下载与 Xcode 源码构建两种途径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 无唤醒词持续监听，本地小网络约 0.03 秒判断是否为请求
- 单循环控制任意应用，指令边说边执行，中途可改口
- 通过 Accessibility API 按名称点击控件，不依赖像素定位
- 严肃操作（发送/删除/购买/发布）由代码规则强制确认

## 适用场景

- 语音口述让 Mac 自动填表、查资料、比价
- 在任意应用中用自然语言完成多步操作
- 屏幕内容讲解与定位（如圈出密码修改位置）

## 场景标签

`GUI 自动化` `AI 助手` · 领域:效率与自动化

## 证据(README 行号)

> L9:  An open, native Mac assistant that hears you, sees the screen and does the work with your real mouse and keyboard.
> L97: - **One loop, any app.** The model gets the picture, answers in short command lines, and each line runs the moment 

## 星数曲线

```mermaid
xychart-beta
    title "atatess/Volaire 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-30 4 → 2026-12-31 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `3532bbae029d` · [字段定义](../../DATASET.md)*
