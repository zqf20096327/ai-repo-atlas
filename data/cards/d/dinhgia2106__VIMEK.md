# dinhgia2106/VIMEK

⭐ 20 · HTML · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/dinhgia2106/VIMEK) · [官网](https://vimek.vn) · 个人维护

**面向越南语用户的轻量离线 AI 输入法（Win/Android/iOS）**

由 GrazT 用 Rust 编写的越南语输入法，支持 Windows、macOS、Android 与 iOS。提供 Telex、VNI、WASD 游戏模式等五种输入方式，拼写检查不干扰英文单词，支持多种编码与文本转换、文本扩展、按应用记忆输入模式。AI 部分：无音调输入时在本地运行模型补全声调与分词（如 xinchao→xin chào），AI 包约 190 MB，首次开启时下载。软件为专有许可，个人非商用免费，商业用途需联系作者。macOS 包尚未发布，当前处于 alpha 阶段。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 五种输入方式：AI 补声调、Telex+AI、VNI+AI、Telex、VNI
- 本地离线 AI 建议（Windows x64 与 macOS Apple Silicon），AI 包约 190 MB
- 游戏模式下按键直通游戏，聊天中自动修正为越南语
- 支持 Unicode/TCVN3/VNI Windows 等编码与文本转换、文本扩展

## 适用场景

- 在 Windows 或 Android 上输入带声调的越南语
- 游戏中聊天仍能打出越南语字符
- 无音调输入依赖 AI 建议补全声调与空格

## 场景标签

 · 领域:输入法/桌面与移动工具

## 证据(README 行号)

> L5: A Vietnamese input method for Windows, macOS, Android and iOS, developed by GrazT.
> L15: - Five ways of typing: AI (type without marks, AI suggests them), Telex + AI, VNI + AI, Telex and VNI, with tones p
> L26: - AI suggestions for text typed without accents or spaces (`xinchao` → `xin chào`), running
> L73: VIMEK is developed and maintained by **GrazT**. It is proprietary software, licensed under the

## 星数曲线

```mermaid
xychart-beta
    title "dinhgia2106/VIMEK 星数(近 5 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-10", "2026-12-30", "2027-01-02"]
    y-axis "stars" 15 --> 21
    line [16, 18, 19, 20, 20]
```

2026-12-06 16 → 2027-01-02 20（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `97cd6687276c` · [字段定义](../../DATASET.md)*
