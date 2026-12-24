# codearranger/trashminder

⭐ 36 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/codearranger/trashminder) · 个人维护

**Home Assistant 集成：AI 视觉检查路边摄像头，提醒倒垃圾**

面向 Home Assistant 用户的 HACS 自定义集成，通过摄像头抓取门前画面并交给 AI Task 判断垃圾桶是否已放到路边，在收垃圾前一晚开始按计划提醒，直到检测到垃圾桶才停止，支持节假日顺延与隔周分类（如隔周回收）。所有配置经 UI 完成，无 YAML 与密钥文件。AI 供应商由 HA 的 AI Task 实体提供，TrashMinder 本身不接触 API key；检测到 2.0 版，替代原 AppDaemon 方案。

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

- 通过 Home Assistant AI Task 调用视觉模型判断垃圾桶是否在路边
- 支持任意 HA 可取静帧的摄像头，Nest 摄像头经 go2rtc 拉流
- 节假日感知的收运日与隔周垃圾桶计划
- 提供 binary_sensor/sensor/switch/button/image 等 6 类实体供自动化使用

## 适用场景

- 收垃圾前一晚用门口摄像头自动确认垃圾桶是否已摆放
- 隔周回收时提醒当天该放哪几种垃圾桶
- 整合 Google Home/Nest 摄像头到 Home Assistant 的倒垃圾提醒流程

## 场景标签

`工作流自动化` `目标检测` · 领域:效率与自动化

## 证据(README 行号)

> L3: **Never forget trash night again.** TrashMinder looks at your curb with a camera, asks an AI whether the bins are ou
> L19: - **Any AI**: it uses Home Assistant's AI Task, so you pick the provider (OpenAI, Google Gemini, Anthropic, local m

## 星数曲线

```mermaid
xychart-beta
    title "codearranger/trashminder 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-24"]
    y-axis "stars" 35 --> 37
    line [36, 36]
```

2026-12-04 36 → 2026-12-24 36（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `cca3319d88c5` · [字段定义](../../DATASET.md)*
