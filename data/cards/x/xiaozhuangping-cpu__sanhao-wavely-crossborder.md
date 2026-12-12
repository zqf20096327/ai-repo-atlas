# xiaozhuangping-cpu/sanhao-wavely-crossborder

⭐ 5 · JavaScript · MIT · 推送 2026-11-28 · [GitHub](https://github.com/xiaozhuangping-cpu/sanhao-wavely-crossborder) · [官网](https://xiaozhuangping-cpu.github.io/sanhao-wavely-crossborder/) · 个人维护 · 中文 README

**跨境电商学习者/演示者：ERP+多语言独立站+AI 客服全链路**

虚构品牌「Wavely」的跨境电商全链路演示项目，含 ERP 后台（订单、SKU、多仓库存、补货采购、审批流、数据库层 RBAC）、5 语言独立站、Flutter 仓库 App、1688 采集插件与 AI 助手。后端全部跑在 Supabase 免费版，演示数据每日自动重置；AI 部分为运营助手与客服，写操作只生成提案待用户确认，访客可自带 Key。提供在线演示入口与 Fork 自部署步骤。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- ERP 覆盖订单/SKU/多仓库存/补货采购/审批流/函数级 RBAC
- AI 运营助手与 AI 客服：OpenAI 兼容流式工具调用，只读工具直接执行、写操作生成提案
- 批量导入 + AI 本地化：商品名与规格翻译为中英德日西
- 导出 Shopify/Amazon/Shopee/TikTok Shop 上架模板

## 适用场景

- 体验跨境电商 ERP 全链路流程
- 参考 Supabase + RLS + 审批流的实现方式
- Fork 后自部署一套多语言独立站与后台

## 场景标签

`聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L14: 虚构品牌「Wavely 海浪优选」的跨境电商全链路演示：**ERP 后台 + 多语言独立站 + 仓库 App + 1688 采集插件 + AI 助手 + AI 场景短片**，后端全部跑在 Supabase 免费版上，数据每天自动重
> L37: - **✦ AI 运营助手**：问销售数据、找补货商品、写多语言 Listing、批量发货。只读工具在服务端以访客身份执行（遵守 RLS），写操作只生成「提案」，用户点确认后才执行
> L91: |自带模型|访客可切换 DeepSeek、通义千问、Kimi、智谱、豆包、硅基流动、OpenRouter、OpenAI、Claude、Gemini 或自定义接口；**自带 Key 不占演示额度**，Key 只存在浏览器、经服务端转

## 星数曲线

```mermaid
xychart-beta
    title "xiaozhuangping-cpu/sanhao-wavely-crossborder 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-12"]
    y-axis "stars" 4 --> 6
    line [5, 5]
```

2026-11-29 5 → 2026-12-12 5（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `5d22247af6e3` · [字段定义](../../DATASET.md)*
