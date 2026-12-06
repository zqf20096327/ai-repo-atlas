# iamaamir/pi-bifrost

⭐ 83 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/iamaamir/pi-bifrost) · [官网](https://iamaamir.github.io/pi-bifrost/) · 个人维护

**为 Pi 编码代理按任务自动路由选择模型的扩展**

Pi 的扩展包：在每条消息发送前，按任务复杂度、价格、速度或上下文长度从用户允许的模型列表中自动选择模型，减少手动切换。机制包括命名分层（tier，如 quick/general）、作为额外 AI 调用的分类器、本地路由缓存、`/bifrost` 系列检查与控制命令，以及用量/计费拒绝时的 provider 暂停与重试策略。提供独立 Router SDK，其他应用可在不运行 Pi 的情况下获得路由决策；另带 configure-bifrost 技能以自然语言生成配置。隐私方面缓存会保存提示词的简化词，敏感场景可关闭分类器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按复杂度/价格/速度/上下文长度在允许的模型池内自动选路
- 独立 Router SDK：无需 Pi、API key 或网络即可离线预览路由决策
- describe-the-goal 配置技能：审批式原子写入配置文件
- provider 暂停、重试与本地缓存等可靠性机制

## 适用场景

- 编码代理中让简单消息走便宜快速模型、复杂任务走更强模型
- 管理多 provider 模型池并在计费/限流时自动切换
- 用自然语言描述工作流生成路由配置

## 场景标签

`编码 Agent` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L9: Pi-Bifrost chooses a suitable model for each message from the models you allow, so you spend less time selecting and
> L15: Use Bifrost's routing engine without running Pi. Other applications can give Bifrost their model inventory and conf
> L28: pi install npm:pi-bifrost

## 星数曲线

```mermaid
xychart-beta
    title "iamaamir/pi-bifrost 星数(近 12 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-11", "2026-11-14", "2026-11-15", "2026-11-19", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-06"]
    y-axis "stars" 74 --> 85
    line [75, 78, 79, 81, 83, 82, 83, 84, 83, 84, 83, 83]
```

2026-11-06 75 → 2026-12-06 83（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `34db9f9b17fb` · [字段定义](../../DATASET.md)*
