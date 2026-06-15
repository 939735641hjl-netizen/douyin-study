---
name: douyin-study
description: "分析抖音收藏视频，提取知识并生成 Obsidian 学习笔记。需要 MrCarlsama Social Transcriber Skill 解析视频内容。"
---

# Douyin Study — 抖音视频学习分析

将抖音收藏链接转化为结构化的 Obsidian 学习笔记，自动提炼知识点、建立双向链接。

## Skill 文件导航

| 文件 | 用途 | 何时读 |
|------|------|--------|
| `SKILL.md` | 主指令（本文件） | 每次调用必读 |
| `examples/example-input.md` | 输入格式示例 | 不确定用户输入是否合法时 |
| `examples/example-output-knowledge.md` | 知识类视频笔记示例 | 不确定输出格式时 |
| `examples/example-output-tutorial.md` | 教程类视频笔记示例 | 操作/框架类视频参考 |
| `reviews/boundary-conditions.md` | 调用边界条件 | 不确定是否该触发此 skill 时 |
| `reviews/quality-checklist.md` | 生成质量检查清单 | **保存笔记前必查** |
| `reviews/failure-modes.md` | 已知失败模式与处理 | 任一步骤出错时 |
| `references/obsidian-linking-guide.md` | 双向链接最佳实践 | 生成链接时参考 |
| `references/note-structure-principles.md` | 笔记结构原则 | 组织笔记内容时参考 |
| `README.md` | 项目文档 | 了解安装和使用方法 |
| `CHANGELOG.md` | 版本变更记录 | 追踪功能变化 |
| `config/config.example.json` | 配置文件模板 | 首次设置时参考 |

## 前置条件

### 必需
- Obsidian vault（自动检测，见"识别仓库位置"）
- [MrCarlsama Social Transcriber Skill](https://github.com/MrCarlsama/mrcarlsama-social-transcriber-skill) 已安装并可用

### 识别仓库位置

按以下优先级自动检测 Obsidian vault：

1. **配置文件**：读取 `.douyin-study/config.json` 中的 `vault_path`（模板见 `config/config.example.json`）
2. **当前项目**：检查当前工作目录是否包含 `.obsidian/` 目录
3. **用户目录扫描**：在 macOS 下搜索 `~/Documents` 和 `~/Library/Mobile Documents`，Linux 下搜索 `~/Documents`，Windows 下搜索用户文档目录
4. **用户指定**：以上都找不到时询问用户

检测到 vault 后，`.douyin-study/` 目录位于 vault 根目录下。

### 笔记模板

默认读取 vault 的 `templates/video-learning-template.md`。如果 vault 中不存在，使用 skill 自带的 `templates/video-learning-template.md` 作为内置默认模板。

### 配置文件（可选）

vault 中的 `.douyin-study/config.json`：
```json
{
  "vault_path": "/path/to/vault",
  "notes_folder": "Resources-资源/douyin",
  "indexes_folder": "Resources-资源/indexes",
  "template_path": "templates/video-learning-template.md"
}
```

所有字段可选，未填的在运行时询问用户。

## 工作流程

### 步骤 1：读取待处理队列

读取 vault 中的 `.douyin-study/pending.md`，提取所有抖音链接。

如果文件不存在或为空，提示用户：
> "pending.md 中没有待处理的链接。请在 `.douyin-study/pending.md` 中添加抖音分享链接，一行一条。"

### 步骤 2：确认输出位置

询问用户：
- **笔记输出目录**：生成的视频学习笔记存放到 vault 的哪个目录？
- **索引输出目录**：主题索引存放到哪个目录？

如果用户之前已经指定过（可从配置或对话历史获取），直接使用上次的选择。

### 步骤 3：逐条处理视频

对 `pending.md` 中的每条链接，依次执行：

#### 3a. 提取视频内容（MrCarlsama Skill）

调用 `mrcarlsama-social-transcriber` skill，传入抖音链接。

该 skill 会输出：
```
outputs/YYYY-MM-DD[douyin][标题]/
  标题原始逐字稿.md       ← 核心：ASR 转写稿（带时间戳）
  标题原始逐字稿.txt       ← 纯文本版
  标题正文.md             ← 平台元数据（标题、描述、互动数据）
  _meta/manifest.json     ← 结构化元数据
```

**如果 MrCarlsama Skill 不可用**，提示用户安装：
> "需要 MrCarlsama Social Transcriber Skill 来提取视频内容。请先安装：https://github.com/MrCarlsama/mrcarlsama-social-transcriber-skill"

**如果提取失败**，参考 `reviews/failure-modes.md` 第 1-2 节的分类处理策略。

#### 3b. 分析逐字稿

读取逐字稿 `.md` 文件和元数据 `manifest.json`，提炼：

- **标题**：视频标题（取 frontmatter 的 title）
- **频道/作者**：作者名
- **时长**：视频时长
- **标签**：2-5 个主题标签，用于分类和搜索
- **核心概念**（1-3 个）：每个概念包含——
  - 一句话定义
  - 类比或例子
  - 时间戳
- **关键步骤/流程**（如果是操作类视频）：步骤表（操作、注意事项、时间戳）
- **一个收获**：如果只能记住一点，是什么
- **行动清单**：1-2 条可执行的实践建议

#### 3c. 搜索 vault 建立关联

在生成笔记之前，搜索 vault 中已有的笔记：

1. 按**标题**搜索：查找与视频主题相关的笔记
2. 按**标签**搜索：查找相同标签的笔记
3. 按**内容关键词**搜索：用概念关键词搜索笔记正文

对每个匹配的已有笔记：
- 将 `[[已有笔记名]]` 写入新笔记的"关联"区域
- **反向链接**：在已有笔记中添加 `[[新笔记名]]` 引用

#### 3d. 生成视频学习笔记

使用用户提供的模板 `templates/video-learning-template.md`，以**知识节点**而非"填表"的方式生成笔记。

**核心原则：**

- **元数据只放 frontmatter**：title、source（视频链接）、author、date（发布日期）、watched（观看日期 {{date}}）、tags。不要在正文中重复表格。
- **链接融入正文**：当正文提到 vault 中已有的概念/人名/笔记时，直接在句子中加 `[[双向链接]]`，不要把所有链接关在底部专门的"关联"区域。
- **按内容自定义分区**：不要机械套用固定标题。根据视频实际内容，用 2-3 个自然的小标题组织信息。
- **概念用段落而非表单**：每个核心概念用一段连贯的 prose 表达（一句话定义 + 例子/类比融入段落），不要用"定义/例子/时间戳"的表单格式。
- **删除空槽位**：没有内容的区域不出现。不要留"3. "这种空白待填项。
- **指令留在模板阶段**：模板中的教学注释（如"规则：听完后暂停…"）不应该出现在最终笔记中。

**模板映射（新结构）：**

| 模板占位符 | 填充内容 |
|-----------|---------|
| `{{title}}` | 视频标题（清理后的纯文本） |
| `{{author}}` | 作者名 |
| `{{duration}}` | 视频时长，如"5分钟" |
| `{{why_matters}}` | 自然的小标题，概括"为什么这个视频值得看" |
| `{{core_insight_paragraph}}` | 1-2 段话概括视频的核心论点/信息。如果 vault 有相关笔记，在这里自然地链过去 |
| `{{content_section_1}}` / `{{content_section_2}}` | 按内容自定义 2-3 个分区，每个分区有描述性标题 + 连贯段落。把 vault 匹配到的概念链在正文中 |
| 关联区域 | 列出 `[[匹配到的已有笔记]]` — 一句话说明关联。只列正文中没自然提到但确实相关的笔记 |
| 行动区域 | 1-3 条可执行的下一步 |

**不在笔记中出现的区域：** 复述检查、课前问题、产生的疑问——这些是学习过程，不是知识沉淀。如果要追踪，引导用户在 daily note 中记录。

保存到用户指定的笔记目录，文件名：`YYYY-MM-DD-标题.md`

**保存前自查**：对照 `reviews/quality-checklist.md` 逐项检查结构和内容。检查通过后再 Write。

#### 3e. 更新主题索引

在用户指定的索引目录中：

1. 检查是否已有与新笔记标签匹配的索引文件
2. 如果有 → 在对应索引文件中追加新笔记条目
3. 如果没有 → 创建新索引文件，写入初始条目

索引文件格式：
```markdown
# 主题名

> 自动聚合，最后更新：YYYY-MM-DD

## 笔记列表

- [[笔记1]] — 一句话摘要
- [[笔记2]] — 一句话摘要
```

### 步骤 4：清理

全部链接处理完毕后：

1. **删除 outputs 目录**：删除 `outputs/` 下对应的视频输出目录（原始视频、音频、逐字稿），释放磁盘空间。最终笔记已经包含了提炼后的知识，原始数据不需要保留。
2. 将已处理的链接从 `pending.md` 移除
3. 在 `processed.md` 表格中追加处理记录：日期、链接、生成笔记路径
4. 报告处理结果：
   > "处理完成：N 条视频 → N 条笔记 → notes/xxx/，索引已更新，原始数据已清理"

## 单条处理

用户也可以单独处理一条链接：

```
/douyin-study --url https://v.douyin.com/xxxxx/
```

流程与批量处理相同（步骤 2-4），但不涉及 pending.md。单条处理完成后同样需要删除 outputs 目录、更新 processed.md。

## 重要原则

- **知识节点，不是填表**：最终笔记是一个独立可读的知识节点，不是一份被填满的表单。正文用连贯的段落组织，不用"定义/例子/时间戳"的拆解格式。
- **链接融入正文**：`[[双向链接]]` 出现在句子中，不是堆在底部。正文提到 vault 已有概念时当场链接——这才是 Obsidian 的双向链接价值。
- **元数据只在 frontmatter**：不在正文重复元信息表格。frontmatter 是 Obsidian 的规范数据层，Dataview 和搜索都基于它。
- **不留空白槽位**：没有内容 = 不出现该区域。不要让笔记里挂着"3. "这样的空位。
- **匹配不强制**：搜索 vault 找不到相关笔记时，关联区域留空，不要生造链接。
- **同作者关联**：同一作者的多条视频笔记自动互相链接。
- **幂等性**：处理前检查链接是否已在 processed.md 中，避免重复处理。
- **处理后清理**：生成笔记后立即删除 `outputs/` 中的原始视频/音频/逐字稿，释放空间。
