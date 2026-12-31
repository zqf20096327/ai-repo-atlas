# manjughosa/magpie-compress-core

⭐ 14 · JavaScript · MIT · 推送 2026-12-28 · [GitHub](https://github.com/manjughosa/magpie-compress-core) · 个人维护 · 中文 README

**magpie 网关的上下文压缩插件：16 策略、四档预设**

magpie 网关的插件，在请求离开本机前改写 messages，去除重复、噪声与格式化内容。策略集移植自 OmniRoute（16 个），按 stackPriority 执行，每项可单独开关调参；提供关闭/稳妥/自定义/全开四档预设。ccr 策略以内容寻址引用替换大段文本，原文存本地 store，经零依赖 MCP server 按哈希取回，并带取回能力门控，无法取回时不压缩。提供独立页面、设置面板与用量视图，默认中文可切英文。LLMLingua-2 因需 ONNX 在插件宿主中不可用；LLM Compressor 为可选后端，需在面板配置 provider/model 才启用。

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

- 16 个压缩策略（移植自 OmniRoute），每个可单独开关与调参
- ccr 策略原文不删除，经本地 MCP server 按哈希取回，带取回门控
- 四档预设；lite 全量改写且严格前缀稳定以保护 prompt cache
- 独立页面/面板/用量界面，默认中文，支持中英切换

## 适用场景

- 为经 magpie 网关的 LLM 请求压缩上下文、节省 token
- 需要压缩后原文仍可按需取回的场景
- 在实验室试压台检验策略对具体文本的改写效果

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5: 给 magpie 网关用的上下文压缩插件。它在请求离开本机之前改写 `messages`，把重复的、噪声的、格式化的部分去掉，然后照原样交给上游。
> L7: 这是 OmniRoute 压缩策略的完整移植：策略 id、名字、优先级、有损标记都跟那边一致，能搬的都搬了，搬不动的在表里标了原因。
> L12: magpie plugin add magpie-compress-core                       # 从 npm 装

## 星数曲线

```mermaid
xychart-beta
    title "manjughosa/magpie-compress-core 星数(近 4 点)"
    x-axis ["2026-12-02", "2026-12-06", "2026-12-30", "2026-12-31"]
    y-axis "stars" 11 --> 15
    line [12, 13, 14, 14]
```

2026-12-02 12 → 2026-12-31 14（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `c13698e2e2ee` · [字段定义](../../DATASET.md)*
