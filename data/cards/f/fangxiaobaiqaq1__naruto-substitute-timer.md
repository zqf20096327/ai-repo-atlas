# fangxiaobaiqaq1/naruto-substitute-timer

⭐ 40 · Go · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/fangxiaobaiqaq1/naruto-substitute-timer) · [官网](https://hy.312166.xyz) · 个人维护 · 中文 README

**火影忍者手游替身 CD 端侧 AI 计时悬浮窗工具**

面向《火影忍者》手游玩家的替身冷却倒计时工具：Windows 端通过 MuMu/雷电模拟器截图，Android 端通过录屏，用自研开源 HUD 视觉模型（M0 场景门控、M1 替身豆与能量条检测、M3 忍者头像匹配）加本地 OCR 自动认边，在悬浮窗实时显示对方或双边替身冷却。提供单文件 EXE 与 APK 免安装使用，模型权重随仓库开源并可热更新；可一键切回纯代码规则引擎。许可为 MITNC-1.0（禁止 Anthropic/Claude 使用）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自研 M0/M1/M3 端侧视觉模型全部开源并可免重启热更新
- Windows DirectML 混合/独显/CPU 三种推理模式可切换
- Android 12+ 零依赖 C++17 NEON 引擎，APK 约 26 MB
- 本地离线语音识别（Zipformer + Silero VAD + GTCRN）与 BYOK 云端语音扩展

## 适用场景

- 决斗场或训练场对局中自动计时对方替身 CD
- 不开 AI 时切回纯代码像素规则引擎计时
- 需要双边计时与副技能（秘卷/通灵）倒计时的玩家

## 场景标签

`OCR` `目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L5: **免费开源、自带端侧开源 AI 模型的《火影忍者》手游替身 CD 计时工具**：本地端侧 AI（`M0` 场景门控 + `M1` 替身豆与特殊能量条 + `M3` 242 忍者头像）与传统规则视觉双引擎驱动，搭配本地 OCR 自动
> L55: - **AI + 规则双模替身识别与自动计时**：默认启用端侧 AI 引擎，也可随时秒切纯代码规则引擎；精准识别普通豆、特殊能量条、特殊色豆与 6 豆角色变化，显示对方或两边替身 CD（照美冥/半藏双候选 15s/10s）。严格坚

## 星数曲线

```mermaid
xychart-beta
    title "fangxiaobaiqaq1/naruto-substitute-timer 星数(近 3 点)"
    x-axis ["2026-12-19", "2026-12-20", "2026-12-22"]
    y-axis "stars" 36 --> 41
    line [37, 38, 40]
```

2026-12-19 37 → 2026-12-22 40（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `91b0f9c94689` · [字段定义](../../DATASET.md)*
