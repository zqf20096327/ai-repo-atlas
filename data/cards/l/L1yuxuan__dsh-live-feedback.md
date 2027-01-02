# L1yuxuan/dsh-live-feedback

⭐ 4 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/L1yuxuan/dsh-live-feedback) · [官网](https://github.com/L1yuxuan/dsh-live-feedback#readme) · 个人维护 · 中文 README

**给 DeepSeek Harness 用户的运行中任务实时监督反馈插件**

面向 DeepSeek Harness（DSH）的插件：主代理运行长任务时，用户在原生输入框按 Enter 即可插话，由独立监督模型即时给出继续/纠偏/叫停三种判断，并可将纠偏约束注入后续轮次；支持询问进度的等待安抚与阶段同步、最多 10 条追加通知、反馈记录搜索与跨重启持久化。按服务商价格按调用计费，监督调用 700 maxTokens/45 秒超时。安装方式为 DSH 插件管理添加本地目录或 plugin_manager 安装，要求 DSH >=0.2.3。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 运行中 Enter 即时插话，监督员输出 continue/adjust/stop 三种判断
- 纠偏约束由宿主动态注入当前轮次，可抢先取消过时旧稿
- 完成后追加通知最多 10 条，按阶段节点逐条送达并持久化
- 反馈记录全量保存到 DSH durable storage，重启后恢复

## 适用场景

- 长任务运行中插话纠偏，不用等主代理跑完旧方向
- 约定“修好后告诉我”，按阶段收到结果通知
- 翻阅和搜索历史会话的全部监督反馈记录

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: 给 DeepSeek Harness（DSH）的运行中任务加一位**独立的实时监督员**：主代理还在执行长工具或长回复时，你不用等它，直接在原生输入框里插话，就会立刻收到一条监督反馈；监督员同时判断该 **继续、纠偏还是叫停**。你
> L109: - **不是免费本地规则。** 每次被接受的运行中 steer 会额外发起一次 `ctx.llm.stream`，复用 `agent.model.current()` 的 provider/model，`maxTokens: 7

## 星数曲线

```mermaid
xychart-beta
    title "L1yuxuan/dsh-live-feedback 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-02"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-30 4 → 2027-01-02 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `d01eb01564a6` · [字段定义](../../DATASET.md)*
