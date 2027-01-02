# MultiX0/orion

⭐ 38 · C · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/MultiX0/orion) · [官网](https://joinorion.io/) · 个人维护

**自组装的开源桌面语音助手：ESP32-S3 板上本地唤醒、双语问答**

Orion 是一个可自行搭建的桌面语音助手：固件运行在 LilyGO T-CameraPlus-S3 开发板上，唤醒词在板上用 TensorFlow Lite Micro 本地运行，识别阿拉伯语和英语并语音回答。通过一键脚本烧录固件，配 Flutter 应用（Android/Windows）经蓝牙配网并填入 Fish Audio 语音密钥与 OpenAI 兼容模型密钥。可选 PC 控制、手机助手与家庭服务器上的 Orion Hub（Docker 部署）扩展工具与记忆；无官方账号与云服务，密钥存于板载存储与系统钥匙串。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 板上本地唤醒词（TensorFlow Lite Micro），唤醒前音频不出设备
- 阿拉伯语与英语语音问答，回答流式输出
- 支持任意 OpenAI 兼容模型端点与语音端点
- PC 控制/手机助手/家庭服务器 Hub 三级扩展，操作分级授权并记录日志

## 适用场景

- 在书桌上放一个自己的语音助手，查天气、开应用、播音乐
- 用摄像头问它看到的东西是什么
- 通过语音控制 Windows PC 或查看电脑状态
- 在家庭服务器上用 Hub 管理 Docker 容器与网络

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L5:  A small voice assistant for your desk that you put together yourself.
> L42: Orion is a voice assistant that lives on a small board with a screen, a camera, a microphone and a speaker. It list
> L58: - A custom wake word, "Orion", trained for Arabic and English speakers and run on the board with TensorFlow Lite Mi

## 星数曲线

```mermaid
xychart-beta
    title "MultiX0/orion 星数(近 11 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2027-01-02"]
    y-axis "stars" 31 --> 40
    line [32, 33, 34, 35, 36, 37, 38, 39, 37, 38, 38]
```

2026-12-04 32 → 2027-01-02 38（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `3d6ae3d13332` · [字段定义](../../DATASET.md)*
