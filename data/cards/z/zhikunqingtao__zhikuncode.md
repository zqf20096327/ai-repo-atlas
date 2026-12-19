# zhikunqingtao/zhikuncode

⭐ 556 · Java · MIT · 推送 2026-12-14 · [GitHub](https://github.com/zhikunqingtao/zhikuncode) · [官网](https://zhikunqingtao.github.io/zhikuncode/) · 个人维护 · 中文 README

**自托管浏览器 AI 编程工作台：团队多设备协作执行长程任务**

以 Java 后端 + React 浏览器界面 + Python 能力服务构成的自托管 AI 编程工作台：模型读取项目、修改文件、执行命令，结果进入下一轮判断；支持五种子 Agent 并行分工、上下文裁剪与摘要压缩、Tool Gateway 统一授权与 8 层安全检查、运行时验证框架与证据留存。CLI 与 Web UI 双入口，手机可通过临时 HTTPS 入口接续同一会话。MIT 许可，Docker 一键部署或本地三服务运行；语音交互与 OSS 发布需另行配置。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 浏览器全流程操控，手机可通过带密码的临时 HTTPS 入口接续同一会话
- 五种子 Agent 角色、独立上下文与并行执行
- Tool Gateway 统一授权：风险分析、Grant 匹配、执行前复检与结果审计
- 运行时验证框架（browser/http_api 验证器、JSONPath 断言、SQLite 证据链）

## 适用场景

- 团队在自己的服务器上部署，用浏览器协作完成代码开发与审查
- 手机远程跟进电脑上运行中的 AI 编程任务并处理审批
- 用一句话生成网页游戏、数据可视化或 Word/Excel/PPT 材料

## 场景标签

`编码 Agent` `多智能体` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L5:  开源 AI 编程工作台 — 自托管，通过浏览器操作
> L29: ZhikunCode 将**多 Agent 分工、上下文管理、工具执行和运行验证**接入同一个浏览器工作台。模型读取项目、修改文件、执行命令，工具结果进入下一轮判断；你可以跟进子任务、检查修改，在运行中补充要求、处理审批或取消任务
> L250: |🇨🇳|**国产大模型直连**|可同时配置千问 / DeepSeek / Moonshot / 智谱GLM / MiniMax 等渠道，使用各自的 Key、端点和可用模型|

## 星数曲线

```mermaid
xychart-beta
    title "zhikunqingtao/zhikuncode 星数(近 9 点)"
    x-axis ["2026-11-20", "2026-11-22", "2026-12-02", "2026-12-07", "2026-12-10", "2026-12-13", "2026-12-15", "2026-12-18", "2026-12-19"]
    y-axis "stars" 547 --> 557
    line [548, 549, 552, 551, 552, 553, 554, 555, 556]
```

2026-11-20 548 → 2026-12-19 556（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `a284995319f6` · [字段定义](../../DATASET.md)*
