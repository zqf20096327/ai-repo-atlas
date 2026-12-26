# meritz-securities/open-api

⭐ 12 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/meritz-securities/open-api) · [官网](https://openapi.imeritz.com) · 组织维护

**韩国 Meritz 证券 Open API 的 Python 调用示例集与本地策略回测工具**

韩国 Meritz 证券官方提供的 Python 示例仓库：以单文件示例覆盖认证、行情、账户、订单、WebSocket 实时订阅等主题，附带 token 管理、响应判定、调用间隔控制的公共代码与 11 种技术指标、仓位计算示例。另含 beta 版 Strategy Studio 本地回测工具（35 种示例策略、可视化构建器、HTML/CSV 导出），支持 OpenAPI 3.1（REST 109 个）与 AsyncAPI 3.0（实时 14 个）机器可读规格。默认查询只读，订单需显式关闭只读开关；无模拟账户。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 9 个单文件示例覆盖认证/行情/账户/订单/实时 WebSocket
- OpenAPI 3.1 与 AsyncAPI 3.0 机器可读规格，可导入 Postman/Insomnia
- Strategy Studio beta 本地回测工具，含 MCP 回测工具
- 默认查询只读（MERITZ_READ_ONLY=1），订单内建确认流程

## 适用场景

- 用 Python 调用 Meritz 证券 API 查询行情与账户
- 以历史日线对交易策略做本地虚拟成交回测
- 把 OpenAPI/AsyncAPI 规格导入 API 工具或生成代码
- 为 AI 客户端准备 FAQ 与错误码文档作为参考

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L7: 메리츠증권 Open API를 파이썬에서 호출하는 예제 모음입니다. 인증·시세·계좌·주문·실시간을
> L89: 로컬 도구입니다. 예제 전략 35종, 비주얼 빌더, 성과·위험 진단, HTML·CSV 내보내기, MCP 백테스트 도구가 들어 있습니다.
> L137: |AI 클라이언트에 붙이기|open-api-mcp — MCP 서버|

## 星数曲线

```mermaid
xychart-beta
    title "meritz-securities/open-api 星数(近 7 点)"
    x-axis ["2026-10-23", "2026-11-01", "2026-11-06", "2026-12-10", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 7 --> 13
    line [8, 9, 8, 10, 11, 12, 12]
```

2026-10-23 8 → 2026-12-26 12（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 mid · 依据 README sha `7375743f0d4c` · [字段定义](../../DATASET.md)*
