# x64vbhv/stormbreaker

⭐ 7 · Python · MIT · 推送 2026-12-28 · [GitHub](https://github.com/x64vbhv/stormbreaker) · 个人维护

**给代码分析 agent 用的反混淆技能包：执行取证恢复受保护代码逻辑**

以 SKILL.md 形式分发的 agent 技能，面向被授权分析的场景：agent 不逐行阅读混淆诱饵，而是运行目标产物、采集覆盖率、从 sink 反向切片、把解码器当 oracle 使用，并用差分测试对照原产物验证重建结果。内含 15 个机制原语、11 类格式 playbook、34 条 agent-skill 目录、46+6 条 Web 保护条目、69 条 native/mobile 条目和 72 篇编目论文。README 明确所有示例为单样本结果而非成功率，基准数据附限制说明，Themida/DexGuard 未测试。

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

- 执行驱动+覆盖率取证+反向切片+解码器 oracle+差分自证的工作流
- 支持读取 SKILL.md 格式的 agent，含 Muse/Codex/Cursor/OpenCode/skills.sh 兼容
- npx skills add 一条命令安装，或 install.sh 手动装入多个 agent 目录
- 技能文本本身无运行时依赖，分析具体格式时按需调用本地工具

## 适用场景

- 授权分析被 javascript-obfuscator/PyArmor 等保护的自有产物
- 还原被混淆的定价逻辑等业务代码并做差分验证
- CTF 或沙箱中分析受保护样本时辅助 agent 决策

## 场景标签

`网络安全` · 领域:学习与行业

## 证据(README 行号)

> L7: Stormbreaker is an agent skill for recovering logic from protected code
> L107: It works with agents that read the `SKILL.md` format, including Muse,
> L109: has no runtime dependency, but analyzing an artifact may need local tools

## 星数曲线

```mermaid
xychart-beta
    title "x64vbhv/stormbreaker 星数(近 3 点)"
    x-axis ["2026-12-30", "2026-12-31", "2027-01-02"]
    y-axis "stars" 5 --> 8
    line [6, 7, 7]
```

2026-12-30 6 → 2027-01-02 7（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `b3d76a6aed76` · [字段定义](../../DATASET.md)*
