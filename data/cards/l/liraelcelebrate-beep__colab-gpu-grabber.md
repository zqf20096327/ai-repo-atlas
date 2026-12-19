# liraelcelebrate-beep/colab-gpu-grabber

⭐ 36 · JavaScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/liraelcelebrate-beep/colab-gpu-grabber) · 个人维护 · 中文 README

**给 Colab Pro 用户自动蹲守抢高配 GPU 的 Chrome 扩展**

独立 Chrome/Edge 扩展（Manifest V3），无需油猴脚本即可在 Google Colab 页面注入中文悬浮面板，按 H100→G4→A100 顺位低频轮换尝试分配高配 GPU，抢到后停止并弹桌面通知与提示音。通过 MAIN 世界只读旁路观测实时显示计算单元余额与消耗速率；若被降级到 L4/T4/CPU 自动断开并删除运行时以防误扣费；带防闲置看护、Chrome 内存休眠保护和遇验证码自动暂停。要求账号已有 Colab Pro/Pro+ 订阅或可用计算单元，通过下载 zip 解压后以开发者模式加载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一键注入悬浮面板，按 H100→G4→A100 顺位连试并自动跳过未解锁卡型
- 实时监控计算单元余额与消耗速率，零延迟捕获 AssignFailure [4]
- 降级到 L4/T4/CPU 时自动断开并删除运行时，防止白扣计算单元
- 重试间隔≥2分钟带随机抖动，遇 reCAPTCHA/配额弹窗立即暂停

## 适用场景

- 高峰期蹲守 Colab 缺货的 H100/A100，抢到自动通知
- 防止后台挂机时被自动降级到 L4 白烧计算单元
- 长时间跑后台服务时防闲置回收与 Chrome 标签页冻结

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L12: 独立的 **Chrome / Edge 浏览器扩展（Manifest V3）**——**无需安装 Tampermonkey（油猴），也无需在笔记本里粘贴任何守卫代码**。打开 Google Colab，点击左下角悬浮面板的 **「
> L15: - **一键开抢，零代码侵入**：自动在 Colab 左下角注入可拖动、可折叠的中文悬浮面板，无需改动笔记本单元格；同时支持扩展模式与独立控制台注入双模运行。

## 星数曲线

```mermaid
xychart-beta
    title "liraelcelebrate-beep/colab-gpu-grabber 星数(近 9 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-18", "2026-12-19"]
    y-axis "stars" 8 --> 38
    line [10, 11, 15, 21, 31, 34, 36, 35, 36]
```

2026-12-07 10 → 2026-12-19 36（+26）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `1f16d2c722da` · [字段定义](../../DATASET.md)*
