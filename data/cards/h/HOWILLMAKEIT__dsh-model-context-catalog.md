# HOWILLMAKEIT/dsh-model-context-catalog

⭐ 28 · JavaScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/HOWILLMAKEIT/dsh-model-context-catalog) · [官网](https://www.npmjs.com/package/dsh-model-context-catalog) · 个人维护 · 中文 README

**给 DSH 用户一键补齐模型上下文窗口与输入模态配置**

面向 DSH（DeepSeek Harness）的配置插件：从中转站（DMX/NewAPI/OneAPI）、火山方舟或 CLIProxyAPI 拉取模型后，配置常缺少 contextWindow 与 input 声明，导致按 1M 上下文兜底且默认纯文本。插件提供一键匹配，资料来自 models.dev 在线接口（24 小时本地缓存），并自动探测 CLIProxyAPI 的模型列表接口读取实际部署窗口；支持别名/前缀/乱序名称识别、勾选批量生效、已有配置纳管与手动编辑，仅通过 DSH 原生接口修改这两个字段，全部分匹配在本地完成。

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

- 一键匹配上下文窗口与输入模态，勾选后批量保存并热同步
- 自动探测 CLIProxyAPI 接口读取实际部署窗口，未支持则回退 models.dev 资料
- 别名、服务商前缀、乱序名称与路由后缀的模型识别规则
- 已有显式配置默认保留，不覆盖；隐私上不向 models.dev 上传配置或凭据

## 适用场景

- 用中转站接入模型后补齐缺失的上下文窗口声明，修正进度条与自动压缩时机
- 让纯文本默认配置的模型恢复发图能力
- 集中管理多个服务商下同名模型的不同窗口配置

## 场景标签

 · 领域:LLM 基础设施/模型配置管理

## 证据(README 行号)

> L15: `dsh-model-context-catalog` 是 DSH 的模型上下文窗口（`contextWindow`）与输入模态（`input`）配置插件。中转站（如 DMX / NewAPI / OneAPI）、火山方舟或 CL
> L27: |**CLIProxyAPI 窗口探测**|对 OpenAI 协议自定义服务商自动探测 CLIProxyAPI 模型列表接口，读取中转站实际部署窗口；不支持则自动跳过|

## 星数曲线

```mermaid
xychart-beta
    title "HOWILLMAKEIT/dsh-model-context-catalog 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-16", "2026-12-20", "2026-12-24"]
    y-axis "stars" 27 --> 31
    line [30, 29, 28, 28]
```

2026-11-25 30 → 2026-12-24 28（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `54dea6cbbff0` · [字段定义](../../DATASET.md)*
