# anthropics/buffa

⭐ 1,014 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/anthropics/buffa) · 组织维护

**Rust 的 protobuf 实现：支持 editions、JSON 序列化与零拷贝视图**

纯 Rust 编写的 Protocol Buffers 库，以 editions 为核心抽象，proto2/proto3 作为其中的特性预设；支持二进制、JSON、textproto 三种线格式，生成 owned 与 zero-copy view 两层类型，保留未知字段，提供 no_std + alloc 支持。代码生成可经 buf 远程插件或 buffa-build（build.rs，需 PATH 上有 protoc）完成。README 声明为 pre-1.0，破坏性变更体现在 minor 版本号；proto2 optional 字段的默认值 getter 与 no_std 下的作用域 JSON 解析选项属明确不支持范围。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- editions-first 设计，proto2/proto3 作为特性预设统一处理
- owned/borrowed 双层类型：MyMessageView<'a> 从字节零拷贝读取
- 支持 binary/JSON/textproto 三种编码，JSON 经 serde 集成
- 核心运行时支持 no_std + alloc

## 适用场景

- 在 Rust 项目中生成并使用 protobuf 消息类型
- 以零拷贝 view 方式解码二进制 protobuf 数据
- 在无 std 环境（嵌入式等）使用 protobuf 序列化
- 通过 protoc 插件或 buf 远程插件批量生成代码

## 场景标签

 · 领域:开发工具/序列化库

## 证据(README 行号)

> L11: A pure-Rust Protocol Buffers implementation with first-class protobuf editions support. Written by Claude and frien
> L134: |`buffa`|Core runtime: `Message` trait, wire format codec, `no_std` support|

## 星数曲线

```mermaid
xychart-beta
    title "anthropics/buffa 星数(近 23 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 950 --> 1016
    line [955, 956, 960, 961, 962, 964, 963, 962, 964, 966, 968, 972, 976, 978, 980, 981, 983, 992, 994, 997, 1008, 1011, 1011]
```

2026-12-03 955 → 2027-01-02 1,011（+56）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `69606a8897e7` · [字段定义](../../DATASET.md)*
