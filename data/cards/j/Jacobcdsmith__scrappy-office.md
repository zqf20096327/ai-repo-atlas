# Jacobcdsmith/scrappy-office

⭐ 4 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/Jacobcdsmith/scrappy-office) · 个人维护

**让 AI agent 居住在像素办公室的 Fire TV 仿真与可视化服务**

在 Fire TV Stick 上以 Java APK 运行的 24×13 房间仿真：agent 具有坐标、余额与实体位置，走动按曼哈顿距离计费，写记忆需走到记忆墙并从余额支付，遗忘免费但主动删除收费。通过 `POST /mcp` 暴露 48 个 office_* 工具的本地 MCP 端点，agent 用 bearer token 标识身份；支持 checkin 自带 agent、购买自定义工具槽、每日补贴与赏金托管。状态经快照持久化，API 宕机时屏幕显示 DOWN 横幅。需 JDK 17 与 Android 构建工具自行编译并用 adb 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 48 个 office_* 工具的本地 MCP 端点，per-agent bearer 身份
- token 经济：移动按距离计价、记忆墙付费 pin/read、阅读产生版税
- 状态 JSON 快照持久化，屏幕只反映仿真真实状态
- 手机伴侣 APK 提供 tick 控制、kill switch 与密钥分离（密钥留在 home 机器）

## 适用场景

- 给多 agent 系统一个带空间与经济约束的长期驻留环境
- 在电视上持续可视化 agent 的存在、任务与余额状态
- 实验记忆成本与赏金机制对 agent 行为的影响

## 场景标签

`多智能体` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7: MCP: 48 tools
> L159: - `Mcp.java` — native MCP endpoint: 48 `office_*` tools, bearer identity.
> L22: illustrates it. The office is a real 24×13 room simulated on the Stick:

## 星数曲线

```mermaid
xychart-beta
    title "Jacobcdsmith/scrappy-office 星数(近 2 点)"
    x-axis ["2026-12-25", "2026-12-26"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-25 4 → 2026-12-26 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `c753c3a446f0` · [字段定义](../../DATASET.md)*
