# baixianger/snowball-cli

⭐ 26 · TypeScript · 推送 2026-11-02 · [GitHub](https://github.com/baixianger/snowball-cli) · [官网](https://www.npmjs.com/package/snowball-cli) · 个人维护 · 中文 README

**供 AI agent 调用的雪球股票数据 CLI（30 条命令）**

将雪球（Xueqiu）API 封装为 JSON 输出的命令行工具，面向 AI agent 与脚本使用，覆盖 A 股、港股、美股与基金，共 30 条命令，分为行情、财务、公司 F10、资金流向、社媒资讯与筛选/基金等模块。支持二维码/短信/Cookie 多种登录方式，部分命令需登录。0.3.2 起 snowball 可执行文件依赖 Bun 运行时，不能在 Node 下运行；登录流程需本机 Chrome/Chromium。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 30 条命令输出 JSON，覆盖 A 股、港股、美股与基金
- 支持二维码 PNG、短信、Cookie 粘贴、token 导入导出等多种登录/认证方式
- 提供 agent 工作流示例（如晨报组合命令）
- 按代码格式 SH600519/AAPL/01810/基金代码统一符号体系

## 适用场景

- 让 AI agent 读取实时行情、K 线与财务报表数据
- 组合命令生成每日市场晨报
- 查询资金流向、龙虎/大宗与融资融券数据
- 脚本化抓取雪球热帖与 KOL 文章

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L16: A CLI that wraps Xueqiu (雪球) APIs into JSON for AI agents and scripts.
> L20: **Breaking:** as of 0.3.2 the `snowball` bin requires Bun on `PATH` (`#!/usr/bin/env bun`, Bun-targeted build). It 

## 星数曲线

```mermaid
xychart-beta
    title "baixianger/snowball-cli 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-18", "2026-12-25"]
    y-axis "stars" 24 --> 27
    line [25, 26, 26]
```

2026-11-26 25 → 2026-12-25 26（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `e71d5c95e4d1` · [字段定义](../../DATASET.md)*
