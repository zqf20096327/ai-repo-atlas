# RA-CONSULTING/Aureon-OS

⭐ 40 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/RA-CONSULTING/Aureon-OS) · [官网](https://aureonzorzatechnologies.pl) · 组织维护

**自带 7B 模型的自主交易/认知操作系统，零外部 LLM API**

自称'主权 AI 操作系统'的 Python/Node 项目，内嵌 Aureon-7B（HF: GaryLeckey/aureon-7b）与 HNC-v2 模型，运行 46-organ 监督进程、MCP 只读端点与四交易所执行路由（Capital.com/Kraken/Alpaca/Binance）。安装通过 git clone 后运行 install.sh --smoke 做离线守护冒烟（不读 .env、不下单），配置完整交易所密钥后可启动实盘。README 注明 Windows 冒烟尚未实测、无交易业绩记录。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 内置 Aureon-7B LoRA + HNC-v2 模型，声明不调用外部 LLM API
- 提供 install.sh --smoke 守护冒烟：离线适配器、禁用真实订单
- 只读 MCP 公开端点对 stage 3/4 下单路径做围栏隔离
- 双密钥治理的四交易所执行路由

## 适用场景

- 在本地克隆并以离线冒烟模式评估该运行时
- 配置交易所密钥后运行自主交易执行路由
- 通过本地 MCP 端点做只读接入

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L7: **The sovereign AI operating system for autonomous cognition, planetary/HNC deep reasoning, self-evolving code, and 
> L28: Aureon OS is **Production Ready** — complete with its built-in sovereign Aureon 7B + HNC v2 LLM, 46-organ runtime, 
> L120: Aureon OS is engineered as a **fully sovereign, live-armed autonomous organism** that runs 100% on its own in-hous

## 星数曲线

```mermaid
xychart-beta
    title "RA-CONSULTING/Aureon-OS 星数(近 2 点)"
    x-axis ["2026-12-04", "2027-01-02"]
    y-axis "stars" 39 --> 41
    line [40, 40]
```

2026-12-04 40 → 2027-01-02 40（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 low · 依据 README sha `8ece6fc8057b` · [字段定义](../../DATASET.md)*
