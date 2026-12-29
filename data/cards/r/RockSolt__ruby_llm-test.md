# RockSolt/ruby_llm-test

⭐ 17 · Ruby · MIT · 推送 2026-12-16 · [GitHub](https://github.com/RockSolt/ruby_llm-test) · 个人维护

**Ruby 应用测试中 stub RubyLLM 调用的 Gem**

面向使用 RubyLLM 库的 Ruby 应用提供测试工具：在测试环境中将 LLM 视为外部系统并对其调用进行 stub，使业务逻辑测试不发起真实 API 请求。支持以字符串、RubyLLM::Message 对象或 Hash（转 JSON）形式设定响应，多次调用可用 stub_responses 或 block 形式 with_responses 自动装配与清理；提供 requests/last_request/tool_classes 检查传入参数，默认禁用 LLM 调用并可用 with_llm_calls_enabled 或 enable/disable 方法临时开启。以 Gem 形式分发，加入 Gemfile 测试组使用。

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

- stub_response 支持字符串、Message 对象与 Hash（JSON）三种响应形式
- with_responses block 自动处理 stub 的装配与清理
- requests/last_request/tool_classes 可校验传给 LLM 的参数与工具
- 默认禁用 LLM 调用，提供临时开启机制且异常时自动恢复

## 适用场景

- 在 RSpec/minitest 中隔离 LLM 外部依赖、加速并稳定测试
- 校验应用传给 LLM 的参数与注册的工具是否正确
- 多次 LLM 调用的流程按序返回预设响应

## 场景标签

 · 领域:开发工具/测试

## 证据(README 行号)

> L8: How do you test your business logic when it interacts with large language models (LLMs)? From a testing point of vie
> L10: Part of the appeal of the RubyLLM library is that code using it does not need to know the specifics of provider API
> L46: RubyLLM::Models.singleton_class.prepend(RubyLLM::Test::ResolveWithTestProvider)

## 星数曲线

```mermaid
xychart-beta
    title "RockSolt/ruby_llm-test 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 16 --> 18
    line [17, 17]
```

2026-11-30 17 → 2026-12-29 17（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `dedf2b86e6bd` · [字段定义](../../DATASET.md)*
