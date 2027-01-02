# joranemla/reverse-api-engineer

⭐ 689 · Python · NOASSERTION · 推送 2026-12-27 · [GitHub](https://github.com/joranemla/reverse-api-engineer) · [官网](https://joranemla.github.io/reverse-api-engineer/) · 个人维护

**浏览一次站点，生成其真实接口的类型化 API 客户端**

面向缺乏公开 OpenAPI 规范的未文档化 Web 服务：通过自动化浏览器插桩捕获页面运行时的 XHR、Fetch 与 WebSocket 交互，并分离会话 Cookie、签名请求头与令牌刷新流程；随后推断载荷结构，编译生成类型化 SDK 封装，可用于自动化测试或后端集成。以 Python CLI 形式提供，本机运行，MIT 许可。README 未说明支持的语言除 Python 外的其他选项，亦未给出硬件要求。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 浏览器插桩捕获 XHR/Fetch/WebSocket 实际请求
- 分离并还原 Cookie、签名头、令牌刷新等会话机制
- 推断载荷结构并生成类型化 SDK 封装
- 本机自托管运行，MIT 许可

## 适用场景

- 为目标站点没有公开 OpenAPI 文档的接口生成客户端库
- 重构私有网络协议为可维护的客户端代码
- 为第三方网站接口做自动化测试或后端集成

## 场景标签

`浏览器自动化` `代码生成` · 领域:效率与自动化

## 证据(README 行号)

> L18: When undocumented web services lack public OpenAPI specifications, software teams deploy reverse-api-engineer to re
> L7: **Browse once → typed API client for the site's real endpoints**

## 星数曲线

```mermaid
xychart-beta
    title "joranemla/reverse-api-engineer 星数(近 5 点)"
    x-axis ["2026-12-26", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 685 --> 689
    line [688, 686, 687, 688, 688]
```

2026-12-26 688 → 2027-01-02 688（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `9413025318e5` · [字段定义](../../DATASET.md)*
