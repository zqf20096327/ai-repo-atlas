# pluja/sasayaki

⭐ 16 · Kotlin · GPL-3.0 · 推送 2026-11-17 · [GitHub](https://github.com/pluja/sasayaki) · [官网](https://pluja.github.io/sasayaki/) · 个人维护

**安卓全局语音听写应用：说话即转清晰文字**

体积小于 5MB 的 Android 听写应用，需 Android 9 及以上，通过悬浮气泡或键盘麦克风键在任意应用内语音输入，连接用户自选的 OpenAI 兼容语音识别后端。支持多配置文件（语言/模型/写作风格组合，按应用记忆）、可选 LLM 后处理清理口语文本、自定义词表与正则替换规则、历史记录管理；拒绝在密码框和银行/支付应用中录音，除用户配置的 provider 请求外数据不出设备，无分析统计与云备份。安装方式为 APK 或 Obtainium。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 悬浮气泡听写：实时波形、计时、暂停/丢弃，静音自动停止
- 可选 LLM 后处理：按应用上下文调整语气，清理口误并控制标点/改写幅度
- 拒绝在密码框与识别出的银行/支付应用录音，无遥测与云备份
- 支持多个 OpenAI 兼容服务器与自托管后端，密钥可选

## 适用场景

- 在任意安卓应用的输入框里用说话代替打字
- 自托管语音识别后端做完全本地的听写
- 把口述内容自动整理成适合邮件或聊天的书面文字

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L9:  Voice dictation for any Android app, using speech servers you choose.
> L39: - **Providers**: add any number of OpenAI-compatible servers, each with a default speech and cleanup model picked f

## 星数曲线

```mermaid
xychart-beta
    title "pluja/sasayaki 星数(近 5 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-07", "2026-12-19", "2026-12-28"]
    y-axis "stars" 12 --> 17
    line [13, 14, 15, 16, 16]
```

2026-11-29 13 → 2026-12-28 16（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `64003b750c1e` · [字段定义](../../DATASET.md)*
