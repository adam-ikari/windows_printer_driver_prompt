---
slug: background
title: Project background
role: project background
updated: "2026-12-10T10:24:17"
---

# Project background

## Why

Qwen2 Coder 对 Windows 工具链和系统操作的记忆不可靠，容易编造 API、路径、编译选项。本项目把 Windows 打印驱动编译修复所需的约束写成一份离线提示词，让模型只依据本地证据工作。

## Goals

- 固定环境：VS2008（VC9）、.NET Framework 3.5、Windows SDK v6.0/v7.0、WDK 7600、x86/x64。
- 只处理 C++ 编译与链接错误，目标是把代码修到能编译通过。
- 用硬性规则、错误码对照表、编码规则和路径候选，把“不许猜”落到可执行的步骤上。
- 交付物是可直接保存为 `.md` 的纯提示词，不少于 1000 字。

## Non-goals

- 架构设计、性能优化、最佳实践、部署、签名、安装、测试方案。
- 联网查文档；升级 VS/SDK/WDK/.NET。
- 内核模式驱动；只覆盖用户模式打印组件（OEM 插件、XPSDrv 过滤器、打印处理器、端口监视器等）。

## Target user

在中文 Windows 上用 VS2008/WDK 维护打印驱动、需要模型协助修编译错误的 C++ 开发者。
