# cfscewed/kicad-agent

⭐ 12 · Python · 推送 2026-12-29 · [GitHub](https://github.com/cfscewed/kicad-agent) · 个人维护

**用本地 LLM 将电路板描述转为 KiCad 原理图与布线 PCB**

以本地 LLM（经 llama.cpp 运行的 Qwen）驱动的代理工具：读取电路板描述，将其拆分为模块逐个设计，应用板级规则、布局并布线，最终保存 KiCad 9 工程至 NAS 与 Forgejo。仓库按运行位置划分组件：代理主体、元器件服务器（库搜索、符号/封装生成、DigiKey BOM 编号）、Freerouting 自动布线安装、KiCad CI 容器与网页版 brief 生成器。安装依赖多机环境（LLM-Machine、cnat 服务器、可选 Windows 工作机）与 SSH/Docker 配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地 LLM 生成原理图并完成布局布线，保存 KiCad 9 工程
- parts-server 提供 MCP+OpenAPI 元器件服务，含从数据手册生成缺失符号/封装
- Freerouting 自动布线与 KiCad CI 容器（ERC/DRC/Gerber/BOM 输出）
- 提供重新布板、泪滴添加、设计评审、BOM 补全等 Python 脚本

## 适用场景

- 从一句话电路板描述自动生成可制造的 KiCad 工程
- 在局域网内多机协作跑代理、元器件服务与自动布线
- 为 Forgejo Actions 建立 KiCad CI 流水线产出 Gerber 与 BOM

## 场景标签

`代码生成` · 领域:编码与开发

## 证据(README 行号)

> L3: Turns a board description into a KiCad 9 schematic and PCB, using a local LLM (Qwen through llama.cpp). It splits th
> L11: |`agent/`|LLM-Machine|The agent: planning, module design, board rules, layout step, saving|

## 星数曲线

```mermaid
xychart-beta
    title "cfscewed/kicad-agent 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-12-30 11 → 2027-01-02 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `84d3c8946366` · [字段定义](../../DATASET.md)*
