# 输入示例

## 单条链接

用户通过 `/douyin-study` 斜杠命令或直接贴链接触发：

```
/douyin-study 复制打开抖音，看看【某作者】的作品... https://v.douyin.com/example123/
```

提取出的干净 URL：`https://v.douyin.com/example123/`

> 注意：用户贴的抖音分享文本中包含作者名、话题标签等噪声。Skill 会自动提取干净的 URL。

## 批量处理（pending.md）

在 vault 的 `.douyin-study/pending.md` 中添加链接，一行一条：

```markdown
https://v.douyin.com/xxxxxxxxx/
https://v.douyin.com/yyyyyyyyy/
```

运行 `/douyin-study`（无参数）逐条处理。
