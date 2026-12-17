# iamaamir/pi-bifrost

⭐ 85 · TypeScript · MIT · 推送 2026-12-15 · [GitHub](https://github.com/iamaamir/pi-bifrost) · [官网](https://iamaamir.github.io/pi-bifrost/) · 个人维护

**为 Pi 编码助手按任务复杂度/价格/速度自动选择模型的扩展**

Pi-Bifrost 是 Pi 的模型路由扩展：在用户发送消息前，从允许的模型列表中为每条消息选择合适的模型，按层级（tier）组织模型组，可用分类器（一次额外 AI 调用）决定层级。提供 Router SDK 供不运行 Pi 的应用调用路由引擎；支持 /bifrost 系列命令检查与控制路由、本地缓存路由决策、按配置暂停失败模型与重试。安装方式为 pi install npm 包，MIT 许可。注意隐私章节说明分类器默认开启，缓存会保存提示词的简化词条。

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

- 按任务复杂度、价格、速度或上下文长度路由每条消息
- Router SDK 可脱离 Pi 独立使用，返回可检查的路由决策
- 提供 configure-bifrost 技能，可用自然语言描述目标生成配置
- 失败模型本地记录、供应商级暂停与一次性重试机制

## 适用场景

- 在 Pi 中按消息难度自动在快/便宜与强模型间切换
- 为其他应用接入 Bifrost 的路由引擎获取路由建议
- 用自然语言描述工作流让 agent 生成路由配置

## 场景标签

`模型网关` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L9: Pi-Bifrost chooses a suitable model for each message from the models you allow, so you spend less time selecting and
> L15: Use Bifrost's routing engine without running Pi. Other applications can give Bifrost their model inventory and conf
> L28: pi install npm:pi-bifrost

## 星数曲线

```mermaid
xychart-beta
    title "iamaamir/pi-bifrost 星数(近 13 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-26", "2026-11-28", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-16", "2026-12-17"]
    y-axis "stars" 81 --> 86
    line [83, 82, 83, 84, 83, 84, 83, 84, 82, 83, 84, 85, 85]
```

2026-11-18 83 → 2026-12-17 85（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `43ccb7f75fef` · [字段定义](../../DATASET.md)*
