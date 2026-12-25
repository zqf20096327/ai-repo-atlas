# MerlinCN/kinoko7danmaku

⭐ 25 · Python · AGPL-3.0 · 推送 2026-12-21 · [GitHub](https://github.com/MerlinCN/kinoko7danmaku) · 个人维护 · 中文 README

**给B站主播用的弹幕礼物TTS实时语音播报工具**

基于 PySide6 的 B 站直播弹幕姬，实时捕获弹幕、礼物、SC、舰长、醒目留言并转为语音播报。支持三种 TTS 引擎：MiniMax 云端合成（需 API Key）、OmniVoice 本地零样本语音克隆（本机推理，参考音频不出本机）、Edge 免费微软 TTS。提供礼物合并播报、别名字典发音替换、播报文案模板、扫码登录、应用内更新，配置含 API Key 本机加密存储。Windows 提供可执行文件，macOS/Linux 从源码运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多 TTS 引擎：MiniMax、OmniVoice 本地、Edge 三种语音服务
- OmniVoice 本地语音克隆，参考音频不出本机
- 弹幕/礼物/SC/舰长/醒目留言实时捕获与播报，礼物自动合并
- GUI 内配置全部参数，API Key 本机加密存储

## 适用场景

- 直播时自动播报观众弹幕、礼物与舰长开通
- 用一段参考音频克隆音色来做直播间语音
- 自定义各类消息的播报文案与特殊词汇发音

## 场景标签

`语音合成` · 领域:内容生成

## 证据(README 行号)

> L8: 基于 PySide6 的 B 站直播弹幕姬，实时将弹幕、礼物、SC、舰长等消息转为语音播报。
> L12: - **多 TTS 引擎** — 支持 MiniMax、OmniVoice 本地、Edge 三种语音服务
> L82: OmniVoice 需要 Apple Silicon 或 NVIDIA 显卡（不支持 CPU 推理）。首次使用时：

## 星数曲线

```mermaid
xychart-beta
    title "MerlinCN/kinoko7danmaku 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 24 --> 26
    line [25, 25]
```

2026-11-26 25 → 2026-12-25 25（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `9afea635da87` · [字段定义](../../DATASET.md)*
