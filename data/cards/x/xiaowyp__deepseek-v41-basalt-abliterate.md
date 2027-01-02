# xiaowyp/deepseek-v41-basalt-abliterate

⭐ 3 · Python · MIT · 推送 2026-12-31 · [GitHub](https://github.com/xiaowyp/deepseek-v41-basalt-abliterate) · [官网](https://huggingface.co/xiaowyp/DeepSeek-V4.1-Flash-1214-STQ-MXFP8-Abliterate-Patch) · 个人维护 · 中文 README

**对 DeepSeek-V4.1 basalt 包做原位可回去拒补丁的 CLI 工具**

针对 DeepSeek-V4.1-Flash-1214 的 .basalt 量化包，以 50 KB 补丁在原位应用 abliteration（去拒）修改，宣称无需重新下载权重，约 15 秒完成，支持 bit-exact restore 回滚。机制上只更新 gguf 段内 62 个 backbone 输出投影（Rank-2 正交投影），不动 routed experts 与 Engram 表；修改前原子写入 undo 文件，提供 inspect/selftest 只读校验与多部件 v3 包支持，唯一依赖 numpy。按 MIT 发布补丁代码与 41 KB 基，不含模型权重。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原位补丁 ~50 KB，无需重新下载 280–375 GiB 权重
- bit-exact restore 回滚，修改前原子写入 undo 备份
- inspect/selftest 只读校验与防重复补丁探针
- 可扩展模型 profile registry，多部件 .basalt v3 支持

## 适用场景

- 对本地已有的 STQ 官方 basalt 包做去拒修改而不用重下权重
- 修改后随时 bit 级还原回官方原始权重
- 用 inspect 先只读验证一个包是否兼容

## 场景标签

 · 领域:LLM 基础设施/模型权重修改

## 证据(README 行号)

> L10: > **No weight re-download required.** Abliterate any `DeepSeek-V4.1-Flash-1214` `.basalt` pack in-place in ~15s wit
> L37: > **Tip:** Stop `basalt` before `apply` / `restore`, then start it again with your existing config. For multi-part 
> L101: 1. **Container Parsing (`container.py`)**: Reads the 64 KiB `.basalt` header (`BASALTMF` v2 or multi-part v3), val

## 星数曲线

```mermaid
xychart-beta
    title "xiaowyp/deepseek-v41-basalt-abliterate 星数(近 2 点)"
    x-axis ["2027-01-01", "2027-01-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2027-01-01 3 → 2027-01-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `9d03ca478a1f` · [字段定义](../../DATASET.md)*
