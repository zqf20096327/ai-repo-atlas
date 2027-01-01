# PerryLink/dsh-test-drive

⭐ 17 · TypeScript · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/PerryLink/dsh-test-drive) · [官网](https://www.npmjs.com/package/dsh-test-drive) · 组织维护 · 中文 README

**为 DSH 插件提供隔离安装冒烟测试与结果矩阵的流水线工具**

面向 DeepSeek Harness（DSH）插件的隔离式安装冒烟测试工具：在 mkdtemp 一次性 DSH_HOME 临时根内执行六段流水线（install/config/smoke/capability/uninstall/cleanup），核对 patch 层与启动日志，宿主机 ~/.dsh 全程不读写；输出 schema dsh-test-drive/v1 的结构化 pass/fail 记录，支持单目标 test_drive 工具与 /testdrive 批量矩阵，结果可被 dsh-score 消费。子进程默认剥离凭据并对日志脱敏。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六段可复现流水线：安装→配置核对→无头启动→能力断言→卸载→隔离清理
- 宿主机 ~/.dsh 零触碰，凭据剥离与日志脱敏
- 输出机器可读 dsh-test-drive/v1 记录，支持 JSON+Markdown 兼容性矩阵
- 支持后台批量任务与 drive_report 结果回查

## 适用场景

- 发布 DSH 插件前验证其能否在隔离环境安装并正常启动
- 批量试驾多个插件生成兼容性矩阵供评分流水线使用
- 在不污染本机 ~/.dsh 配置的前提下试用第三方插件

## 场景标签

 · 领域:开发者工具/插件测试

## 证据(README 行号)

> L19: `dsh-test-drive` 是面向 DeepSeek Harness 插件的隔离式安装冒烟实测流水线：每次运行都在独立 `mkdtemp` 临时根（一次性 `DSH_HOME`、一次性工作区与重定向 pnpm store）内
> L46: - **六段可复现流水线**：依次执行 `install`（`dsh plugin add`）→ `config`（`--dump-config` 核对 patch 层）→ `smoke`（无头启动并扫描 loader 失败标记）

## 星数曲线

```mermaid
xychart-beta
    title "PerryLink/dsh-test-drive 星数(近 3 点)"
    x-axis ["2026-12-02", "2026-12-28", "2027-01-01"]
    y-axis "stars" 15 --> 18
    line [16, 17, 17]
```

2026-12-02 16 → 2027-01-01 17（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `8c257518aa00` · [字段定义](../../DATASET.md)*
