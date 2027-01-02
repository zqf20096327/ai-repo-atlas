# jlcglobal/jlc-global-ozon-auto-listing

⭐ 147 · Python · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/jlcglobal/jlc-global-ozon-auto-listing) · [官网](https://jlcglobal.me) · 组织维护 · 中文 README

**俄区跨境卖家的 OZON/WB/Yandex 自动上架流水线与离线核价 MCP 工具集**

面向 Ozon / Wildberries / Yandex Market 俄区跨境卖家的开源工具集：一条本地运行的货源采集→商品分析→类目匹配→俄语文案→图片生成→上传 Ozon 的 15 步流水线（其中设计与生图两步委托 Codex skill），外加 5 个零依赖纯 Python 标准库实现的本地 MCP 工具（核价、护绿标涨价方案、规则速查、上架前避雷体检、报错码急救字典），可一键接入兼容 MCP 的 AI 客户端。需 Python/Node.js 环境与代理配置，多店全链路自动化由其云端工作台提供。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 5 个零 pip 依赖、零 API 密钥的本地 MCP 工具，支持 Claude Desktop / Cursor / Codex 接入
- 15 步采集→上架流水线，Ozon 8 大高频报错码（9048/8229/10096 等）离线查码
- 22% 增值税、¥135 OGL 运费断崖与 ≤10% 护绿标分步调价的离线测算
- Edge 浏览器插件采集货源，SQLite 存储多店铺上传记录

## 适用场景

- 上架前离线扫雷，拦截 4180/11254 等拒审项
- 报错码秒查根因与修复方案
- 测算含税保本价与跨档运费死区价格
- 批量生成俄语标题、主图与富内容详情页

## 场景标签

`AI 写作` `工作流自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: > **面向 Ozon / Wildberries / Yandex Market 俄区跨境卖家的开源自动化上架流水线、离线核价 CLI 与 2027 零依赖本地 MCP（5 大工具一键接入）。**
> L80: 本仓库包含一套本地运行的货源采集 → Ozon 自动上架生产线。它的核心定位不是传统 ERP，而是将采集到的结构化商品数据稳定编译为可提交 Ozon 的标准资料包、俄语图文与属性配置。

## 星数曲线

```mermaid
xychart-beta
    title "jlcglobal/jlc-global-ozon-auto-listing 星数(近 4 点)"
    x-axis ["2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 138 --> 148
    line [139, 146, 147, 147]
```

2026-12-28 139 → 2027-01-02 147（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `5e8b3e78df7a` · [字段定义](../../DATASET.md)*
