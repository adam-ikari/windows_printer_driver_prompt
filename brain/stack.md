---
slug: stack
title: Tech stack
role: tech-stack choices
updated: "2026-12-10T10:45:02"
---

# Tech stack

## Technology choices

| domain | candidates | decision | rationale |
| --- | --- | --- | --- |
| 语言 | C++ / C# | C++ | 用户指定；VC9 只支持到 C++03 |
| 编译器 | VS2008（VC9） | VS2008 | 环境固定，不升级 |
| 托管运行时 | .NET Framework 3.5 | .NET 3.5 | 仅在 `/clr` 或配套托管程序集时涉及 |
| Windows SDK | v6.0 / v7.0 | 同一工程只用一套 | 混用导致 C2011 / C2065 |
| 驱动工具链 | WDK for Windows 7（7600.16385.1） | WDK 7600 | 环境固定 |
| 目标平台 | x86 / x64 | 按工程 | 指针宽度不同，obj 不能混链 |
| 网络 | 在线 / 离线 | 离线 | 不能查网页，只靠本地证据 |
| 源码编码 | GBK/936 / UTF-8 with BOM | 二选一，全工程统一 | VC9 没有源码编码开关 |
| 单元测试 | gtest（本地旧版源码） | gtest 静态库 + PROGRAM 测试工程 | VC9 只能编 C++03 版本；离线不能下载 |
| 交付格式 | Markdown | Markdown 纯提示词 | 用户要求 |

## Decision mindmap

```mermaid
graph LR
  D[打印驱动编译提示词] --> L[C++]
  D --> T[VS2008 / VC9]
  D --> S[SDK v6.0 或 v7.0]
  D --> W[WDK 7600]
  D --> G[gtest 单元测试]
  D --> O[离线]
  L --> P[只修编译与链接]
```

## Open items

- 具体驱动类型（OEM 插件 / XPSDrv 过滤器 / 端口监视器）尚未确定，文档目前并列覆盖。
- SDK 用 v6.0 还是 v7.0 由实际工程决定，文档不预设。
- gtest 的具体版本未定，必须是本机 VC9 能编译的旧版本。
