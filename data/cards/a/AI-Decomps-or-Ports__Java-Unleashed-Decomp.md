# AI-Decomps-or-Ports/Java-Unleashed-Decomp

⭐ 3 · Java · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/AI-Decomps-or-Ports/Java-Unleashed-Decomp) · 个人维护

**为逆向移植者提供 Sonic Unleashed J2ME 版的可验证反编译源码**

对 Gameloft 2009 年 J2ME 版 Sonic Unleashed（176×220，1.2.9）的非官方反编译研究仓库：不含任何游戏资产，需自备正版 .jar。核心机制是方法级字节码验证——451 个方法中 447 个（99.11%）重编译后与原版指令一致，并通过 CI 对每次提交做完整校验与模拟器启动测试。开发过程大量使用 AI（Claude、ChatGPT）做重命名、注释与工具编写，所有 AI 产出均经验证器逐方法核对，提交带 AI-assisted 标记。仅支持该特定零售文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 447/451 方法（99.11%）经字节码验证与原版指令一致
- CI 自动执行工具测试、游戏文件防护、编译与模拟器启动对比
- 927 个字段/方法名全部从代码行为推断并映射回混淆原名
- docs/formats/ 提供数据格式字节布局文档供移植使用

## 适用场景

- 为该游戏制作 Android 等平台移植版
- 研究 J2ME 游戏的字节码结构与混淆还原方法
- 查阅游戏数据文件的格式布局文档

## 场景标签

 · 领域:逆向工程/游戏保存

## 证据(README 行号)

> L28: A decompilation of **Sonic Unleashed for J2ME mobile phones** (Gameloft, 2009): the 2D
> L145: ## AI disclosure
> L174: method**, against the bytecode of the original game (`unleashed-tools verify`). A method only

## 星数曲线

```mermaid
xychart-beta
    title "AI-Decomps-or-Ports/Java-Unleashed-Decomp 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-23"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-23 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `a578b0064a7a` · [字段定义](../../DATASET.md)*
