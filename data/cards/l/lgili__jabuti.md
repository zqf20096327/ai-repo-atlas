# lgili/jabuti

⭐ 3 · Rust · MIT · 推送 2026-12-16 · [GitHub](https://github.com/lgili/jabuti) · [官网](https://lgili.github.io/jabuti/) · 个人维护

**本地优先的个人财务与投资记账应用，数据留在自己设备上**

面向巴西用户的个人财务与投资管理应用，支持 Mac、Windows、Linux、Android 与 iPhone。功能覆盖 Open Finance 银行同步（经 Meu Pluggy）、OFX/CSV 对账单导入、B3 投资头寸与收益计算、月度卖出税与个税申报底稿、预算与订阅提醒、股票筛选器。数据存于单个本地 SQLite 文件，无自有账号与服务器；手机端经 Wi-Fi 用 Noise 协议与电脑同步。AI 部分提供内置只读 MCP 服务器接入 Claude Desktop 等，应用内助手可用自备 Claude API key 或本地 Ollama。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置只读 MCP 服务器，Claude 等 assistant 可按受控级别读取财务数据
- 应用内 AI 助手支持自备 Claude API key 或本地 Ollama（如 qwen3）
- Open Finance 银行同步、B3 对账单导入与个税（IR）底稿生成
- 本地 SQLite 存储、系统钥匙串保存银行凭据、无账号无分析上报

## 适用场景

- 把银行账户、信用卡和 B3 投资集中在一个本地应用里管理
- 生成个税申报所需的资产与月度卖出税底稿
- 通过 Claude 或本地 Ollama 用自然语言查询自己的财务数据
- 手机与电脑在局域网内直连同步账目

## 场景标签

 · 领域:个人财务/投资管理

## 证据(README 行号)

> L3: **Local-first money & investments app with your own AI — Mac, Windows, Linux, Android and iPhone.**
> L55: - **Your own AI, read-only.** A built-in MCP server
> L79: - Everything lives in one SQLite file on your computer

## 星数曲线

```mermaid
xychart-beta
    title "lgili/jabuti 星数(近 2 点)"
    x-axis ["2026-12-24", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-24 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `65d442b219d6` · [字段定义](../../DATASET.md)*
