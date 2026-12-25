# m-bonanno/job-radar

⭐ 8 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/m-bonanno/job-radar) · [官网](https://m-bonanno.github.io/job-radar/) · 个人维护

**意大利求职者的本地 AI 职位筛选推送工具**

自托管的职位提醒工具：每日读取本地市场的职位发布，用运行在自己电脑上的 AI 与简历比对，给出匹配度及理由、薪酬（原文或按国家集体协议估算）、通勤距离和真伪判断，并从用户打分中学习偏好，把最佳职位经 Telegram 推送（带保存/不感兴趣/已投递按钮）。界面为意大利语，面向在意大利找工作者；默认本地 AI、无遥测，简历不上传，仅可选改用 Anthropic 的在线模型。提供桌面安装包与 Docker 两种部署方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 本地运行 AI 比对简历与职位，CV 不离开本机
- 输出匹配度、理由、薪酬估算、通勤距离与真伪判断
- 从用户星级评分学习偏好
- 桌面安装包（Windows/macOS/Linux）与 Docker 部署两种方式

## 适用场景

- 每天自动收到与自己简历匹配的本地职位提醒
- 过滤匿名、虚假或过远的职位发布
- 在本地电脑上保护隐私地运行求职助手

## 场景标签

 · 领域:求职/个人信息工具

## 证据(README 行号)

> L7: compares them with your CV using an AI that runs **on your own computer**. It tells you how well each posting fits
> L12: Free and open source (MIT). No telemetry: the CV never leaves the computer (unless a profile chooses an AI on the
> L30: - **People looking for a job in Italy**, especially in a local market (offices, shops, services), who want fewer

## 星数曲线

```mermaid
xychart-beta
    title "m-bonanno/job-radar 星数(近 5 点)"
    x-axis ["2026-12-05", "2026-12-09", "2026-12-16", "2026-12-17", "2026-12-25"]
    y-axis "stars" 2 --> 9
    line [3, 4, 7, 8, 8]
```

2026-12-05 3 → 2026-12-25 8（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `0a4d62ce1990` · [字段定义](../../DATASET.md)*
