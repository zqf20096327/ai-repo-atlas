# dinhgia2106/VIMEK

⭐ 19 · Rust · NOASSERTION · 推送 2026-12-09 · [GitHub](https://github.com/dinhgia2106/VIMEK) · [官网](https://dinhgia2106.github.io/VIMEK/) · 个人维护

**Windows/macOS 越南语输入法，带离线 AI 声调建议**

用 Rust 编写的越南语输入程序，覆盖 Telex、VNI 两种打字方式，并提供 AI 模式：用户输入无符号文本时在本地给出声调与分词建议（如 xinchao→xin chào）。功能含拼写检查（不改动英文单词）、新旧声调位置、多编码转换（Unicode/TCVN3/VIQR）、文本扩展、按应用记忆输入模式、游戏模式下按键直达游戏后再补正文本。从网站或 GitHub Releases 下载运行，亦可从源码构建；当前为 alpha，未签名。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 五种打字方式：AI、Telex+AI、VNI+AI、Telex、VNI
- AI 建议在本机运行（Windows x64 与 macOS Apple Silicon），可选 ONNX 本地构建与 OmniIME 模型包
- 游戏模式：按键直达游戏，聊天时自动补正为越南语
- 支持 Unicode/TCVN3/CP1258/VNI Windows 等编码转换与文本扩展

## 适用场景

- 在 Windows/macOS 上用 Telex/VNI 输入越南语
- 无声调输入时让 AI 自动补全声调与空格
- 玩游戏时保持 W/A/S/D 操作并在聊天中输入越南语
- 在多编码（TCVN3/VIQR 等）间转换越南语文本

## 场景标签

 · 领域:输入法/桌面工具

## 证据(README 行号)

> L5: A Vietnamese input method for Windows and macOS, developed by GrazT.
> L15: - Five ways of typing: AI (type without marks, AI suggests them), Telex + AI, VNI + AI, Telex and VNI, with tones p
> L26: - AI suggestions for text typed without accents or spaces (`xinchao` → `xin chào`), running

## 星数曲线

```mermaid
xychart-beta
    title "dinhgia2106/VIMEK 星数(近 4 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-10", "2026-12-11"]
    y-axis "stars" 15 --> 20
    line [16, 18, 19, 19]
```

2026-12-06 16 → 2026-12-11 19（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `d1cc5be7bcc7` · [字段定义](../../DATASET.md)*
