# loupistai/loupist

⭐ 85 · Rust · AGPL-3.0 · 推送 2026-12-07 · [GitHub](https://github.com/loupistai/loupist) · [官网](https://loupist.com) · 组织维护 · 中文 README

**面向投资者的开源 AI 研究桌面应用，本机保存研究记忆**

Loupist 是一个投资研究桌面应用（macOS Apple Silicon 与 Windows x64），读取财报与市场数据回答研究问题。其学习机制不训练模型，而是把每次研究所依据的来源、实体关系与公司笔记保存在本机文件夹（Sources/World/Lens），后续回答引用这些记忆并标注所用方法。答案中的每个数字链接到来源段落或计算式并由应用核对，Python 计算在离线 WASI 沙箱运行；支持定时简报任务。需用户自行接入 AI 账户或 API key，无账户、无服务器同步，无下单交易功能，AGPL-3.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 回答中的数字逐一回链来源段落并核对不一致项
- Sources/World/Lens 三类本机记忆跨会话复用，可暂停或重置
- 定时简报与研究任务在后台运行，重启后从菜单栏恢复
- run_python 在无网络无 shell 的 WASI 沙箱执行

## 适用场景

- 阅读上市公司财报并回答利润率变化等问题
- 让应用按日程自动生成标的简报
- 把投资判断原则教给应用并让它优先于学到的方法

## 场景标签

`知识库管理` `知识图谱` `金融量化` · 领域:知识与检索

## 证据(README 行号)

> L7: A research companion for investors, on your computer. It reads filings and market data, checks each figure it cites 
> L68: - **Your AI account.** Continue with ChatGPT or SuperGrok, or add an API key from Anthropic, OpenAI, Google Gemini,
> L133: Loupist is a Tauri 2 app: a Rust host that owns storage, credentials and permissions; a React and TypeScript inter

## 星数曲线

```mermaid
xychart-beta
    title "loupistai/loupist 星数(近 10 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 0 --> 93
    line [4, 6, 8, 9, 67, 78, 82, 83, 85, 85]
```

2026-11-25 4 → 2026-12-08 85（+81）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `0a16be7fc8d8` · [字段定义](../../DATASET.md)*
