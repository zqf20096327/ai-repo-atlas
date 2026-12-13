# kenz1117/dsh-ui-usage-billing

⭐ 112 · TypeScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/kenz1117/dsh-ui-usage-billing) · [官网](https://www.npmjs.com/package/@kenz1117/dsh-ui-usage-billing) · 个人维护 · 中文 README

**DSH 宿主的用量计费插件：真实账本与峰谷计价仪表盘**

面向 DeepSeek Harness（DSH）宿主的插件，由服务端与浏览器端组成：服务端增量读取持久化会话日志聚合真实用量，浏览器端渲染八分区仪表盘（概览/队列/账单/用量/趋势/智能体/费率/设置）。计价采用 models.dev 实时目录加内置 25 厂商 262 款模型目录，DeepSeek 按官方变更节点分段峰谷计价，支持自定义单价、订阅额度与官方余额对账。通过 dsh plugin add 或 DSH Community Market 安装，要求宿主 0.1.2-alpha.1~0.2.3-alpha.4。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 从持久化会话日志实时聚合用量，空数据时显示空快照不伪造样本
- 内置 25 厂商 241 款模型目录并同步 models.dev 实时价格，调价不回写旧账
- DeepSeek 分时峰谷计价（工作日高峰 ×2、周末低谷）与低谷任务队列
- 覆盖 7 家厂商官方余额查询、订阅额度识别与余额差交叉对账

## 适用场景

- 查看 DSH 会话的真实 token 消耗与费用明细
- 按模型预算设置 50/80/100% 分档提醒与余额预警
- 按日/会话/站点导出 CSV 与 JSON 账单
- 为中转站同名模型配置差异化单价

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L21: 市面计费插件大多停在「token 数 × 单价」。dsh-ui-usage-billing 把计费做成一条**可对账的账本链路**——用量是真的、价格是活的、峰谷跟着模型走。
> L107: - **默认只读**：不注入系统提示、不创建会话、不提交 Prompt；只有用户显式入队才会写入新会话，权限仍由宿主控制。
> L162: - **服务端**（`src/index.ts`）：注入 `webServer`、`sessionPersistence` 与 `credentials`，注册用量、定价、余额、订阅、中转站、完成提醒、工具开关及 `GET/PO

## 星数曲线

```mermaid
xychart-beta
    title "kenz1117/dsh-ui-usage-billing 星数(近 9 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-12-09", "2026-12-10", "2026-12-13"]
    y-axis "stars" 101 --> 113
    line [102, 104, 106, 107, 108, 110, 111, 112, 112]
```

2026-11-14 102 → 2026-12-13 112（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 mid · 依据 README sha `14f4e73f9d08` · [字段定义](../../DATASET.md)*
