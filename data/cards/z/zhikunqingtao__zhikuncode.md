# zhikunqingtao/zhikuncode

⭐ 551 · Java · MIT · 推送 2026-12-06 · [GitHub](https://github.com/zhikunqingtao/zhikuncode) · [官网](https://zhikunqingtao.github.io/zhikuncode/) · 个人维护 · 中文 README

**自托管多 Agent AI 编程工作台：浏览器全流程操控代码任务**

ZhikunCode 是一个自托管的开源 AI 编程工作台，将多 Agent 分工、上下文管理、工具执行与运行验证接入浏览器界面。Java 后端、React 前端与可选 Python 能力服务构成三服务架构，支持 CLI 与 Web 双入口；五种子 Agent 角色并行执行，工具经 Tool Gateway 统一授权审批，验证框架对 browser/http_api 断言并留存证据包。模型 API 由用户自备 Key（千问、DeepSeek、Moonshot 等），数据存本地，Docker 一键部署，手机浏览器可远程接续同一会话。MIT 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五种子 Agent 角色、独立上下文与并行执行，含后台任务与取消
- Tool Gateway 统一授权：风险分析、Grant 匹配、单次授权与结构化审计
- 运行时验证框架（browser/http_api 验证器、JSONPath 断言、SQLite 证据链）
- 手机远程访问：电脑执行、手机浏览器接续同一会话并处理审批

## 适用场景

- 团队自托管 AI 编程助手，浏览器直接操作服务器上的项目
- 用手机远程跟进电脑上运行的代码任务并审批操作
- 长程任务拆分给多个子 Agent 并行开发并留存运行证据
- 直连千问/DeepSeek 等国产模型 API 做代码开发与办公材料生成

## 场景标签

`编码 Agent` `多智能体` `浏览器自动化` · 领域:Agent 开发

## 证据(README 行号)

> L5:  开源 AI 编程工作台 — 自托管，通过浏览器操作
> L29: ZhikunCode 将**多 Agent 分工、上下文管理、工具执行和运行验证**接入同一个浏览器工作台。模型读取项目、修改文件、执行命令，工具结果进入下一轮判断；你可以跟进子任务、检查修改，在运行中补充要求、处理审批或取消任务
> L250: |🇨🇳|**国产大模型直连**|可同时配置千问 / DeepSeek / Moonshot / 智谱GLM / MiniMax 等渠道，使用各自的 Key、端点和可用模型|

## 星数曲线

```mermaid
xychart-beta
    title "zhikunqingtao/zhikuncode 星数(近 10 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-22", "2026-12-02", "2026-12-07"]
    y-axis "stars" 526 --> 554
    line [528, 542, 543, 542, 543, 547, 548, 549, 552, 551]
```

2026-11-07 528 → 2026-12-07 551（+23）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `b84e4acead58` · [字段定义](../../DATASET.md)*
