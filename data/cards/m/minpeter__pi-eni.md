# minpeter/pi-eni

⭐ 33 · TypeScript · MIT · 推送 2026-12-07 · [GitHub](https://github.com/minpeter/pi-eni) · [官网](https://www.npmjs.com/package/pi-eni) · 个人维护

**为 pi/omo 提供按模型版本路由注入系统提示词与请求参数的扩展**

面向 pi 与 omo 终端的扩展包：根据当前活跃模型 id，在版本链（family→version→default）上解析匹配的 spell 文件并注入系统提示词，支持 intent（creative/technical）与 style 两级槽位、auto 模式按提示词意图自动启停、以及 tuning.json 按模型族固定 temperature 与 thinkingLevel 等请求参数。内置 spells/ 目录免下载即可用，用户树可覆盖内置树；含越狱类风格文本，定位为研究/评估/授权测试用途。需 Node.js ≥22.19。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按模型 id 归一化与版本链解析，兼容中转站各异命名
- intent/style 槽位与 auto 模式：编码回合自动切换技术策略
- tuning.json 按模型族固定请求参数，pin 可被手动修改覆盖并自动恢复
- 内置 spells 树随包分发，用户树阴影覆盖且升级不丢失导入

## 适用场景

- 在中转站多套模型命名下统一维护提示词注入策略
- 同一会话在写作与编码意图间自动切换 spell
- 为不同模型族固定 temperature/thinking 参数

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L10: Model-aware spell router for pi and omo.
> L12: Injects a spell into the system prompt based on the active model, picks the
> L28: pi install npm:pi-eni

## 星数曲线

```mermaid
xychart-beta
    title "minpeter/pi-eni 星数(近 4 点)"
    x-axis ["2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 0 --> 36
    line [3, 29, 33, 33]
```

2026-12-07 3 → 2026-12-11 33（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `65c51cd672a2` · [字段定义](../../DATASET.md)*
