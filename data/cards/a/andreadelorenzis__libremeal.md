# andreadelorenzis/libremeal

⭐ 3 · Python · AGPL-3.0 · 推送 2026-12-30 · [GitHub](https://github.com/andreadelorenzis/libremeal) · [官网](https://libremeal.org) · 个人维护

**自托管饮食记录应用：一句话/语音/照片记录餐食并计算营养**

自托管的膳食记录应用：用一句话描述（如「昨晚披萨」）、语音或拍照记录餐食，模型将文本拆分为餐项并在本地 3.16M 食物数据库（Open Food Facts + USDA）中检索匹配，服务端自行重算营养数值并标注 AI 估算项。支持文本/语音/照片三种输入、条码本地扫描、每周饮食评分与 AI 撰写的周报。通过 Docker 单容器加 SQLite 部署，无账号无遥测，另提供离线 Android APK。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 3.16M 食物本地数据库，混合搜索 0.2–0.4s 完全离线
- 服务端自行重算营养数值，防止模型编造
- 支持 Gemini、Claude API/订阅、本地模型（Ollama/LM Studio/OpenAI 兼容服务器）
- 单 Docker 容器 + SQLite，每日备份一键恢复

## 适用场景

- 在自己的服务器或树莓派上隐私记录每日饮食
- 对着手机说一句话或拍一张照片完成多餐记录
- 断网环境下用离线 Android 版与本地模型记录营养

## 场景标签

 · 领域:健康/生活工具

## 证据(README 行号)

> L21: server. You write *"pizza last night, oats with a banana this morning"* and it gives you two meals with their
> L55: - **Self-hosted, no account, no telemetry.** One Docker container and one SQLite file.
> L141: 3. The server checks every id against the database and **recomputes the numbers itself**, so the model can't inven

## 星数曲线

```mermaid
xychart-beta
    title "andreadelorenzis/libremeal 星数(近 2 点)"
    x-axis ["2026-12-27", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-27 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `f4510902859d` · [字段定义](../../DATASET.md)*
