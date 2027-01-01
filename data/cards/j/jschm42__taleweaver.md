# jschm42/taleweaver

⭐ 31 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/jschm42/taleweaver) · 个人维护

**本地优先的 AI 文字冒险游戏引擎，玩家直接游玩 AI 生成的互动故事**

本地自托管的互动小说引擎，将确定性 Python 游戏机制与 LLM 叙事分离为两阶段架构：本地 RPG 引擎先校验移动、库存、骰子与脚本，LLM 再将状态转换转为叙事与对话。功能含卡牌战术战斗、漫画式叙事面板、AI 世界生成器、Python 事件脚本沙箱、双层级验证（图审计+LLM 情节漏洞检测）、TTS/STT 语音与场景插画生成。通过 LiteLLM 接入云端 API 或本地 Ollama 等端点，数据存于本地 SQLite。提供 setup 脚本与 Docker 部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 确定性两阶段循环：本地引擎先校验规则与状态，LLM 再生成叙事
- Agent 创作工具：npx taleweaver-skills 技能包与内置 MCP 服务器端点
- 语音与视觉：多 TTS 供应商、faster-whisper 本地 STT、场景插画生成
- TaleClash 内置 200 张插画卡牌的三路卡牌骰子对决

## 适用场景

- 在自己机器上玩由 LLM 主持、规则确定可信的文字冒险
- 用 Claude Code 等 agent 从提示词生成并导入完整冒险模组
- 自托管运行并按需配置云端或本地 LLM 供应商

## 场景标签

 · 领域:游戏/互动小说

## 证据(README 行号)

> L7: An open-source, local-first interactive fiction engine combining adaptive AI storytelling with deterministic Python 
> L27: Bring your own model: a cloud API key, a local **Ollama**, or any OpenAI-compatible endpoint through LiteLLM. Confi
> L59: 2. **Pass 2 (Atmospheric Narration):** The LLM translates the validated state transition into evocative prose, dyna

## 星数曲线

```mermaid
xychart-beta
    title "jschm42/taleweaver 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-12", "2027-01-01"]
    y-axis "stars" 28 --> 32
    line [29, 30, 31, 31]
```

2026-12-03 29 → 2027-01-01 31（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `11646b694c25` · [字段定义](../../DATASET.md)*
