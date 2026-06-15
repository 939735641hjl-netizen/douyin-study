# 输出示例：教程/操作类视频

> 对应：某 AI 工具博主讲解技术框架（约 3 分钟）
> 类型：教程 + 框架讲解

---
title: "某技术框架的设计原则"
source: "https://v.douyin.com/example-tutorial/"
author: "某技术博主"
date: 2026-06-14
watched: {{date}}
tags:
  - 开发工具
  - 框架设计
  - 最佳实践
---

# 某技术框架的设计原则

> 某技术博主 · 3 分钟

## 为什么大多数人的做法不够好

很多人做一个东西就是一个文件完事。离专业级差得太远。

**核心公式：入门版靠嘴说 → 标准版给文档 → 增强版给脚本 → 产品级要有一套体系。**

## 四层结构

### 第一层：基础版
```
project/
  MAIN.md          ← 项目的"大脑"
```

### 第二层：标准版
```
project/
  MAIN.md
  examples/         ← 输入/输出案例
  reviews/          ← 规则与约束：什么时候调用、什么时候不调用
```
`reviews/` 定义了**边界条件**。

### 第三层：增强版
```
project/
  MAIN.md
  examples/  reviews/
  scripts/          ← 执行脚本
  templates/        ← 可复用模板
  references/       ← 小型知识库
```
`references/` 相当于 [[第二大脑]] 的微型版。

### 第四层：专业版
```
project/
  MAIN.md
  examples/  reviews/  scripts/  templates/  references/
  tests/            ← 测试用例
  config/           ← 配置文件
  README.md         ← 版本迭代记录
```

## 映射到你的工作流

| 层级 | 通用结构 | 你的对应 |
|------|---------|---------|
| 大脑 | `MAIN.md` | [[项目配置]] |
| 案例 | `examples/` | [[使用手册]] |
| 规则 | `reviews/` | 自定义命令 |
| 模板 | `templates/` | 模板文件 |
| 知识库 | `references/` | [[知识库框架]] |
| 版本 | `README.md` | 版本记录 |

## 关联

- [[项目配置]] — 项目的入口文件
- [[第二大脑]] — `references/` 就是微型知识库
- [[自动化]] — 结构化减少重复工作

## 行动

- [ ] 对照四层模型检查现有项目
- [ ] 建立版本记录文件追踪每一次重大修改
- [ ] 下次新建项目从第二层起步
