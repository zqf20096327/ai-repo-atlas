# codearranger/trashminder

⭐ 36 · Python · MIT · 推送 2026-12-03 · [GitHub](https://github.com/codearranger/trashminder) · 个人维护

**Home Assistant 集成：AI 识别路缘摄像头画面并提醒倒垃圾**

面向 Home Assistant 用户的 HACS 自定义集成：在收垃圾前夜定时从摄像头抓取画面，通过 Home Assistant AI Task 交给所选视觉模型判断垃圾桶是否已放到路缘，未放置则持续发送提醒直至检测到。支持任意可出静态图像的摄像头（ONVIF/RTSP/UniFi/Ring 等），对 Google Home/Nest 摄像头通过 go2rtc 抓取实时关键帧。全程 UI 配置，无需 YAML 或密钥文件；需 Home Assistant 2025.8+ 及至少一个 AI Task 实体。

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

- 通过 Home Assistant AI Task 调用视觉模型，用户可自选 OpenAI/Gemini/Anthropic 或本地模型，集成本身不持有 API key
- 支持任意 HA 静态图像摄像头；Nest 摄像头经 go2rtc 1.10+ 抓取全分辨率关键帧
- 节假日顺延与隔周垃圾桶（如隔周回收）排程，检测到后停止提醒、下个周期自动重启
- 提供 binary_sensor/sensor/switch/button/image 实体，可嵌入自有自动化与仪表盘卡片

## 适用场景

- 收垃圾日前夜自动检查垃圾桶是否已放到路缘并推送提醒
- Google Home/Nest 摄像头无法出静态图时经 go2rtc 取帧检测
- 隔周回收等复杂排程下自动判断本周该放哪些垃圾桶
- 夜间红外画面下借助反光条标记提升检测可靠性

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L3: **Never forget trash night again.** TrashMinder looks at your curb with a camera, asks an AI whether the bins are ou
> L19: - **Any AI**: it uses Home Assistant's AI Task, so you pick the provider (OpenAI, Google Gemini, Anthropic, local m

## 星数曲线

```mermaid
xychart-beta
    title "codearranger/trashminder 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-06"]
    y-axis "stars" 35 --> 37
    line [36, 36]
```

2026-12-04 36 → 2026-12-06 36（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `a3bdf8537ee2` · [字段定义](../../DATASET.md)*
