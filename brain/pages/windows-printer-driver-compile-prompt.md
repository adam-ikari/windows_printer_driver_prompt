---
id: windows-printer-driver-compile-prompt
title: "打印驱动编译提示词的固定约束"
category: decision
status: active
tags: [windows, printer-driver, cpp, vs2008, wdk, offline]
created: "2026-12-10T10:24:25"
updated: "2026-12-10T10:45:08"
---

<!-- compiled_truth -->
交付物是 `windows-printer-driver-compile-prompt.md`：一份面向 Qwen2 Coder 的 Markdown 纯提示词，只做 Windows 打印驱动的 C++ 编译与链接修复。

## 固定约束

- 语言：C++（VC9，C++03）；.NET 3.5 只在 `/clr` 或配套托管程序集时涉及。
- 环境：VS2008、Windows SDK v6.0 或 v7.0（同一工程一套）、WDK 7600.16385.1、x86/x64。
- 离线：不得引用网页或“最新版本”；查证只用本地头文件、工程文件、日志。
- 范围：架构、性能、最佳实践、部署、签名、安装、测试方案设计一律 `[超出范围]`；gtest 只处理编译与链接。
- 成功标准：编译通过、链接通过。

## 已定的做法

- 不编造 API、宏、头文件、库名、路径；不确定写 `[待确认]` 并给查找命令。
- 最小改动；保留原编码与换行；不改工具链；不用全局屏蔽警告掩盖问题。
- 证据分级 `[已验证]` / `[推断]` / `[未验证]`；不谎报成功。
- 编码：VC9 没有源码编码开关，靠 BOM 加系统 ANSI 代码页（中文 Windows 为 936）；推荐 GBK 或 UTF-8 with BOM；`.rc` 用 `#pragma code_page`。
- 路径：VS2008/SDK/WDK 只给候选路径，必须用 `where` / `dir` / `reg query` 验证。
- 错误处理从第一条 error 开始，按错误码对照表给最小修复。
- gtest：只能用本地旧版源码；静态库、测试工程、被测库统一运行库与 `_SECURE_SCL`；测试工程用 `PROGRAM`，入口 `main(int, char**)`。


## Timeline

- time: 2026-12-10T10:24:25
  kind: decision
  summary: "Created this page: 打印驱动编译提示词的固定约束"
  source: windows-printer-driver-compile-prompt.md
  affects: [windows-printer-driver-compile-prompt]

- time: 2026-12-10T10:24:31
  kind: decision
  summary: Rewrote compiled_truth to the new best understanding
  source: windows-printer-driver-compile-prompt.md
  affects: [windows-printer-driver-compile-prompt]

- time: 2026-12-10T10:45:08
  kind: decision
  summary: Rewrote compiled_truth to the new best understanding
  source: windows-printer-driver-compile-prompt.md
  affects: [windows-printer-driver-compile-prompt]
