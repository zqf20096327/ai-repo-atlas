# liraelcelebrate-beep/colab-gpu-grabber

⭐ 36 · JavaScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/liraelcelebrate-beep/colab-gpu-grabber) · 个人维护 · 中文 README

**Chrome/Edge 扩展：自动抢占 Colab GPU 并无人值守运行/定时停费**

Chrome/Edge 浏览器扩展（Manifest V3），面向 Google Colab 用户自动化 GPU 资源获取：以 0.4 分钟顺位轮询抢 H100/G4/A100，抢到后可自动执行 Run All、首格或注入保活格；支持预约时刻开抢与按时长/准点自动断开删除运行时停止计费，并内置五层防误删硬件锁与 CU 余额遥测。通过下载 zip 包并以开发者模式加载安装，不依赖 Tampermonkey。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一键极速启动：自动锁定 H100+G4+A100 双内存池并顺位轮换抢卡
- 抢到后自动执行 Run All / 首格 / 防闲置保活格
- 双向定时：预约开抢 + 按时长/准点自动关卡停费（60 秒可取消预警）
- 五层 Fail-Closed 防误删硬锁与实时 CU 消耗遥测

## 适用场景

- 凌晨算力低谷期预约自动蹲守高配 GPU
- 部署大模型推理或微调训练时无人值守冷启动
- 防止过夜空烧计算单元，定时自动断卡停费

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L25: 独立的 **Chrome / Edge 浏览器扩展（Manifest V3）**——**无需安装 Tampermonkey（油猴），无需手写定时脚本**。打开笔记本页面，左下角即刻浮现第三代靛蓝模块化控制台，点一下 **「⚡ 一键
> L120: **Generation 3 (`GEN 3 · v3.0.0`)** evolves this Manifest V3 Chrome / Edge extension from a smart GPU grabber into

## 星数曲线

```mermaid
xychart-beta
    title "liraelcelebrate-beep/colab-gpu-grabber 星数(近 10 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19", "2026-12-20"]
    y-axis "stars" 8 --> 38
    line [10, 11, 15, 21, 31, 34, 36, 35, 36, 36]
```

2026-12-07 10 → 2026-12-20 36（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `8131eec69eea` · [字段定义](../../DATASET.md)*
