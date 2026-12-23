# Kame696/kame-api-rotation-for-agent-zero

⭐ 31 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/Kame696/kame-api-rotation-for-agent-zero) · [官网](https://github.com/Kame696/kame-api-rotation-for-agent-zero) · 个人维护

**为 Agent Zero 提供 API key 轮换的插件，聚合多 key 应对限流**

Agent Zero 的插件，将同一提供商的多个 API key（可跨项目/账号）填入同一字段组成一个池，遇 429 或配额耗尽时立即切换到下一个可用 key，并按 provider 返回的 retryDelay 精确休眠；回复延迟或中断时在其他 key 或备用模型上重发竞速。提供 /kame 系列 chat 命令、API Rotation 状态页与事件日志，日志仅使用 key 指纹、不输出明文，无遥测。要求 Agent Zero v1.14+ 或 V2 线，无额外依赖，卸载前需执行 /kame-keys undo。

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

- 多 key/项目/账号合成一个池，429 时按 provider 指示的等待时长轮换
- 延迟或中途静默的回复在另一 key 或下一模型重发竞速
- /kame-keys、/kame-quota、/kame events 等 chat 命令与 API Rotation 状态页
- 日志与页面只显示匿名指纹，无遥测、无自身网络调用

## 适用场景

- 免费 API 配额频繁用尽，想把多个项目的 key 合成一个池用
- Agent 运行中被 429 打断，需要自动切换到健康 key
- 想查看每次回复用了哪个模型/key 以及等待原因

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L17: KAME puts many API keys and models into one pool, so rate limits and quota errors never stop your agent. Free, zero
> L65: |**Needs**|Agent Zero v1.14+ or the V2 line — nothing else, no extra package|
> L152: |🤝 **Delegated execution**|Agent Zero makes the call; KAME picks the key and binds to A0's model layer by shape, s

## 星数曲线

```mermaid
xychart-beta
    title "Kame696/kame-api-rotation-for-agent-zero 星数(近 8 点)"
    x-axis ["2026-11-24", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-12", "2026-12-14", "2026-12-17", "2026-12-23"]
    y-axis "stars" 24 --> 32
    line [25, 26, 27, 28, 29, 30, 31, 31]
```

2026-11-24 25 → 2026-12-23 31（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `33570af72965` · [字段定义](../../DATASET.md)*
