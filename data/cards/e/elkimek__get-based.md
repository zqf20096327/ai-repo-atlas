# elkimek/get-based

⭐ 170 · TypeScript · AGPL-3.0 · 推送 2026-11-29 · [GitHub](https://github.com/elkimek/get-based) · [官网](https://getbased.health) · 个人维护

**个人健康数据仪表盘：整合化验、DNA、穿戴与光照记录**

开源、local-first 的浏览器端健康仪表盘，无账户要求。可导入化验报告（数值/单位/参考区间）、原始 DNA、穿戴设备与人体测量数据，追踪日晒、UV、室内光照与 EMF，记录病史、饮食、睡眠与用药史，支持多档案、Biology Scores 与趋势对比。核心追踪功能无需 AI；AI 问答为可选项，支持 PPQ、OpenRouter、本地 OpenAI 兼容服务器等路径。数据默认存于浏览器存储，提供加密同步、密码保护分享与备份导出。部署方式为一键 Vercel/Cloudflare 或本地 Node.js 运行；声明 AI 解释不替代医疗诊断。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 化验报告、DNA、穿戴、光照与生活方式数据整合入一个浏览器工作区
- 数据默认存于浏览器存储，支持加密同步与密码保护分享
- 可选 AI 问答支持多服务商路径与本地 OpenAI 兼容服务器
- 纯 PWA，无需终端即可一键部署自有 HTTPS 副本

## 适用场景

- 集中管理历次血液化验指标并查看趋势
- 导入 DNA 数据并按 SNP 记录健康信息
- 自托管个人健康仪表盘且数据不出本地

## 场景标签

 · 领域:健康/个人数据管理

## 证据(README 行号)

> L3: **getbased** is an open-source, local-first health dashboard. Bring labs, DNA,
> L22: - Ask optional AI questions using selected health context, your documents and interpretive lenses. Voice can run on
> L26: **Insight**. Biology Scores and AI explanations support learning and wellness;
> L59: Normal tracking works without AI. Supported AI paths include PPQ, Routstr,

## 星数曲线

```mermaid
xychart-beta
    title "elkimek/get-based 星数(近 14 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-19", "2026-11-26", "2026-11-29", "2026-12-01"]
    y-axis "stars" 146 --> 172
    line [149, 151, 153, 156, 157, 148, 161, 162, 163, 164, 166, 168, 170, 170]
```

2026-10-29 149 → 2026-12-01 170（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `da50c78d3549` · [字段定义](../../DATASET.md)*
