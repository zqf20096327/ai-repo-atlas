# epongzhao-sketch/drama-forge

⭐ 3 · TypeScript · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/epongzhao-sketch/drama-forge) · 个人维护 · 中文 README

**给短剧工作室：爆款样本拆解并生成换皮剧本包**

五阶段 AI 流水线工具：上传爆款短剧样本后依次完成六板块拆解报告与节拍表、10 选 N 换皮方案粗选、首卡全量连贯剧本与投流素材产出、编审判档，定稿后可后台逐批续写至大结局，支持断点续跑。底层方法论来自 65 部海外竖屏短剧语料蒸馏。多 AI 服务商可通过 OpenAI 兼容网关配置切换，登录采用 Kimi OAuth 并支持白名单。技术栈为 React 19 + tRPC + Drizzle + MySQL 8，支持本地开发与 Docker 自托管。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五阶段流水线：拆解→换皮方案→剧本包→编审判档→定稿后一键续写全集
- 节拍级镜像复刻：逐拍对齐原作节拍与情绪曲线，事件/场景/台词全部重写
- 多 AI 服务商配置（OpenAI 兼容网关）与页面顶栏一键切换
- 全流式 AI 调用 + 异步任务 + 服务端断点自愈

## 适用场景

- 把已验证的爆款竖屏短剧样本复刻为换皮剧本包
- 批量产出全季剧本并后台断点续跑至大结局
- 为投放生成投流素材与广告创意剧本

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L5: 海外 viral 短剧「换皮复刻」全流程工具：上传爆款样本 → AI 拆解 → 换皮方案（锁定核心期待、只换元素外皮）→ 剧本包产出（方向卡 + 人物小传 + 全剧集纲 + 首卡全量连贯剧本 + 投流素材）→ 编审判档定稿 → 定稿
> L32: - **五阶段流水线**：样本拆解（六板块报告 + 逐集节拍表 beatMap）→ 换皮方案（10 选 N，人工粗选定稿）→ 剧本包（首卡 1~10 集全量连贯剧本 + 投流素材）→ 编审判档 → **定稿后一键续写全集**（第 
> L83: Drama Forge is an AI pipeline built for the overseas vertical short-drama industry (ReelShort / DramaBox / ShortMax

## 星数曲线

```mermaid
xychart-beta
    title "epongzhao-sketch/drama-forge 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-16"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-14 3 → 2026-12-16 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `a8f8bae9af50` · [字段定义](../../DATASET.md)*
