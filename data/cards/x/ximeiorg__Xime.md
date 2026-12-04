# ximeiorg/Xime

⭐ 1,482 · Kotlin · GPL-3.0 · 推送 2026-12-03 · [GitHub](https://github.com/ximeiorg/Xime) · [官网](https://ime.ximei.me) · 个人维护 · 中文 README

**基于 Rime 的安卓五笔/拼音输入法，带本地 AI 预测**

构建在 Rime 引擎之上的安卓输入法，主打中文输入：内置五笔 86/98、拼音及混合方案，支持通过方案市场或无线导入自定义方案（双拼、笔画等）。键盘布局覆盖 QWERTY、T9 拼音、笔画九键、手写、数字键盘（含计算器）与悬浮键盘；语音输入由本地离线 streaming zipformer2 引擎承担，可选 FunAsr、火山引擎等在线 ASR 插件；预测文本由作者自设计的 Transformer 模型驱动。通过 Lua 插件市场扩展（颜文字、剪贴板同步等），支持 WebDAV 备份。要求 Android 9.0+，提供 F-Droid、APK 与源码构建三种获取途径。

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

- 内置五笔 86/98、拼音与混合方案，支持自定义方案导入
- 本地离线 ASR（streaming zipformer2）加在线 ASR 插件
- Transformer 预测文本模型本地运行
- Lua 插件市场与 WebDAV 备份/剪贴板同步

## 适用场景

- 在安卓上使用五笔为主、拼音兜底的中文输入
- 需要完全本地离线的语音输入与文本预测
- 通过方案市场和插件扩展输入法功能

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L22: An Android input method built on the Rime engine, designed for efficient Chinese text input with Wubi (五笔) and Piny
> L52: - **Voice-to-Text** - Local offline ASR (built-in streaming zipformer2 engine) plus online ASR plugins (FunAsr, Vol
> L53: - **AI Enhancement** - Transformer-based predictive text for faster input

## 星数曲线

```mermaid
xychart-beta
    title "ximeiorg/Xime 星数(近 26 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04"]
    y-axis "stars" 1255 --> 1502
    line [1310, 1321, 1275, 1358, 1371, 1379, 1383, 1386, 1385, 1391, 1393, 1399, 1404, 1409, 1413, 1422, 1425, 1432, 1442, 1455, 1458, 1462, 1468, 1473, 1478, 1482]
```

2026-11-01 1,310 → 2026-12-04 1,482（+172）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `8e256f014e09` · [字段定义](../../DATASET.md)*
