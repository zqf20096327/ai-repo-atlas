# universal-everything/saypill-mac

⭐ 23 · Swift · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/universal-everything/saypill-mac) · [官网](https://saypill.com) · 组织维护

**macOS 本地语音听写工具：按住 Fn 说话即转文字**

运行于 Mac 的设备端听写工具：按住 Fn 键说话，语音在本地转为文字并输入到光标处，不经云端、不需账号。提供屏幕底部状态胶囊、双击 Fn 连续录音、段落与邮件格式整理、专有名词词典。语音模型可切换（Cohere Transcribe 2.0 Nano 454 MB / Parakeet Ultra 632 MB），首次启动从 Hugging Face 下载并校验指纹。要求 macOS 14+ 与 Apple silicon（Intel 版可构建但未测试）；通过 Xcode/Swift 自行构建，源码采用 PolyForm Shield 许可，禁止竞品用途。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语音转文字全程在设备端完成，无云端与账号
- 双击 Fn 连续录音、单击停止的免手操作流程
- 可切换语音模型（Cohere Transcribe 2.0 Nano / Parakeet Ultra）
- 通过自定义输入源 SayPill Input 在光标处输入文本，双方互相校验签名

## 适用场景

- 在邮件、文档中用语音代替键盘输入文字
- 不希望语音数据离开本机的听写需求
- 需要多语言语音识别的 Mac 用户

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L3: **Talk. Your Mac types.** Free dictation for your Mac: hold **Fn**, say it, done. No cloud, no account, and your voi
> L13: - **Swappable speech models:** Cohere Transcribe 2.0 Nano (454 MB, 14 languages) or Parakeet Ultra (632 MB, 25 lang

## 星数曲线

```mermaid
xychart-beta
    title "universal-everything/saypill-mac 星数(近 5 点)"
    x-axis ["2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 18 --> 24
    line [19, 21, 22, 23, 23]
```

2026-12-27 19 → 2027-01-02 23（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `739ff016356e` · [字段定义](../../DATASET.md)*
