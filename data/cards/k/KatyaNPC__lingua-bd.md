# KatyaNPC/lingua-bd

⭐ 3 · JavaScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/KatyaNPC/lingua-bd) · 个人维护 · 中文 README

**把 Discord 变成 AI 翻译工作台的 BetterDiscord 插件**

单个 BetterDiscord 插件文件，为 Discord 客户端提供消息级翻译：悬停或右键就地翻译他人消息并可一键还原；输入框上方工具条将自写文本翻译后回填，不代为发送；可定义翻译风格指令，目标语言由设置统一注入。除 AI 模式外提供免费机翻引擎降级链（MyMemory/LibreTranslate/Google 免费端点），并按供应商、模型与活动记录请求与 token 用量、导出 JSON。API key 以明文存储，DOM 注入方式在 Discord 更新后可能失效，客户端修改处于 Discord 服务条款灰色地带。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 就地翻译消息并可 Cancel/Show original 一键还原
- 发送前回译工具条，结果回填输入框且不代发
- 免费机翻引擎自动降级链，长文本按句切分
- token/请求用量账本，按供应商与模型细分并支持 JSON 导出

## 适用场景

- 在 Discord 频道里直接阅读外语消息的中文翻译
- 用外语频道时先翻译自己要发送的内容
- 不想调用 AI API 时用免费机翻模式省钱
- 统计自己翻译请求消耗的 token 用量

## 场景标签

 · 领域:翻译/通讯工具

## 证据(README 行号)

> L9: AI translation for Discord, packaged as a single BetterDiscord plugin — with
> L22: **Translate what you read.** Hover a message and use the translate control in
> L36: **Machine mode.** Flip the `Machine` switch in the bar and every translation —

## 星数曲线

```mermaid
xychart-beta
    title "KatyaNPC/lingua-bd 星数(近 2 点)"
    x-axis ["2026-12-12", "2026-12-14"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-12 3 → 2026-12-14 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `ecbebc8fbf6c` · [字段定义](../../DATASET.md)*
