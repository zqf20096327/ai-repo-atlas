# xuxiaojiu0701-collab/jlc-fab-verify

⭐ 15 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/xuxiaojiu0701-collab/jlc-fab-verify) · [官网](https://xuxiaojiu0701-collab.github.io/jlc-fab-verify/) · 个人维护 · 中文 README

**给嘉立创 EDA 用户的 PCB 交付验真插件，可被 AI 遥控**

面向使用嘉立创 EDA 的硬件工程师，在 DRC 之后、下单之前对 PCB 交付物做七类跨源核验：漏层/空层、铜皮断短路、槽孔、阻焊开窗、DNP 变体、CPL 旋偏、同料号冲突。由 EDA 扩展与本地校验引擎两部分组成，100% 本地只读。内置 MCP Streamable HTTP 服务，AI 客户端通过一行 URL 遥控导出体检、画布标红、打开 iBOM 手焊助手；附 BASELINE_DRIFT 机制拦截 AI 篡改基线。仅支持 1–16+ 层常规刚性单板，不支持 ODB++、盲埋孔、刚挠结合板与拼板。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 7 大交付验真：断短路/漏层/槽孔/DNP/旋偏/同料号冲突/开窗
- 内置 MCP HTTP 服务，免 Python 一行 URL 接入 AI 客户端
- iBOM 手焊助手，按规格归类、本地打勾记焊接进度
- BASELINE_DRIFT 防作弊门禁拦截 AI 删器件/切变体

## 适用场景

- 打板前自检 Gerber/BOM/CPL 交付包是否有硬伤
- 让 AI 遥控 EDA 导出体检单并高亮问题器件
- 同值多料号与免费打样尺寸卡线的省钱排雷
- 手焊时用 iBOM 逐行高亮并记录进度

## 场景标签

`代码审查` `文档解析` · 领域:编码与开发

## 证据(README 行号)

> L1: # jlc-fab-verify (`FabVerify`) — 给嘉立创 EDA 装上 AI 遥控器 + 打样前最后一道防翻车门禁
> L50: > **工作原理（100% 本地离线）**：由 **「嘉立创 EDA 扩展（界面与导出）」+「本地校验引擎 `jlc-verify-bridge.exe`（本地铜皮光栅算力 + 内置 `/mcp`）」** 组成。所有图纸与生产包只

## 星数曲线

```mermaid
xychart-beta
    title "xuxiaojiu0701-collab/jlc-fab-verify 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-02"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-31 13 → 2027-01-02 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `e9fd017044eb` · [字段定义](../../DATASET.md)*
