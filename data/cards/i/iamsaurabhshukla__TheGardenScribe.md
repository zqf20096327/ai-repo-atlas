# iamsaurabhshukla/TheGardenScribe

⭐ 3 · Rust · 推送 2026-12-31 · [GitHub](https://github.com/iamsaurabhshukla/TheGardenScribe) · 个人维护

**Windows 本地离线语音听写工具，印地语/英语转文字**

面向 Windows 的离线听写应用：语音在本机识别，停止后文字自动输入到当前焦点应用。支持印地语与英语双模型同时运行，可通过 vocabulary.txt 为印地语语音保留英文词条；快捷键启停、托盘常驻、右键取消，识别全程本地执行无云端依赖。分发方式为 GitHub Actions 预编译 x64 安装包（含可选代码签名与模型许可审计门控），也提供源码构建路径（Rust + VS C++ Build Tools + NSIS）。项目声明尚未编译测试，1000 项检查清单 0 项通过。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 印地语与英语模型同时运行的本地识别
- 识别结果直接键入当前焦点应用
- vocabulary.txt 自定义词条机制
- GitHub Actions 预编译 Windows x64 安装包与可选代码签名

## 适用场景

- 在 Windows 上离线将印地语/英语语音转为文字输入
- 无网络或注重隐私的环境下进行语音听写
- 印地语口述中夹杂英文术语的场景

## 场景标签

`语音识别` · 领域:感知与多模态

## 证据(README 行号)

> L3: Offline Windows dictation in Hindi and English. Speech is recognized locally on your PC, and committed words are typ
> L24: - **Languages:** Hindi and English models run together. List English terms to keep inside Hindi speech in `%APPDATA

## 星数曲线

```mermaid
xychart-beta
    title "iamsaurabhshukla/TheGardenScribe 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `14c6a59afe35` · [字段定义](../../DATASET.md)*
