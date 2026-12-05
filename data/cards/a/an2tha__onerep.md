# an2tha/onerep

⭐ 80 · TypeScript · NOASSERTION · 推送 2026-12-03 · [GitHub](https://github.com/an2tha/onerep) · [官网](https://www.onerep.life) · 个人维护

**自托管可用的个人健身与营养追踪应用，带 AI 教练**

OneRep 是开源个人健身应用，覆盖 Web、PWA、iOS 与 Android。核心功能包括每日日志（食物/水/补剂/心情）、营养追踪（USDA 与 Open Food Facts 检索、条码扫描、拍照识别食物）、力量与耐力训练记录、GPS 路线、趋势分析与 Apple Health/Health Connect 同步。AI Coach 提供简报、餐食与训练调整建议，写入前需人工确认；自托管时可配置 OpenRouter API key。架构为 React + Capacitor 前端、Convex 后端。许可为 PolyForm Noncommercial，禁止商用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 拍照识别食物并人工确认后记录（Snap & Log）
- AI Coach 生成简报与训练/餐食建议，写入操作需确认
- 自托管支持 Docker Compose，可选 REST API 与 MCP 端点
- 同步 Apple Health 与 Health Connect 指标

## 适用场景

- 用一套应用记录训练、饮食、补剂与身体趋势
- 自托管一个属于自己的健身数据后端
- 让 AI 教练帮忙调整训练计划与食谱

## 场景标签

 · 领域:健康/健身应用

## 证据(README 行号)

> L16: OneRep is an open-source personal fitness app for the web, PWA, iOS, and Android. It combines daily logging with lo
> L26: - **Coach:** Ask for briefings, meal and recipe help, or training changes. Review proposed writes before applying t

## 星数曲线

```mermaid
xychart-beta
    title "an2tha/onerep 星数(近 8 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-14", "2026-11-16", "2026-11-30", "2026-12-03", "2026-12-05"]
    y-axis "stars" 72 --> 81
    line [75, 74, 73, 77, 78, 79, 80, 80]
```

2026-11-02 75 → 2026-12-05 80（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `ff3fb4401a26` · [字段定义](../../DATASET.md)*
