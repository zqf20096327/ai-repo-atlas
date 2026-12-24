# polza-ai/dsh-plugin-polza

⭐ 3 · TypeScript · MIT · 推送 2026-12-17 · [GitHub](https://github.com/polza-ai/dsh-plugin-polza) · [官网](https://polza.ai) · 组织维护

**DeepSeek Harness 插件：接入 Polza 290+ 模型、卢布计费**

面向 DeepSeek Harness 桌面应用的插件，通过 polza.ai 提供对 290+ 个模型（Anthropic、OpenAI、Google、DeepSeek、Qwen、Moonshot、Z.ai）的接入，以卢布计费。功能包括模型选择器分组与路由优先级设置、账户余额与消耗展示、会话费用按模型拆分统计、图片与视频生成（Media API）、俄语语音输入（GigaAM 云端识别）、以及 /polza 命令。兼容 DeepSeek Harness 0.2.x，插件 MIT 许可，安装后可替代默认 DeepSeek 官方账号为默认提供方。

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

- 接入 polza.ai 的 290+ 模型目录，价格以卢布标注，支持按厂商过滤与搜索
- 模型路由优先级设置与'流行/代码/低价'预设
- 会话消耗在卢布下按模型拆分展示，余额不足时提醒
- Media API 生成图片与视频（Nano Banana、FLUX、Seedance、Veo 等）

## 适用场景

- 在 DeepSeek Harness 中通过一个账号调用多家厂商模型
- 需要以卢布结算的俄罗斯用户使用 LLM 服务
- 查看每次会话的 token 消耗与费用明细
- 标注符合 152-ФЗ 数据处理的模型并按此过滤

## 场景标签

`模型网关` `视频生成` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L5:  290+ моделей Anthropic, OpenAI, Google, DeepSeek, Qwen, Moonshot, Z.ai — с оплатой в рублях через polza.ai.
> L16: В приложении DeepSeek Harness: **Плагины → Добавить плагин** → `@polza-ai/dsh-plugin-polza`, или в терминале:

## 星数曲线

```mermaid
xychart-beta
    title "polza-ai/dsh-plugin-polza 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-24"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-16 3 → 2026-12-24 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `fd2c91e2307a` · [字段定义](../../DATASET.md)*
