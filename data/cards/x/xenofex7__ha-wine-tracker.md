# xenofex7/ha-wine-tracker

⭐ 24 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/xenofex7/ha-wine-tracker) · [官网](https://xenofex7.github.io/ha-wine-tracker/) · 个人维护

**酒窖管理器：AI 标签识别、Vivino 检索、适饮期与统计**

以 Flask + SQLite 构建的自托管酒窖管理应用，从酒标照片录入开始：AI 识别填写酒款字段（成熟期、口感、配餐），按名称在 Vivino 全目录检索导入评分与产区，追踪瓶数、适饮窗口与价值变化。提供高级过滤、统计图表、3D 产区地球视图与 AI 侍酒师对话页（改动需确认后保存）。可装为 Home Assistant 附加组件或独立 Docker 容器运行，后者支持多用户与只读账户。标签识别与聊天需配置一个 AI 提供商的 API key，其余功能无需账户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- AI 酒标识别填写字段，支持 6 家提供商含本地 Ollama
- Vivino 全目录名称检索与 Vivino ID 管理
- AI 侍酒师聊天页可直接增删改酒款，改动需确认
- REST API 暴露酒窖数据供 HA 传感器使用

## 适用场景

- 拍酒标照片自动录入酒款信息与适饮期
- 从 Vivino 导入评分与产区建立酒窖档案
- 在 Home Assistant 仪表盘中展示酒窖库存实体
- 与 AI 侍酒师对话管理在库酒款

## 场景标签

`多模态` · 领域:感知与多模态

## 证据(README 行号)

> L39: - AI label recognition fills in all fields, including maturity phases, taste
> L79: - Home Assistant ingress: embedded in the HA sidebar
> L99: - An API key for one AI provider, only if you want label recognition and the

## 星数曲线

```mermaid
xychart-beta
    title "xenofex7/ha-wine-tracker 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-18", "2026-12-25", "2026-12-26"]
    y-axis "stars" 20 --> 25
    line [21, 23, 24, 24]
```

2026-11-27 21 → 2026-12-26 24（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `222d67ead7a3` · [字段定义](../../DATASET.md)*
