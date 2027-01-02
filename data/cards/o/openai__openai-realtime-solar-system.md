# openai/openai-realtime-solar-system

⭐ 527 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/openai/openai-realtime-solar-system) · 组织维护

**开发者演示：语音对话与工具调用控制 3D 太阳系场景**

基于 NextJS 的 Web 应用，用户以语音与 GPT-Realtime-2.1 实时对话，模型通过 function calling 驱动 Spline 3D 太阳系场景：移动相机、显示行星卫星、绘制图表、查询 ISS 位置。浏览器经 WebRTC 直连 OpenAI，服务端仅用 Node SDK 创建会话并回传 SDP。需要 OpenAI API key；公开部署前需自行给会话端点加鉴权与限流，否则任何访问者都可产生计费会话。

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

- WebRTC 实时语音会话，音频事件直连 OpenAI，服务端只中转会话创建
- function calling 映射到场景动作：相机控制、卫星展示、图表绘制、ISS 查询
- 聚焦太阳、八大行星与冥王星，支持木星/冥王星卫星特写
- 提供 Playwright 浏览器与场景测试，CI 覆盖 Node 22/24/26

## 适用场景

- 学习 OpenAI Realtime API 的 WebRTC 接入方式
- 参考工具调用驱动前端 3D 场景的实现模式
- 作为自定义语音交互应用的起点修改模型与工具配置

## 场景标签

`语音 Agent` · 领域:对话与助手

## 证据(README 行号)

> L7: Explore a 3D Spline solar system by voice. The demo uses GPT-Realtime-2.1 with the `marin` voice and low reasoning e
> L9: The browser sends a WebRTC offer to `POST /api/session`. The server uses the OpenAI Node SDK to create the call with

## 星数曲线

```mermaid
xychart-beta
    title "openai/openai-realtime-solar-system 星数(近 11 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-07", "2026-12-15", "2026-12-18", "2026-12-21", "2026-12-24", "2026-12-25", "2026-12-27", "2026-12-31", "2027-01-02"]
    y-axis "stars" 517 --> 528
    line [518, 519, 520, 521, 522, 523, 524, 525, 526, 527, 527]
```

2026-12-03 518 → 2027-01-02 527（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `ace338fcc8ae` · [字段定义](../../DATASET.md)*
