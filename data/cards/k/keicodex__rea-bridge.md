# keicodex/rea-bridge

⭐ 8 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/keicodex/rea-bridge) · 个人维护

**教 AI agent 将网页聊天/客户端逆向为 OpenAI 兼容 API 的技能包**

包含 6 个 agent 技能、两个 Python 标准库验证工具和两个实地数据集（16 条死路记录、6 条掩盖案例）。技能按目标类型组织：网页聊天、CLI/IDE 客户端私有通道、移动端 App 会话三类桥接模式，外加签名/验证码评估与反掩盖验证技能。工作流为 triage→模式→验证的循环，每个技能带 Step 0 版本检查。工具 verify_bridge.py 对任意 OpenAI 兼容端点运行验证测试，masking_simulator.py 提供三种模式的练习服务器。仅面向已有账号的服务，不含现成桥接代码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 个自包含 SKILL.md 技能，按目标类型分类组织
- verify_bridge.py 反掩盖验证：served-model 比对、重放检测、指纹比对
- 两个仅用 Python 标准库的独立工具，无第三方依赖
- 22 条实地事件数据集，一行一条记录可 grep

## 适用场景

- 为仅有浏览器聊天界面的模型构建 OpenAI 兼容 API
- 验证一个桥接端点是否真的在提供所请求的模型
- 从 CLI/IDE 客户端的私有通道重新推导 API 桥接

## 场景标签

 · 领域:LLM 基础设施/接入工具

## 证据(README 行号)

> L17: An agent skill pack, a set of executable verification tools, and a pair of field datasets
> L108: Six skills, one loop: **triage → pattern → (signing/captcha if needed) → verification.**
> L170: Both tools are standalone Python 3 — standard library only, no dependencies — in `tools/`.

## 星数曲线

```mermaid
xychart-beta
    title "keicodex/rea-bridge 星数(近 9 点)"
    x-axis ["2026-12-04", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-17", "2026-12-18", "2026-12-23", "2026-12-30", "2027-01-02"]
    y-axis "stars" 2 --> 9
    line [3, 4, 5, 6, 7, 8, 7, 8, 8]
```

2026-12-04 3 → 2027-01-02 8（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `95e4a95165c6` · [字段定义](../../DATASET.md)*
