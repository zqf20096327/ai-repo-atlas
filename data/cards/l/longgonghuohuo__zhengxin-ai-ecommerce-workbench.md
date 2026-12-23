# longgonghuohuo/zhengxin-ai-ecommerce-workbench

⭐ 6 · TypeScript · NOASSERTION · 推送 2026-12-15 · [GitHub](https://github.com/longgonghuohuo/zhengxin-ai-ecommerce-workbench) · [官网](https://us.zhengxinai.vip) · 组织维护 · 中文 README

**给电商团队的自部署 AI 作图与运营分析工作台**

可自行部署的电商工具，覆盖商品主图/SKU 图/详情页生成、亚马逊 Listing 七图、模特换装、主图 CTR 预测与推广图实验对比、短视频素材生成、RAG 知识库与带 MCP 工具的智能体。Go+React+TypeScript 实现，需自备 PostgreSQL、Redis 与模型密钥；模型仅能通过指定中转站接入且由保存校验、读取拦截、调用前核对、定期巡检四层机制强制保证。许可证为自定义源码可用协议，非开源许可证，再分发与换牌受限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 商品图生成：风格复刻、白底精修、SKU 图与详情页套图
- 主图 CTR 预测与推广图实验回填对比流程
- RAG 知识库与可配置提示词、技能、MCP 工具的智能体
- 模型接入限制由保存校验/读取拦截/调用核对/定期巡检四层保证

## 适用场景

- 为商品制作主图、场景图和亚马逊 Listing 七图
- 服装模特换装并批量产出系列商品图
- 对候选主图做点击率预测与投放实验复盘
- 把商品资料整理成 RAG 知识库和运营智能体

## 场景标签

`图像生成` `RAG` `视频生成` · 领域:内容生成

## 证据(README 行号)

> L21: |电商作图|精修白底图，制作 SKU 图、买家秀风格场景图和广告图，按参考风格批量出图。|
> L27: |智能体与知识库|导入文档和问答，使用检索增强生成（RAG）辅助回答。为智能体配置提示词、技能、MCP 工具和定时任务。|

## 星数曲线

```mermaid
xychart-beta
    title "longgonghuohuo/zhengxin-ai-ecommerce-workbench 星数(近 2 点)"
    x-axis ["2026-12-19", "2026-12-23"]
    y-axis "stars" 5 --> 7
    line [6, 6]
```

2026-12-19 6 → 2026-12-23 6（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `1d0365ef3ad6` · [字段定义](../../DATASET.md)*
