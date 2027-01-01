# qikairo7/dsh-gemini-pool

⭐ 14 · JavaScript · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/qikairo7/dsh-gemini-pool) · [官网](https://github.com/qikairo7/dsh-gemini-pool/releases) · 个人维护 · 中文 README

**把 Google 账号接入 DSH 的 Gemini 账号池插件**

DSH（DeepSeek Harness）的插件：DSH 本身无法直连 Gemini，该插件通过 Antigravity / Cloud Code Assist 通道复用已有 Google 账号（无需另购 API key），将账号组成模型池。多账号按剩余额度做前置加权轮询，429 自动冷却、禁用与探活恢复；主模型无视觉能力时由池内 Gemini 将图片转述成文字回喂，并提供生图工具与中英双语设置页。可用模型由 Google 按账号 tier 返回的实时目录决定，普通账号通常仅有 Gemini 族模型。README 声明该工具为非官方第三方实现，Google 已确认第三方访问 Antigravity 属服务条款违规并实施过封禁。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多账号池：按剩余额度平滑加权轮询、429 无感切换、坏账号自动冷却与探活恢复
- 无视觉主模型的看图旁路：贴图由池内 Gemini 转述成文字回喂，默认开启
- 设置页实时显示每账号每周 / 5 小时额度，支持三种调度策略
- direct / auto / agy 三种运行后端可选，直连模式为进程内 fetch

## 适用场景

- 在 DSH 编程工作流中直接使用 Google 账号里的 Gemini 额度
- 多个 Google 账号组成账号池分摊额度、避免单号撞限流
- 给不支持看图的主模型补充贴图理解与生图能力

## 场景标签

`图像生成` · 领域:内容生成

## 证据(README 行号)

> L23: DeepSeek Harness（DSH） 本身无法直连 Gemini。这个插件补上这条通路：通过 Google Antigravity / Cloud Code Assist 通道，把你已有的 Google 账号接进 DSH。不
> L29: 不止一个 Google 账号？全部加进来组成账号池：按剩余额度做前置加权轮询、429 无感切换、坏账号自动冷却与探活恢复。设置页可下拉查看每个账号的每周 / 5 小时额度，也可展开全部账号卡片对照。

## 星数曲线

```mermaid
xychart-beta
    title "qikairo7/dsh-gemini-pool 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-01"]
    y-axis "stars" 13 --> 15
    line [14, 14]
```

2026-12-03 14 → 2027-01-01 14（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `5dae8f4a6d67` · [字段定义](../../DATASET.md)*
