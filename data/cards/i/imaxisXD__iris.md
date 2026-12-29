# imaxisXD/iris

⭐ 126 · Rust · GPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/imaxisXD/iris) · [官网](https://iris.imabhishek.fyi/) · 个人维护

**Mac/Windows 离线本地 AI 语法检查与语气改写工具**

Iris 是一款菜单栏常驻的桌面应用，通过系统无障碍功能读取当前文本框，按键后对语法、拼写做修正或按 Professional/Friendly/Shorter/Clearer 等语气改写，用户确认后替换回去。模型在本地运行（Mac 用 MLX，Windows 用 GGUF），首次从 Hugging Face 下载后可完全离线，无账号无云端。内置三档模型按设备内存推荐，支持 Hindi/Hinglish 转英语、用户自定义语气与永不修改的词汇表。仅支持英语场景，部分应用会丢失格式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 模型完全本地运行，无账号、无云端、无追踪
- 通过无障碍功能直接作用于任意文本框，无需插件
- 内置三档模型按设备内存自动推荐，可选存放位置
- @提及、链接、代码等在送入模型前被摘除并还原

## 适用场景

- 写邮件和聊天时本地修正语法并保持个人语气
- 隐私要求高的环境下离线做语气改写
- 把 Hindi/Hinglish 写作翻译成英文并保留原文

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L19: - **Private by design.** The model runs on your computer. Your text is never sent anywhere: no account, no cloud, n
> L22: - **Trained for the job.** Iris's own models learned Fix and the tones from about 10,000 examples.
> L26: - **Free and open source**, under the GNU GPLv3 license.

## 星数曲线

```mermaid
xychart-beta
    title "imaxisXD/iris 星数(近 15 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 0 --> 138
    line [3, 34, 47, 65, 69, 75, 87, 96, 103, 109, 113, 115, 118, 126, 126]
```

2026-12-14 3 → 2026-12-29 126（+123）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `2fa5bddc24ff` · [字段定义](../../DATASET.md)*
