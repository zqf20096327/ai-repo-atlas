# Ninnix/lokey

⭐ 15 · Kotlin · MIT · 推送 2026-12-31 · [GitHub](https://github.com/Ninnix/lokey) · 个人维护

**本地 AI 驱动的 Android 原生键盘：离线预测/听写/翻译**

Lokey 是一个 Android 原生键盘应用（Kotlin + Android Canvas，C11 桥接推理运行时），模型在手机本地运行，打字不需要账号、订阅或推理服务连接。支持 39 种语言、十一种键盘布局。文本功能（预测、自动纠正、翻译）使用单个激活文本模型（LFM 或 Qwen），听写使用一个语音模型（Parakeet/Qwen3 ASR/Cohere Transcribe），模型从应用外单独下载。需要 Android 9+ 与 ARM64 设备；高通 Hexagon 设备可用 NPU。当前为 beta，接口翻译尚待母语者审校。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地词预测（最多三个完整词建议，按模型概率排序）与按住 Enter 听写
- 支持 39 种语言、十一种键盘布局，原生文字系统布局与变音菜单
- 一个文本模型同时承担预测、自动纠正与翻译，可下载 LFM/Qwen 等模型
- 隐私声明：无广告与分析 SDK，学习数据加密存储于本地

## 适用场景

- 在无网络或不信任云端的环境下打字、纠错与听写
- 在输入时直接翻译文本到其他应用的输入框
- 离线个性化输入：本地学习与剪贴板管理

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L7: **Lokey** is an Android keyboard with local word prediction, dictation and
> L8: translation. The models run on your phone. Writing a message does not require
> L50: Lokey requires **Android 9 or later and an ARM64 device**. Install it from

## 星数曲线

```mermaid
xychart-beta
    title "Ninnix/lokey 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-10", "2026-12-16", "2026-12-20", "2026-12-31", "2027-01-01"]
    y-axis "stars" 11 --> 16
    line [12, 13, 12, 13, 15, 15]
```

2026-12-02 12 → 2027-01-01 15（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `f4167caf6873` · [字段定义](../../DATASET.md)*
