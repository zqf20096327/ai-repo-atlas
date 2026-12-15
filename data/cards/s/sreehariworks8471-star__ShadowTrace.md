# sreehariworks8471-star/ShadowTrace

⭐ 3 · Python · MIT · 推送 2026-12-12 · [GitHub](https://github.com/sreehariworks8471-star/ShadowTrace) · 个人维护

**面向蓝队学习者的 Cowrie 蜜罐日志终端 SOC 监控台**

Python 编写的终端防御安全监控台，读取 Cowrie 蜜罐的本地 JSON 日志，提供 Rich 仪表盘、SQLite 事件存储、启发式认证与会话风险分类、事件搜索与调查、CSV/JSON 报告导出及合成演示模式。内置离线规则式分析摘要，可选接入本地 Ollama 生成摘要——仅传递聚合统计，核心功能不依赖任何模型。面向隔离 Linux 实验室的教育/作品集场景，明确声明非生产 SIEM。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Rich 终端仪表盘与交互式 SOC 菜单，事件搜索与会话时间线调查
- SQLite 存储含脱敏处理：去除密码与原始命令文本、去重过滤
- 离线确定性规则分析，可选本地 Ollama 摘要（仅传聚合统计）
- 合成演示模式无需 Cowrie 与 Ollama，用内存数据库运行

## 适用场景

- 在隔离实验室监控 Cowrie 蜜罐捕获的攻击会话
- 查询与导出安全事件报告用于蓝队学习分析
- 无真实攻击数据时用合成演示做作品集展示

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L3: A Python terminal-based defensive security monitoring console for Cowrie honeypot telemetry. Built as an educational
> L11: - Offline rule-based analyst and optional local Ollama-assisted summaries.
> L71: Only aggregate statistics are passed to the local model. The model is advisory, does not execute commands, and does

## 星数曲线

```mermaid
xychart-beta
    title "sreehariworks8471-star/ShadowTrace 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-15"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-14 3 → 2026-12-15 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `f83cd1c04fd9` · [字段定义](../../DATASET.md)*
