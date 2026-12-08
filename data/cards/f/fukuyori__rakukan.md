# fukuyori/rakukan

⭐ 46 · Rust · MIT · 推送 2026-12-05 · [GitHub](https://github.com/fukuyori/rakukan) · 个人维护

**Windows 向けローカル LLM 日本語 IME（かな漢字変換）**

Windows の TSF（Text Services Framework）として動作する日本語 IME。ローカルで動く小型 LLM（jinen モデル、llama.cpp ベース）と Mozc 系辞書を組み合わせてかな漢字変換を行い、ライブ変換・範囲指定変換・数値保護・ユーザー辞書学習などの機能を提供する。TSF DLL と変換エンジンを別プロセスに分離し、engine DLL を CPU / Vulkan / CUDA で切り替え可能。開発途中のプロトタイプであり、インストールにより Windows の動作が不安定になる可能性があると README に明記されている。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | `idea` | |

## 能力要点

- ローカル小型 LLM（jinen）+ Mozc 系辞書によるかな漢字変換
- ライブ変換・範囲指定変換・記号位置でのブロック分割変換
- TSF DLL と engine-host の別プロセス構成、CPU/Vulkan/CUDA DLL を設定で切り替え
- ユーザー辞書・学習履歴による候補優先順位の調整

## 适用场景

- ローカル LLM を使った日本語かな漢字変換を試したい
- LLM 変換・ライブ変換・TSF 実装を実機で検証したい
- 数字やアルファベットを壊さない入力保護が欲しい

## 场景标签

 · 领域:操作系统/输入法工具

## 证据(README 行号)

> L10: Windows 向け日本語 IME。
> L14: rakukan は、ローカルで動く小型 LLM と Mozc 系辞書を組み合わせ、従来のかな漢字変換とは少し違う候補の出し方を試すための実験的な IME です。入力中の読みから候補を先読みするライブ変換、数字やアルファベットを壊さ

## 星数曲线

```mermaid
xychart-beta
    title "fukuyori/rakukan 星数(近 6 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-15", "2026-11-18", "2026-11-26", "2026-12-08"]
    y-axis "stars" 41 --> 48
    line [42, 43, 46, 47, 46, 46]
```

2026-11-08 42 → 2026-12-08 46（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `76f715cf89bb` · [字段定义](../../DATASET.md)*
