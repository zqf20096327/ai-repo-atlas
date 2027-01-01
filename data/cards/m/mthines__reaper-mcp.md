# mthines/reaper-mcp

⭐ 59 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/mthines/reaper-mcp) · [官网](https://reaper-mcp.vercel.app) · 个人维护

**让 AI 在 REAPER 内测量并实时混音的 MCP 服务器**

面向 REAPER 6+ 用户的 MCP 服务器：在 Claude Code 中用自然语言描述听感，AI 读取轨道的 LUFS、true peak、频谱、立体声相关性与 crest factor，调用用户已安装的插件做出调整，并再次测量验证，每步保存前后快照。记忆层 LoreKit 记录插件知识与修正教训，内置只读插件库可由社区贡献扩展；无 LoreKit 时仍可混音，仅不保留跨会话记忆。安装依赖 Node.js 20+，提供 install.sh 脚本与 ReaPack 两种途径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 先测量后调整：LUFS/频谱/立体声/动态指标前后对比
- 使用用户已安装的插件，未知插件先研究并写入记录再用
- 每次变更保存前后快照，可一键 A/B 对比
- LoreKit 记忆层跨项目保留插件知识与教训，可本地模式运行

## 适用场景

- 用自然语言让 AI 完成 gain staging、人声链、母带处理
- 对当前混音做只读的量化分析与修改建议
- 让 AI 记住个人插件使用习惯与修正偏好

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: reaper-mcp — Mix by asking. Type what you hear and an AI mix engineer inside your REAPER session does it.
> L8: **Type what you hear. It measures, decides and makes the change live in your REAPER session.**

## 星数曲线

```mermaid
xychart-beta
    title "mthines/reaper-mcp 星数(近 11 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-13", "2026-12-16", "2026-12-19", "2026-12-22", "2026-12-26", "2027-01-01"]
    y-axis "stars" 44 --> 60
    line [45, 46, 48, 49, 50, 51, 52, 53, 55, 57, 59]
```

2026-12-03 45 → 2027-01-01 59（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `00933bab2b3c` · [字段定义](../../DATASET.md)*
