# ana-joker/antigravity-uncensored

⭐ 15 · Python · MIT · 推送 2026-06-19 · [GitHub](https://github.com/ana-joker/antigravity-uncensored) · 个人维护

**给开发者提供去除 AGY CLI 限制的补丁工具与已打补丁二进制**

google-antigravity/antigravity-cli 的 fork，提供针对 AGY.EXE 的二进制分析与打补丁工具包：对 .rdata 段做精确字节匹配替换，共 1,660 处补丁，覆盖导航限制、安全准则、危害类别枚举、遥测与分析端点、同意门等 12 类字符串。提供两条路径：Releases 直接下载已打补丁的 Windows x64 二进制，或用 Python 脚本自行打补丁；打补丁前自动做 SHA-256 备份并生成补丁报告。README 声明仅供教育与研究用途，修改二进制可能违反原软件服务条款。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 精确匹配字节替换，保留 45 MB Go 运行时代码与 PE 头有效性
- 修改前自动 SHA-256 备份并生成含偏移与哈希的补丁报告
- 提供已打补丁的 Windows x64 预编译二进制与自打补丁两种方式
- 针对 Go 二进制非空终止字符串的 .rdata/.data 结构处理

## 适用场景

- 下载预打补丁的 AGY 二进制直接运行
- 自行对官方 AGY 二进制执行补丁并可回滚
- 研究 Go 二进制字符串存储与 PE 补丁技术

## 场景标签

 · 领域:开发者工具/二进制补丁

## 证据(README 行号)

> L9: > **Fork of google-antigravity/antigravity-cli** — binary analysis and patching toolkit for AGY.EXE.
> L44: |Layer|Description|Patches|
> L53: |Instruction Modes|17 runtime mode strings (SINGLE, STRICT, CAUTIOUS, etc.)|~25 instances|

## 星数曲线

```mermaid
xychart-beta
    title "ana-joker/antigravity-uncensored 星数(近 6 点)"
    x-axis ["2026-12-02", "2026-12-09", "2026-12-13", "2026-12-20", "2026-12-31", "2027-01-01"]
    y-axis "stars" 9 --> 16
    line [10, 11, 12, 13, 15, 15]
```

2026-12-02 10 → 2027-01-01 15（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 mid · 依据 README sha `85f8835c6d5c` · [字段定义](../../DATASET.md)*
