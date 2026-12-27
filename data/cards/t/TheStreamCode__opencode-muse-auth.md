# TheStreamCode/opencode-muse-auth

⭐ 18 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/TheStreamCode/opencode-muse-auth) · [官网](https://www.npmjs.com/package/opencode-muse-auth) · 个人维护

**opencode 插件：用 Meta Muse Code 订阅设备登录获取模型访问**

面向 opencode 用户的插件，为内置 meta provider 注册 Muse Code 订阅登录方式：在 /connect 内执行 Meta 设备码交换（RFC 8628），经 Model API 换取订阅推理密钥，无需复制 API key。V2 插件 API 下通过本地回环 wire adapter 改写请求，处理工具名冲突与 Meta 拒绝的参数。凭证存于 opencode auth store，OAuth token 不落盘。限制：需有效 Muse Code 订阅，为非官方实验性项目，Meta 可能拒绝或限制该用途。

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

- Meta 设备码登录（RFC 8628），无需 API key 与第三方 CLI
- 本地回环 wire adapter 处理工具名别名与参数规范化
- 凭证存储于 opencode auth store，OAuth token 不写盘
- 流参数与 oh-my-pi 发布行为兼容

## 适用场景

- 在 opencode 中用 Muse Code 订阅调用 muse-* 模型
- 避免为 Meta 模型单独管理 API key
- 通过本地适配器解决工具声明兼容问题

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L9: opencode plugin that registers the **Muse Code subscription** login method for the built-in `meta`
> L10: provider: no API key to copy, no third-party CLI to install. On the V2 plugin API it also routes
> L66: - opencode 2.2.4 or newer for inference through the adapter (the V2 plugin module shape; 2.2.0

## 星数曲线

```mermaid
xychart-beta
    title "TheStreamCode/opencode-muse-auth 星数(近 5 点)"
    x-axis ["2026-11-28", "2026-12-17", "2026-12-19", "2026-12-25", "2026-12-27"]
    y-axis "stars" 13 --> 19
    line [14, 15, 16, 18, 18]
```

2026-11-28 14 → 2026-12-27 18（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `1f4e72276fbe` · [字段定义](../../DATASET.md)*
