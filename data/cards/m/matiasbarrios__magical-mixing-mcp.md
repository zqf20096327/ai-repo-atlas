# matiasbarrios/magical-mixing-mcp

⭐ 18 · JavaScript · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/matiasbarrios/magical-mixing-mcp) · 个人维护

**让 AI agent 配置 Behringer/Midas 数字调音台的 MCP server**

基于 magical-mixers 通信引擎的 MCP server，面向 Behringer X Air/X32 与 Midas M Air/M32 系列数字调音台。AI agent 通过约 20 个工具完成通道命名、增益/幻象电源/均衡器设置、监听混音、DCA 分组、FX 加载与输出路由等操作；写入前经 setup_preview 预览、写入后逐一回读，覆盖场景/快照等破坏性操作前需用户确认。通过 OSC 协议与调音台通信，要求运行机器与调音台同处一个局域网且可访问互联网。无实体调音台时可运行内置虚拟设备。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 XR12/XR16/XR18/X18、MR12/MR18、X32/M32 系列调音台
- 写入前预览、写入后回读，覆盖/擦除场景前需用户确认
- signal_trace 工具追踪信号从输入到输出的路径并定位中断点
- 提供虚拟调音台（npm run x18/x32）供无硬件时测试

## 适用场景

- 演出前让 agent 按 rider 文件配置调音台场景
- 排查监听信号链路问题（如某通道在监听音箱无声）
- 用快照对比功能检查加载场景后的变化
- 无硬件时用虚拟设备开发调试

## 场景标签

 · 领域:专业音频/硬件控制

## 证据(README 行号)

> L5: Magical Mixing MCP lets an AI agent work with a Behringer or Midas X Air or X32 digital mixer. It takes on the tasks
> L13: The agent names and colors the channels, patches their sources and sets gain, phantom power, low cut, gate, compres
> L58: Any MCP client that runs local servers over stdio can use it. Most take a JSON entry like this one:

## 星数曲线

```mermaid
xychart-beta
    title "matiasbarrios/magical-mixing-mcp 星数(近 6 点)"
    x-axis ["2026-12-12", "2026-12-15", "2026-12-17", "2026-12-20", "2026-12-31", "2027-01-01"]
    y-axis "stars" 10 --> 19
    line [11, 15, 16, 17, 18, 18]
```

2026-12-12 11 → 2027-01-01 18（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `9ce35a31a9ae` · [字段定义](../../DATASET.md)*
