# kayquer/portugues-tecnico-controlado

⭐ 26 · Python · MIT · 推送 2026-12-16 · [GitHub](https://github.com/kayquer/portugues-tecnico-controlado) · [官网](https://kayquer.github.io/portugues-tecnico-controlado/) · 个人维护

**巴西葡语技术文本受控语言改写技能：一遍读懂**

一套面向 AI agent 的受控语言（controlled language）技能：包含 9 条自定规则（PTC-1 至 PTC-9，涵盖消歧、一致性、信号三组），提供 estrito/leve 等三级严格度与 EN/PT 双语模式，将巴西葡语技术文本（runbook、内部公告、agent 输出）改写为主语明确、模态单一、无歧义的版本。以 Claude Code skill/插件形式分发，也可复制文件安装到 Codex、Cursor、ChatGPT 等其他 agent；无任何包依赖、无网络调用。规则为纯 Markdown，dist/ 提供扁平化变体。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 9 条专为葡语编写的规则（PTC-1~PTC-9），灵感来自 ASD-STE100 但非其翻译
- 3 个严格度等级（estrito/leve 等）与面向 agent 的 destinatário 标志
- EN/PT 双语模式：可标示源文本本身存在的信息缺口而非自行补全
- 纯 Markdown 分发，支持 12+ 个 agent，含 dist/ 多格式变体

## 适用场景

- 改写 runbook 与运维流程文档，消除执行中的歧义
- 规范 agent 间传递的指令与状态输出
- 将英文技术文本转换为无歧义的巴西葡语

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L5: O **Português Técnico Controlado (PTC)** é uma skill do Claude Code que reescreve texto técnico em português do Bras
> L9: Inspirado no ASD-STE100, o padrão de linguagem controlada da indústria aeroespacial. Não é uma tradução dele. O STE 
> L185: O agente registra a skill na próxima sessão. Sem dependências: nenhum pacote, nenhuma outra skill, nenhuma chamada

## 星数曲线

```mermaid
xychart-beta
    title "kayquer/portugues-tecnico-controlado 星数(近 8 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-27", "2026-11-29", "2026-12-03", "2026-12-10", "2026-12-12", "2026-12-23"]
    y-axis "stars" 19 --> 27
    line [20, 21, 22, 23, 24, 25, 26, 26]
```

2026-11-24 20 → 2026-12-23 26（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `98fbba9c33c8` · [字段定义](../../DATASET.md)*
