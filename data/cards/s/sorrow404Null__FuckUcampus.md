# sorrow404Null/FuckUcampus

⭐ 3 · Python · MIT · 推送 2026-12-19 · [GitHub](https://github.com/sorrow404Null/FuckUcampus) · 个人维护 · 中文 README

**面向U校园平台的多线程自动刷课工具**

针对U校园 5.0/AI 版的多线程计时上报与任务点批量完成工具，用 Python 编写。核心机制：每线程维护两条 Socket.IO 长连接模拟计时上报；计分题优先调用官方答案接口，缺失部分由 OpenAI 兼容模型补答；提供限流冷却保护与答题卡导出。需配置账号密码与 AI Key，首次运行需手动执行 playwright install 安装 Chromium。README 声明仅供协议分析学习研究，账号与学业风险由使用者自担。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多线程计时上报，每线程独立维护 Socket.IO 长连接
- 计分题官方答案接口优先，缺失由 OpenAI 兼容模型补答
- 答题卡导出为 JSON + Markdown
- 限流保护：命中节流码后整队自动冷却

## 适用场景

- 批量完成U校园视频、填空、语音等任务点
- 导出未完成任务的官方答案供复习
- 小批量试跑验证任务点完成情况

## 场景标签

`浏览器自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: 面向 **U校园 5.0 / AI 版**（`ucloud.unipus.cn` + `ucontent.unipus.cn`）的多线程计时上报与任务点批量完成工具。
> L13: - **计分任务点自动作答**：官方答案接口优先，缺失部分由 OpenAI 兼容模型补答，按播放器真实协议提交

## 星数曲线

```mermaid
xychart-beta
    title "sorrow404Null/FuckUcampus 星数(近 2 点)"
    x-axis ["2026-12-28", "2026-12-29"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-28 3 → 2026-12-29 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `4c3e31c15766` · [字段定义](../../DATASET.md)*
