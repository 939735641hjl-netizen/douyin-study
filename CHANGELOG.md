# Changelog

## v2.1.0 — 2026-06-15

### 新增
- `examples/example-input.md` — 输入格式示例
- `examples/example-output-knowledge.md` — 知识/观点类视频笔记示例
- `examples/example-output-tutorial.md` — 教程/操作类视频笔记示例
- `reviews/boundary-conditions.md` — 调用边界条件（何时触发、何时不触发）
- `reviews/quality-checklist.md` — 生成质量检查清单（保存前自查）
- `reviews/failure-modes.md` — 已知失败模式与处理策略
- `references/obsidian-linking-guide.md` — Obsidian 双向链接最佳实践
- `references/note-structure-principles.md` — 笔记结构原则
- `README.md` — 版本记录

### 变更
- SKILL.md：步骤 4 增加删除 outputs 清理步骤
- SKILL.md：步骤 3d 重写为"知识节点"生成策略，替换原"填表"策略
- SKILL.md：重要原则重写，新增"知识节点不是填表"等 8 条原则

## v2.0.0 — 2026-06-15

### 变更
- 笔记生成从"填表模式"重构为"知识节点模式"：
  - 移除元信息表格（元数据只在 frontmatter）
  - 移除固定分区标题，改为按内容自定义
  - 移除复述检查、课前问题、产生的疑问等过程性区域
  - 链接融入正文句子，不再只在底部关联区域
  - 移除所有空槽位和教学指令
- 模板 `video-learning-template.md` 同步简化

## v1.0.0 — 2026-06-15

### 初始版本
- 基础工作流程：pending.md 读取 → mrcarlsama 提取 → 分析逐字稿 → 生成笔记 → 索引更新
- 支持批量处理和单条处理
- 支持 vault 搜索建立双向链接
- config.json 配置文件支持
