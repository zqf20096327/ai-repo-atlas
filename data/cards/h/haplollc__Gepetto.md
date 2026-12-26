# haplollc/Gepetto

⭐ 46 · Swift · MIT · 推送 2026-12-13 · [GitHub](https://github.com/haplollc/Gepetto) · 个人维护

**iOS/macOS 上的浏览器 Agent 库：模型操作网页、人可随时接管**

以 Swift Package 形式提供的浏览器代理库：驱动真实 WKWebView，模型每步读取页面元素编号列表、输出一行 JSON 动作（点击/填写/完成等），并收到动作回执；人物可随时暂停、接管页面（输入密码/验证码/支付）后附注交还。对小型模型做了针对性设计：单条紧凑消息而非增长转录、容错的 JSON 解析、提示超限时自动减少页面内容，且敏感操作（购买/发送/删除）默认先请求批准。要求 iOS 16+/macOS 13+，含 143 个测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 人在环接管循环：takeOver/handBack 附注、验证码与支付表单自动移交
- 敏感动作分类与默认批准策略，配置可调为 permissive
- 面向小模型：单消息上下文、容错 JSON 解析、提示超限自适应裁剪页面内容
- 引擎协议 GepettoAIEngine：llama.cpp、MLX、Apple Foundation Models 或任意 HTTP API 均可接入

## 适用场景

- 在 iOS/macOS 应用里让模型代替用户跨网站查资料、比价
- 登录、验证码、支付等环节由用户本人接管完成的自动化流程
- 发布博客等敏感写入操作前弹出批准卡确认

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L2: A browser agent for iOS and macOS that a person can take over at any time, driving a real WKWebView with small on-de
> L37: Gepetto drives a real `WKWebView` from one sentence. Each step the model reads the page as a short numbered list of

## 星数曲线

```mermaid
xychart-beta
    title "haplollc/Gepetto 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-09", "2026-12-19", "2026-12-26"]
    y-axis "stars" 42 --> 47
    line [43, 44, 45, 46, 46]
```

2026-11-27 43 → 2026-12-26 46（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `4ac3b2d34b13` · [字段定义](../../DATASET.md)*
