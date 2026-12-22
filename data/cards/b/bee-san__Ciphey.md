# bee-san/Ciphey

⭐ 21,854 · Rust · MIT · 推送 2026-12-21 · [GitHub](https://github.com/bee-san/Ciphey) · 个人维护

**自动解密/解编码/破解哈希的 CLI：无需密钥与密码类型**

Rust 编写的终端工具：输入被编码或加密的文本，自动搜索解码器链并输出明文，无需用户提供密钥或密码类型。内置 24 种解码器/破解器（Base64/32/58/91/65536、hex、Morse、Caesar/ROT13、Vigenère 自推密钥等），用 A* 搜索优先尝试最有希望的链，Rayon 并行解码，结果缓存于本地 SQLite。候选明文经 LemmeKnow 识别 120+ 格式并标注用途。可作为 Rust 库使用，另提供 MCP server 供 AI 助手调用；支持正则 crib 与词表两种接受条件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 5.0 天,年发版 1,50 位贡献者
- 涨星:近 1 天 **+3**(自 20261016 起算)
- 下载:GitHub Release 附件 累计 1,067(30 个 release)
- 平台:WINDOWS / MACOS / LINUX · 协议:MCP

## 能力要点

- 24 种编码/密码解码器，支持多层嵌套链式自动搜索
- A* 搜索 + Rayon 并行 + SQLite 结果缓存
- 候选明文经 LemmeKnow 识别 120+ 格式（IP、token、CTF flag 等）
- 提供 ciphey-mcp MCP server，含 decode/decode_with/detect_plaintext/list_decoders 四个工具

## 适用场景

- CTF 中拿到未知编码/加密字符串时自动还原明文
- 脚本里批量解码多层嵌套的编码数据
- 让 AI 助手通过 MCP 调用 Ciphey 解码文本
- 作为 Rust 库在代码中调用单个解码器或明文检测

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5:  Paste in text that's been encoded or encrypted. Ciphey works out how and hands you the plaintext.
> L92: Ciphey doesn't need to be told what it's looking at. It searches chains of decoders (Base64 inside hex inside ROT13
> L197: `ciphey-mcp` is a Model Context Protocol server, so AI assistants such as Claude Desktop and Kiro can decode text 

## 星数曲线

```mermaid
xychart-beta
    title "bee-san/Ciphey 星数(近 25 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22"]
    y-axis "stars" 21777 --> 21861
    line [21784, 21787, 21795, 21800, 21801, 21800, 21801, 21802, 21807, 21808, 21806, 21810, 21811, 21819, 21825, 21828, 21831, 21832, 21833, 21836, 21843, 21847, 21849, 21850, 21854]
```

2026-11-23 21,784 → 2026-12-22 21,854（+70）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `5df394557639` · [字段定义](../../DATASET.md)*
