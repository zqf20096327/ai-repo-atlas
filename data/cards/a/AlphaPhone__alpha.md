# AlphaPhone/alpha

⭐ 29 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/AlphaPhone/alpha) · [官网](https://alphaphone.dev) · 组织维护

**住在手机上的开源 Android AI 代理系统，跨应用执行并先询问**

Alpha 是运行在手机本体的个人 AI 代理：通过 Ask Alpha 输入文字或语音，代理在邮件、日历、地图、笔记、照片、文件间执行操作，重要动作前需用户确认。代理、记忆与数据库运行在设备端；文本推理可用 Local AI 模式由 llama.cpp 在本地运行，无云端静默回退，登录后部分功能（照片描述、云邮件/日历/Slack 集成）仍走 Alpha Cloud。普通 Android 手机可安装 launcher APK（Android 10+，验证于 Android 14+），Phone/Contacts/SMS 代理需刷入 Alpha OS（AOSP 系统角色）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 设备端代理、记忆与数据库，llama.cpp 本地文本推理且无云端静默回退
- Ask Alpha 跨邮件/日历/地图/笔记/照片/文件工作，重要操作前询问
- 普通 Android 可装 launcher APK，Pixel 可刷完整 Alpha OS 工厂镜像
- 发布物提供 SHA-256、签名证书与 AVB 公钥等校验元数据

## 适用场景

- 在现有 Android 手机上以 launcher 形式使用 AI 代理
- 需要本地推理、数据不出设备的手机代理场景
- 在 Pixel 上刷入完整代理系统获得 Phone/Contacts/SMS 代理能力

## 场景标签

`AI 助手` · 领域:对话与助手

## 证据(README 行号)

> L8: Alpha is a personal AI agent that lives on the phone itself. Tap **Ask
> L68:  language model runs locally on the phone with `llama.cpp`, and a text turn is
> L31:  **Contacts**, and **SMS** require Alpha OS (AOSP-only system roles and

## 星数曲线

```mermaid
xychart-beta
    title "AlphaPhone/alpha 星数(近 4 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-20", "2027-01-02"]
    y-axis "stars" 25 --> 30
    line [26, 28, 29, 29]
```

2026-12-16 26 → 2027-01-02 29（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `0d5be108f606` · [字段定义](../../DATASET.md)*
