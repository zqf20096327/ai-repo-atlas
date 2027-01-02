# danieltyukov/aispice

⭐ 15 · Rust · MIT · 推送 2026-12-30 · [GitHub](https://github.com/danieltyukov/aispice) · [官网](https://danieltyukov.github.io/aispice/) · 个人维护

**模拟混合信号电路 AI agent：改图、仿真、调参到通过规格**

以 Rust 编写的模拟电路 AI agent：读取文件夹中的 LTspice `.asc` 原理图，用户用自然语言描述改动，agent 读取电路、编辑、运行仿真并对照规格表返回结果。支持 ngspice（默认）、LTspice、Xyce、Spectre 四种仿真器，可在工艺/电压/温度各角点做规格检查、蒙特卡洛与参数优化；在 IHP SG13G2 开放 PDK 上设计晶体管级电路块、生成版图并运行 DRC/LVS。提供桌面应用、CLI 与 MCP 服务器三种形态，keys 存入系统钥匙串，需要 Rust 1.88+ 编译安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CLI 可在 CI 中跑规格检查，规格不通过退出码为 1
- 支持 ngspice、LTspice、Xyce、Cadence Spectre 四种仿真器
- IHP SG13G2 PDK 上六种 IC 模板（电流镜/OTA/比较器/带隙/LDO 等）逐角点验证
- 经 MCP 服务器把同一套工具暴露给任意 MCP 客户端

## 适用场景

- 用自然语言调整滤波器参数并自动仿真验证
- 在 CI 中像测代码一样对电路跑规格与角点检查
- 在开放 PDK 上生成晶体管级电路块并跑 DRC/LVS
- 把电路工具接入 Claude Code 等 MCP 客户端

## 场景标签

`编码 Agent` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3:  An AI agent for analog circuits: it edits schematics, simulates them, measures the results and sizes parts until yo
> L20: aispice works on the circuit schematics in a folder. It stores them in LTspice's `.asc` format so LTspice can open 
> L63: aispice keys set anthropic          # paste the key; it goes into the OS keychain

## 星数曲线

```mermaid
xychart-beta
    title "danieltyukov/aispice 星数(近 5 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-28", "2027-01-01", "2027-01-02"]
    y-axis "stars" 10 --> 15
    line [11, 12, 13, 14, 14]
```

2026-12-09 11 → 2027-01-02 14（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `a642c0a1df3e` · [字段定义](../../DATASET.md)*
