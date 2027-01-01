# febeling/rb-libsvm

⭐ 279 · C++ · BSD-3-Clause · 推送 2026-12-29 · [GitHub](https://github.com/febeling/rb-libsvm) · 个人维护

**LIBSVM 的 Ruby 绑定：在 Ruby 中训练/使用 SVM 分类器**

为 LIBSVM 库提供 Ruby 语言绑定的 gem，使 Ruby 程序可直接调用 SVM 训练与分类功能。LIBSVM 由台湾大学 Chih-Chung Chang 与 Chih-Jen Lin 编写，本 gem 内置 libsvm 3.37，无外部依赖。从源码构建（默认面向 OS X 打包）需 Xcode 命令行工具中的编译器。通过 gem install 安装，支持 Bundler 集成，但 LIBSVM 自带的命令行预处理与调参工具不包含在内。另存在 JRuby 实现 jrb-libsvm 及其他 Ruby 绑定。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内置 libsvm 3.37，无额外依赖
- gem install 一条命令安装
- 支持 Bundler/Gemfile 集成（require 名为 libsvm）
- 存在 JRuby 实现 jrb-libsvm

## 适用场景

- 在 Ruby 项目中训练和使用 SVM 分类模型
- 在 Rails 环境中通过 Bundler 引入 SVM 能力
- 文本分类等 Ruby 机器学习任务

## 场景标签

 · 领域:机器学习/开发工具

## 证据(README 行号)

> L6: This package provides Ruby bindings to the [LIBSVM][] library. SVM
> L7: is a machine learning and classification algorithm, and LIBSVM is a
> L28: Currently this package includes libsvm version 3.37.

## 星数曲线

```mermaid
xychart-beta
    title "febeling/rb-libsvm 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 278 --> 280
    line [279, 279]
```

2026-12-31 279 → 2027-01-01 279（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `a3a012b9f4fa` · [字段定义](../../DATASET.md)*
