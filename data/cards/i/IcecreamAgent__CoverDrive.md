# IcecreamAgent/CoverDrive

⭐ 11 · Python · MIT · 推送 2026-12-15 · [GitHub](https://github.com/IcecreamAgent/CoverDrive) · [官网](https://coverdrive.icecream.xin) · 个人维护 · 中文 README

**面向开发者的实时语音 Agent：语音对话可打断，后台任务不中断**

以中文车险续保对话为演示场景的开源实时语音 Agent：浏览器经 WebSocket 采集/播放音频，实时会话管理语音轮次与打断；Deep Agents 将已启动的工具调用转入后台任务管理器，插话时停止播报但不撤销独立任务，可用 replaces_task_id 替换未交付任务。业务工具经 MCP 适配器加载，写入前检查权限。需自备端到端语音服务（Seeduplex 协议）与 OpenAI 兼容 LLM 两组配置，仓库不附带保险 MCP 服务与 API Key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 随时打断坐席播报，已启动的后台工具任务继续执行
- MCP 适配器加载业务工具，写入前做权限与身份校验
- 提供免登录浏览器演示（合成数据，不接 PSTN/SIP）
- 离线测试套件无需真实模型 Key 即可验证打断与授权逻辑

## 适用场景

- 在浏览器中体验可打断的实时语音坐席对话
- 复用语音会话与后台任务管理实现自己的业务场景
- 为语音 Agent 的打断、取消和越权调用补充测试用例

## 场景标签

`语音 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L1: # CoverDrive · 实时语音 Agent
> L40: |查询为什么可以继续？|Deep Agents 委派任务真正开始调用工具后，任务管理器将它转入后台。工具启动前的推理可以随当前轮取消。|工具事件 · 任务管理 · 打断测试|
> L73: |端到端实时语音：连续对话、语音输入和输出|`SEEDUPLEX_URL`、`SEEDUPLEX_MODEL`、`SEEDUPLEX_SPEAKER`、`SEEDUPLEX_API_KEY`|

## 星数曲线

```mermaid
xychart-beta
    title "IcecreamAgent/CoverDrive 星数(近 7 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-18", "2026-12-25", "2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 7 --> 12
    line [8, 9, 8, 9, 10, 11, 11]
```

2026-12-16 8 → 2027-01-01 11（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `ed6f45834460` · [字段定义](../../DATASET.md)*
