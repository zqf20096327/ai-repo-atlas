# dgahagan/homebox-mcp

⭐ 26 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/dgahagan/homebox-mcp) · [官网](https://pypi.org/project/homebox-mcp/) · 个人维护

**让 Claude 等 MCP 客户端用自然语言管理 Homebox 库存的 MCP server**

封装 Homebox（0.26+）REST API 的 MCP server，提供约 39 个工具：搜索与问答、物品入库（创建/CSV 导入/条码查询）、附件管理（自动 HEIC 转 JPEG）、标签与位置管理、维护日志、统计报表与 QR 标签打印。写操作要求精确标识符，删除操作通过 confirm 门控并带 destructiveHint 注解。经由 uvx 运行 PyPI 包，或用 uv run --script 从克隆源码运行；需自备 Homebox 实例与其 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 约 39 个 MCP 工具覆盖库存查询、入库、编辑、维护、报表与删除
- 写操作要求精确标识符、删除需 confirm 名称并带 destructiveHint 提示
- 上传附件自动将 HEIC/HEIF 转为 JPEG 并清洗标题中的路径字符
- PyPI 发布带签名溯源证明，可用 uvx 免安装运行

## 适用场景

- 用自然语言向 Claude 查询家中物品位置、保修到期情况
- 拍照收据与说明书后一句话完成新物品入库归档
- 批量导入 CSV 建立家庭库存并导出备份
- 记录与查询设备维护日志和库存价值统计

## 场景标签

 · 领域:智能家居/库存管理工具

## 证据(README 行号)

> L20: An MCP server over the
> L21: Homebox REST API, so an MCP client like Claude can
> L88: - **Homebox 0.26 or newer** — the actively maintained

## 星数曲线

```mermaid
xychart-beta
    title "dgahagan/homebox-mcp 星数(近 9 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-29", "2026-11-30", "2026-12-06", "2026-12-09", "2026-12-14", "2026-12-16", "2026-12-21"]
    y-axis "stars" 17 --> 27
    line [18, 19, 21, 22, 23, 24, 25, 26, 26]
```

2026-11-22 18 → 2026-12-21 26（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `b0702cf64e83` · [字段定义](../../DATASET.md)*
