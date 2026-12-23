# bee-san/Ciphey

⭐ 21,855 · Rust · MIT · 推送 2026-12-22 · [GitHub](https://github.com/bee-san/Ciphey) · 个人维护

**自动破解加密/编码/哈希的 CLI 工具：无需密钥即可还原明文**

Rust 编写的终端工具，粘贴密文后自动搜索解码链（多层嵌套的 Base64/hex/ROT13 等），在密钥与密码类型未知的情况下产出明文。内置 25 个解码器与破解器，A* 搜索按候选优先级尝试、Rayon 并行执行、结果缓存至本地 SQLite；候选明文经 LemmeKnow 识别 120+ 格式并标注身份。可作 Rust 库调用，另提供 MCP server 供 Claude Desktop、Kiro 等 AI 助手调用。预编译二进制覆盖三大平台，5 秒超时默认存在。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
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

- 25 种解码器/破解器，支持多层嵌套解码链自动搜索
- A* 搜索 + Rayon 并行 + SQLite 结果缓存
- LemmeKnow 识别 120+ 格式（token、IP、CTF flag 等）
- MCP server 提供 decode/decode_with/detect_plaintext/list_decoders 四个工具

## 适用场景

- CTF 比赛中拿到不明密文，快速还原明文与 flag
- 安全分析中识别一段可疑字符串的编码方式与内容类型
- 用正则 crib 限定已知 flag 前缀定向破解
- 让 AI 助手通过 MCP 直接调用解码能力

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L5:  Paste in text that's been encoded or encrypted. Ciphey works out how and hands you the plaintext.
> L197: `ciphey-mcp` is a Model Context Protocol server, so AI assistants such as Claude Desktop and Kiro can decode text 

## 星数曲线

```mermaid
xychart-beta
    title "bee-san/Ciphey 星数(近 26 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 21777 --> 21862
    line [21784, 21787, 21795, 21800, 21801, 21800, 21801, 21802, 21807, 21808, 21806, 21810, 21811, 21819, 21825, 21828, 21831, 21832, 21833, 21836, 21843, 21847, 21849, 21850, 21854, 21855]
```

2026-11-24 21,784 → 2026-12-23 21,855（+71）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `f7bc3b91f0ad` · [字段定义](../../DATASET.md)*
