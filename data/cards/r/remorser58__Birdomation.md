# remorser58/Birdomation

⭐ 5 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/remorser58/Birdomation) · 个人维护

**通过 Naver Bird 应用提供预订、地图、购物等服务的本地代理**

Birdomation 是一个非官方的 Naver Bird 网关，配有 Naver 预订代理。它通过用户自己的 Bird 应用或受监管的连接器进行路由，通过 CLI、本地 HTTP API 和 MCP 服务器提供查询。服务涵盖预订、地图、购物、邮件、日历和机票等。后端包括 iPhone 镜像（实验性）和通过 ADB 的 Android。需要 Python 3.10+ 和有效的 Bird 账户。README 明确指出，实际预订确认和支付必须在 Naver 中直接完成。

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

- 提供 CLI、本地 HTTP API 和 MCP 服务器接口
- 兼容 OpenAI 的 Chat Completions 和 Responses 端点，模型 ID 为 bird2api
- 支持 iPhone 镜像（实验性）和 Android ADB 后端
- 支持 21 个服务路由，共 57 个操作，包括预订、地图、购物、邮件、日历、机票

## 适用场景

- 通过 Bird 查询韩国境内的餐厅预订情况
- 在终端对比购物价格或规划路线
- 通过 MCP 向 AI 代理主机提供 Naver 服务查询

## 场景标签

`GUI 自动化` · 领域:效率与自动化

## 证据(README 行号)

> L3: **벋동화 · 벋쫀쿠 · 버도메이션 · 버두메이션 · 버드메이션**은 Birdomation을 찾을 때 쓰는 이름입니다. Bird2api와 Bird2cli로 네이버 버드(Bird)에 장소와 예약 가능 시간을 물
> L5: Birdomation is an unofficial NAVER Bird gateway with a Naver Booking proxy, OpenAI-compatible Chat Completions and R
> L11: Python 3.10 이상과 사용 가능한 버드 계정이 필요합니다. 네이버에서 본인 인증과 서비스 접근 권한을 직접 확인하세요. 로컬 서버는 기본적으로 소유자용 8095 포트와 작업자용 8096 포트를 분리합

## 星数曲线

```mermaid
xychart-beta
    title "remorser58/Birdomation 星数(近 3 点)"
    x-axis ["2026-12-18", "2026-12-21", "2026-12-25"]
    y-axis "stars" 3 --> 6
    line [4, 5, 5]
```

2026-12-18 4 → 2026-12-25 5（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `952b76d1427a` · [字段定义](../../DATASET.md)*
