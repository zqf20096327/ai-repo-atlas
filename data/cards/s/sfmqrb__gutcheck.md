# sfmqrb/gutcheck

⭐ 14 · Rust · MIT · 推送 2026-11-13 · [GitHub](https://github.com/sfmqrb/gutcheck) · 个人维护

**本地语义 grep CLI：用自然语言问题按语义筛选行与日志**

一个以单个 Rust 二进制分发的命令行工具，对文本的行、段落、JSON 记录或 diff 块回答自然语言问题并按相关度过滤/排序，用法与 grep 习惯对齐（-n -H -l -q -m -v -r -C 等标志与退出码 0/1/2 延续）。完全在本地 CPU 推理，不需要 API key，数据不出本机；首次运行下载 1.3 GB 模型（Apache-2.0 许可，运行时获取）。提供 install.sh、Homebrew tap 与 cargo 源码安装三种途径，Linux x86_64 与 macOS arm64 可用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 Rust 二进制，本地 CPU 推理，无 API key
- grep 兼容的标志与退出码（-n -H -l -q -m -v -r -C）
- 内置命名问题（@secret）与 diff/日志专用模式
- 首次运行下载 1.3 GB Apache-2.0 模型

## 适用场景

- 在日志里语义筛出描述错误或攻击的行
- 检查 git diff 是否移除了安全检查
- 检测源码目录中的密钥泄露
- 对客服文本按 bug/billing/question 分类统计

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L3: **`grep` for meaning.** Ask a plain-English question about every line, paragraph, JSON record or diff hunk. Runs on 
> L16: gutcheck -n "is this a bug report?" issues.txt                  # filter, grep-style

## 星数曲线

```mermaid
xychart-beta
    title "sfmqrb/gutcheck 星数(近 3 点)"
    x-axis ["2026-12-04", "2026-12-09", "2027-01-02"]
    y-axis "stars" 13 --> 16
    line [15, 14, 14]
```

2026-12-04 15 → 2027-01-02 14（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `684917899fbe` · [字段定义](../../DATASET.md)*
