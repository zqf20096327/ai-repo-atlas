# xmpuspus/airgap

⭐ 11 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/xmpuspus/airgap) · [官网](https://xmpuspus.github.io/airgap/) · 个人维护

**React Native 离线优先客服套件：本地文档作答、显示来源、断网排队**

面向 React Native 的离线优先客服应用起步套件：从设备本地已审核文档检索作答并展示出处，模型仅在被允许时改写检索结果、不提供事实；请求在断网时进入可恢复的 outbox 队列。通过 provider 契约按运营者优先级依次尝试 Apple 设备模型、Android 系统 AI（ML Kit）、下载的本地模型、云端与确定性文档回答五种通道；airgap.config.json 控制平台、模型下载、云开关与优先级。提供 npx 脚手架、airgap-core 包（RN/Expo/Web 可用）与 8 个行业模板；默认演示路径不调用模型、无需下载。运营者仍需自行负责文档准确性、授权、法律审查等。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 检索优先：答案默认原文展示本地文档并带发布方与核对日期
- 五种 provider 按优先级回落：Apple/Android 系统模型、下载模型、云、文档回答
- 加密 MMKV 分库存储，遥测默认关闭、默认不含客户文本
- airgap-core 包支持 RN、Expo 与 Web，附 8 行业配置模板

## 适用场景

- 为网络不稳定地区构建可离线使用的客服 App
- 要求问答数据不出设备的隐私敏感客服场景
- 用 npx 脚手架快速生成带自有品牌与 FAQ 的客服应用

## 场景标签

`聊天机器人` `RAG` · 领域:对话与助手

## 证据(README 行号)

> L5:  Offline-first customer support for React Native, with local knowledge, device AI, visible sources, and a recoverabl
> L90: `airgap-core` is the same answer code as a package, without screens. It
> L127: Airgap routes every model-made answer through the same provider contract. Before each

## 星数曲线

```mermaid
xychart-beta
    title "xmpuspus/airgap 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 10 --> 12
    line [11, 11]
```

2026-12-25 11 → 2026-12-26 11（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `0f05185e2826` · [字段定义](../../DATASET.md)*
