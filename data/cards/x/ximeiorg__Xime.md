# ximeiorg/Xime

⭐ 1,502 · Kotlin · GPL-3.0 · 推送 2026-12-05 · [GitHub](https://github.com/ximeiorg/Xime) · [官网](https://ime.ximei.me) · 个人维护 · 中文 README

**基于 Rime 的安卓中文输入法，五笔/拼音输入并带本地 AI 增强**

一款构建在 Rime 引擎之上的 Android 输入法应用，内置五笔 86/98、拼音及混合方案，支持通过方案市场或无线导入自定义方案（双拼、笔画等）。键盘布局覆盖 QWERTY 全键盘、T9 拼音、笔画九键、手写与数字键盘（含计算器），另提供悬浮键盘、物理键盘候选栏。AI 部分：本地离线流式 zipformer2 语音识别（另有 FunAsr、火山引擎在线 ASR 插件）与基于 Transformer 的本地预测文本模型。插件系统基于 Lua（.xipk 格式），支持表情包、剪贴板同步（WebDAV）、主题定制等扩展；提供 GitCode 国内镜像与 F-Droid 渠道。要求 Android 9.0 及以上。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置五笔 86/98、拼音、混合方案，支持方案市场与自定义方案导入
- 本地离线 ASR（zipformer2）与在线 ASR 插件（FunAsr、火山引擎）
- Transformer 本地预测文本模型
- Lua 插件市场（.xipk）与 WebDAV 备份/剪贴板同步

## 适用场景

- 在安卓手机上用五笔或拼音高效输入中文
- 离线语音转文字输入
- 多设备间同步剪贴板内容
- 自建或导入 Rime 自定义输入方案

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L22: An Android input method built on the Rime engine, designed for efficient Chinese text input with Wubi (五笔) and Piny
> L52: - **Voice-to-Text** - Local offline ASR (built-in streaming zipformer2 engine) plus online ASR plugins (FunAsr, Vol
> L53: - **AI Enhancement** - Transformer-based predictive text for faster input

## 星数曲线

```mermaid
xychart-beta
    title "ximeiorg/Xime 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 1344 --> 1516
    line [1358, 1371, 1379, 1383, 1386, 1385, 1391, 1393, 1399, 1404, 1409, 1413, 1422, 1425, 1432, 1442, 1455, 1458, 1462, 1468, 1473, 1478, 1482, 1490, 1493, 1502, 1502]
```

2026-11-08 1,358 → 2026-12-08 1,502（+144）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `0d8b65d90cb2` · [字段定义](../../DATASET.md)*
