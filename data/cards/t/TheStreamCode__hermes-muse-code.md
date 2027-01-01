# TheStreamCode/hermes-muse-code

⭐ 12 · Python · MIT · 推送 2026-12-25 · [GitHub](https://github.com/TheStreamCode/hermes-muse-code) · [官网](https://github.com/TheStreamCode/hermes-muse-code/releases/latest) · 个人维护

**让 Hermes Agent 用 Muse Code 订阅调用 Meta 模型的 provider 插件**

Hermes Agent 的 provider 插件，通过 Meta 设备码登录（RFC 8628）绑定 Muse Code 订阅，本地铸造并缓存推理密钥，无需手工 API key。注册 muse-code provider，经仅监听 127.0.0.1 的回环适配器转发至 api.meta.ai，重命名冲突的工具声明并规范 Responses 参数；模型列表取自账户实时目录。标注为非官方实验性项目，Meta 可能拒绝非 Muse Code 客户端并冻结账号；仅依赖 Python 3.11+ 与 Hermes >=0.23.0，运行时零第三方依赖。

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

- Meta 设备码登录，密钥仅存本地缓存，OAuth token 不落盘
- 回环适配器重命名冲突工具声明并规范化 Responses 参数
- 模型列表来自账户实时目录，新模型无需更新插件
- 纯标准库实现，仅依赖 Hermes 宿主

## 适用场景

- 用 Muse Code 订阅在 Hermes Agent 中直接对话 Meta 模型
- 在模型选择器中自动出现账户可用的新模型
- 本地适配器处理工具声明冲突与参数规范化

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L9: Provider plugin for Hermes Agent that signs in with
> L52: - Registers a `muse-code` provider over the Responses API (the bundled Meta provider's wire, so
> L75: - Hermes Agent `>= 0.23.0` with model-provider plugin discovery.

## 星数曲线

```mermaid
xychart-beta
    title "TheStreamCode/hermes-muse-code 星数(近 7 点)"
    x-axis ["2026-10-27", "2026-10-30", "2026-11-06", "2026-12-10", "2026-12-25", "2026-12-30", "2027-01-01"]
    y-axis "stars" 4 --> 13
    line [5, 6, 5, 10, 11, 12, 12]
```

2026-10-27 5 → 2027-01-01 12（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `27285a976345` · [字段定义](../../DATASET.md)*
