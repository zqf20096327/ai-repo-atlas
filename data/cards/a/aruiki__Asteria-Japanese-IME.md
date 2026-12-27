# aruiki/Asteria-Japanese-IME

⭐ 17 · Rust · AGPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/aruiki/Asteria-Japanese-IME) · [官网](https://www.stemstudio.jp/asteria) · 个人维护

**面向 Windows 用户的本地 LLM 日语输入法：按上下文选汉字**

基于 Google 日本語入力（Mozc）开源转换引擎的 Windows 日语输入法：本地 LLM 读取前文，对同音词候选重新评分并给出首个候选。安装后经 Windows+Space 切换使用，操作方式与常规 IME 相同（Space 转换、Enter 确定）。转换引擎与 LLM 均在 PC 内运行，转换不经网络；LLM 不可用时回退到词典候选。AI 转换可在设置中开关，无 GPU 时以 CPU 轻量配置运行。AGPL-3.0 许可，Mozc 部分保持 BSD-3-Clause。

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

- 本地 LLM 读取前文决定首个转换候选，300 题同音词测试首次候选正确率 91%
- 打字错误与不切英字模式直接输入英文单词的转换支持
- 转换全程在 PC 内完成，不向服务器发送输入文本
- 无专用 GPU 时可用内建 GPU 或 CPU 轻量配置运行

## 适用场景

- 在 Windows 全部应用中按上下文转换同音词
- 在邮件和 Word 中直接用罗马字输入英文单词
- 不联网环境下使用日语 AI 转换

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5:  Google日本語入力（Mozc）ベースで、LLM（大規模言語モデル）が文脈を読んで漢字を選ぶ Windows の日本語入力。
> L121: LLM は PC の GPU で動きます。NVIDIA の GPU なら、インストーラーが高速化の部品も自動で入れます。専用の GPU がないノート PC などでは、内蔵 GPU で同じように動きます。GPU がまったくない P
> L125:  Asteria の設定画面の「変換」。AI 変換のオン・オフ、思考時間のつまみ、ライブ変換や打ち間違いの補正、候補に出すものが並ぶ

## 星数曲线

```mermaid
xychart-beta
    title "aruiki/Asteria-Japanese-IME 星数(近 8 点)"
    x-axis ["2026-10-31", "2026-12-12", "2026-12-15", "2026-12-18", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 2 --> 18
    line [3, 10, 12, 13, 14, 15, 16, 17]
```

2026-10-31 3 → 2026-12-27 17（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `b8fed14db902` · [字段定义](../../DATASET.md)*
