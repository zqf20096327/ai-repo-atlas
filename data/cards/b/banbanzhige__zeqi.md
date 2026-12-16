# banbanzhige/zeqi

⭐ 267 · Java · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/banbanzhige/zeqi) · 个人维护 · 中文 README

**普通人的本地 AI 求职工作台：聚合招聘平台并背调选岗**

面向个人求职者的 Windows 本地桌面应用（Tauri + Spring Boot），聚合 Boss 直聘、智联、猎聘、51job、免登录央国企与外聘网共 6 个渠道。本地完成 10 维量化筛岗、薪资分位统计、托盘蹲岗与 8 通道推送，均不消耗大模型 Token；接入 DeepSeek、通义千问、GLM、Kimi、OpenAI 或本地 Ollama 后按需调用 AI 做联网背调、零编造简历优化、面试备战与 Offer 对比。数据仅存本机，外发前支持脱敏核对。PolyForm Noncommercial 许可，个人免费。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 跨 6 招聘平台去重聚合，输出 P25/中位/P75 薪资分位与技能热榜
- 本地 0 Token 的 10 维打分、红线排雷与托盘水位闸蹲岗推送
- 接入 DeepSeek/千问/GLM/Kimi/OpenAI/Ollama 做联网背调与简历优化，外发前脱敏核对
- 内置 JDK/Node/Chromium 的 Windows 便携包，解压双击即用

## 适用场景

- 毕业后想看清同城真实薪资和学历门槛再筛岗
- 长期蹲守心仪岗位并在新岗出现时收到推送
- 求职前对公司做联网背调、按真实经历改简历备面试
- 多份 Offer 之间按有效时薪做横向对比

## 场景标签

 · 领域:求职/招聘工具

## 证据(README 行号)

> L144: 不用学写 Prompt、不用来回复制粘贴 JD。接上 **DeepSeek、通义千问、智谱 GLM、Kimi / Moonshot、OpenAI 或本地 Ollama**，全套专业顾问流程点一下就能跑通：
> L172: 1. 前往 Releases 发布页 下载 Windows 全内置便携包 **`ZeQi-Portable-Full-*.zip`**（内置 Java、Node.js 与开源 Chromium）。桌面窗口依赖 Windows 1
> L214: - **后端**：JDK 21 · Spring Boot 3.5 · Gradle 9.7 · MyBatis-Plus · SQLite 3 (WAL)

## 星数曲线

```mermaid
xychart-beta
    title "banbanzhige/zeqi 星数(近 7 点)"
    x-axis ["2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 11 --> 288
    line [34, 231, 242, 248, 254, 258, 265]
```

2026-12-09 34 → 2026-12-16 265（+231）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 mid · 依据 README sha `59d04ab42532` · [字段定义](../../DATASET.md)*
