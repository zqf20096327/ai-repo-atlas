# jian935/wb-token-attributor

⭐ 33 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/jian935/wb-token-attributor) · 个人维护 · 中文 README

**面向 agent 会话的 token 成本三层归因脚本集**

一组 Python 脚本，读取本地会话日志，将输入 token 拆为固定注入税、上下文携带与输出三层，并用「三源合账」校验（80%–110% 区间）判定归因可信度；输出按收益排序的整改计划，支持与基线做同任务复算对比。README 明确标注边界：base 为推断值、仅在 Windows 单一环境实测过、不做自动整改、不读取对话正文。面向 WorkBuddy 等 agent 工具使用者，需 Python 3.10+，仅标准库。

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

- 三层归因：固定注入税/上下文携带/输出，两口径相加恒等于输入总量
- 三源合账校验抓归因错误（如把缓存体积当注入体积的反例）
- 六个脚本含整改计划生成与整改前配置快照哈希核验
- 仅标准库实现，可选 tiktoken 提升计数精度

## 适用场景

- 定位 agent 任务 token 成本中插件定义与常驻记忆的占比
- 整改上下文水位后用同一任务复算实际节省
- 评估压缩输出类优化在自身会话中的真实收益

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L13: 这个技能读本地的会话记录，把每一轮输入拆成三层，用实测字段量化，再给按收益排序的整改清单，并支持改完用同一任务复算。
> L97: |`attribute_session.py`|三层归因、来源排行、单块最大|只写你指定的输出|
> L131: git clone https://github.com/jian935/wb-token-attributor.git ~/.workbuddy/skills/wb-token-attributor

## 星数曲线

```mermaid
xychart-beta
    title "jian935/wb-token-attributor 星数(近 6 点)"
    x-axis ["2026-12-14", "2026-12-16", "2026-12-17", "2026-12-20", "2026-12-23", "2026-12-24"]
    y-axis "stars" 23 --> 37
    line [24, 32, 35, 36, 33, 33]
```

2026-12-14 24 → 2026-12-24 33（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `af544de10113` · [字段定义](../../DATASET.md)*
