# modelgo/dsh-modelgo-provider

⭐ 787 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/modelgo/dsh-modelgo-provider) · [官网](https://modelgo.ai/?utm_source=dsh-market&utm_medium=sponsorship&utm_content=market_first_plugin&campaign_id=dsh-market&ad_group_id=market_first_plugin) · 组织维护 · 中文 README

**在 DSH 中一键接入 ModelGo 模型的插件**

DeepSeek Harness (dsh) 的 ModelGo 模型提供方插件：安装后在设置页粘贴 mgk_ 开头的 API key，即可在 DSH 的模型选择器中使用 ModelGo 分组下的聊天模型。功能包括按厂商分组管理模型（开关/搜索/重命名）、自检诊断（版本、网络、key、模型列表、协议）、会话内图像生成（默认关闭、按次计费）、逐轮费用估算与按日/模型/厂商汇总的 Usage 仪表盘（保留 90 天记录）。key 经校验后存于 DSH 凭据存储，无头场景可用环境变量。要求 DSH 0.2.x–0.3.x，0.2.3 起需 Node.js 24.x/26+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 安装后在 DSH 模型选择器新增 ModelGo 分组，一个 key 覆盖多厂商模型
- Self-check 页逐项检查 DSH 版本、网络、key、模型列表与协议，不调用模型
- 逐轮显示估算成本，Usage 仪表盘按日/模型/厂商/会话汇总（保留 90 天）
- 会话内图像生成，生成文件保存本机且不自动删除

## 适用场景

- 在 DSH 对话中通过一个 key 切换使用 ModelGo 托管的多种模型
- 按折扣与峰时价格对比挑选模型并追踪调用成本
- 在无头/脚本环境中通过环境变量配置 key 运行

## 场景标签

`模型网关` `图像生成` · 领域:Agent 开发

## 证据(README 行号)

> L18: ModelGo model provider for DeepSeek Harness (dsh): adds ModelGo models to the DSH model picker. Install it, paste a
> L35: Requires DSH `>=0.2.1-rc.1 <0.4.0` (0.2.x and 0.3.x); CI runs the plugin on 0.2.1-rc.2, 0.2.2-rc.1, 0.2.2-rc.5, 0.2
> L67: |**Use ModelGo models in DSH**|Adds a ModelGo group to the model picker, with the chat models your key may use.|

## 星数曲线

```mermaid
xychart-beta
    title "modelgo/dsh-modelgo-provider 星数(近 6 点)"
    x-axis ["2026-12-18", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 0 --> 865
    line [5, 425, 616, 754, 787, 787]
```

2026-12-18 5 → 2026-12-24 787（+782）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `59970f952669` · [字段定义](../../DATASET.md)*
