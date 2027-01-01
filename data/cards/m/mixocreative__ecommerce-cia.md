# mixocreative/ecommerce-cia

⭐ 15 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/mixocreative/ecommerce-cia) · [官网](https://github.com/mixocreative/ecommerce-cia#readme) · 组织维护 · 中文 README

**台湾电商金流串接稽核 AI skill：实测验证下单到退款全链路**

面向 Claude Code 与 OpenAI Codex 的 skill，稽核电商系统中金钱与库存实际流经的路径（结帐→金流→Callback→订单→库存→出货→退款→后台）。机制上要求在沙箱环境实际下单验证，每条 PASS 附本次执行产生的证据档案，输出规则追溯矩阵与缺口清单；未串金流时切换为新手引导模式，逐步带用户接入蓝新、绿界或 LINE Pay。探针预设只连测试环境、拒绝正式环境；深度分 Screen/Walk/Full 三档。脚本可脱离 AI 单独运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 稽核模式在测试环境实际下单验证，每个 PASS 附证据档案
- 新手引导模式逐步引导零经验用户接入台湾金流（蓝新/绿界/LINE Pay）
- 七种刻意制造的故障测试（重复 Callback、并发下单最后一单位等）
- 工具脚本可无 AI 独立运行：侦测网关、解释金流错误码

## 适用场景

- 上线前稽核：确认付款 Callback 重送不会重复扣库存
- 从零串接蓝新或绿界金流，需要一步步新手引导
- 检查后台关闭的付款方式在结帐页是否真的消失
- 自建电商系统想系统性地查跨模组边界缺陷

## 场景标签

`代码审查` `网络安全` · 领域:编码与开发

## 证据(README 行号)

> L28: ecommerce-cia audits transactional shops (checkout, payments, stock, refunds) and guides first-time setup of Taiwan
> L173: A skill for Claude Code and OpenAI Codex that audits a transactional e-commerce system as a **viable system** in S

## 星数曲线

```mermaid
xychart-beta
    title "mixocreative/ecommerce-cia 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-12-02 15 → 2027-01-01 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `5cac407b6214` · [字段定义](../../DATASET.md)*
