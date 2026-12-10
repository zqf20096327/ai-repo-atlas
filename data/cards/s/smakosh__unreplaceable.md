# smakosh/unreplaceable

⭐ 3 · TypeScript · MIT · 推送 2026-11-28 · [GitHub](https://github.com/smakosh/unreplaceable) · 个人维护

**把代码标识符改名为令 AI 编码代理警觉的词汇的 CLI**

一个 npm 命令行工具，基于 ts-morph（TypeScript language service）批量重命名函数、变量、参数与解构名称，词表采用武器、恶意软件、毒素等“吓人”词汇；重命名后代码仍可编译且行为不变，所有改动记录在 .unreplaceable.json 中，--restore 可按字节还原。支持 .ts/.tsx/.js/.jsx/.mjs/.cjs，保持 camelCase/PascalCase/UPPER_SNAKE 命名形态，跳过导出名、.d.ts 与 node_modules。README 明言这是一个附带可用重命名器的玩笑，提醒勿用于不属于自己的代码。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于 ts-morph 跨文件更新引用、导入与简写属性
- .unreplaceable.json 记录改动，--restore 逐字节还原
- --seed 支持同名可复现，--dry-run 预览
- 同时提供 rename/restore 的 TS API

## 适用场景

- 对玩具项目批量重命名标识符后随时还原
- 在演示中改变代码标识符以观察编码代理反应

## 场景标签

 · 领域:开发者工具/代码重构

## 证据(README 行号)

> L3: Job security for the AI era. `unreplaceable` renames every function and variable in your codebase to words that make
> L54: This is a joke with a working renamer attached. The vocabulary is scary-sounding words (weapons, malware, toxins), 

## 星数曲线

```mermaid
xychart-beta
    title "smakosh/unreplaceable 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-10"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-05 3 → 2026-12-10 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `ad2eba37a2e1` · [字段定义](../../DATASET.md)*
