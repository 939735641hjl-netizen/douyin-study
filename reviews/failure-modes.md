# 已知失败模式与处理

## 1. MrCarlsama 提取失败

**表现**：`run_one.py` 返回 `ok: false` 或超时

**处理**：
1. 检查错误类型：URL 无效 / 视频已删除 / 需要 Cookie / 网络超时
2. URL 无效 → 告知用户检查链接
3. 视频已删除 → 跳过该链接，继续处理下一条
4. 需要 Cookie → 按 mrcarlsama 的 auto-retry 协议走访客态 Cookie
5. 网络超时 → 重试一次，仍失败则跳过

## 2. ASR 输出为空

**表现**：`transcript_chars: 0` 或 `word_count: 0`

**处理**：
1. 检查视频是否有语音（可能纯画面/纯音乐）
2. 纯画面视频 → 跳过 ASR，只用正文.md 的元数据生成简短笔记
3. whisper 模型降级 → faster-whisper 自带降级链（large-v3 → ... → tiny）

## 3. Vault 搜索无关联

**表现**：grep 返回空

**处理**：关联区域留空，不要生造链接。正常情况。

## 4. 模板文件不存在

**表现**：`templates/video-learning-template.md` 读不到

**处理**：使用 SKILL.md 中硬编码的内置模板结构生成（frontmatter + 自然分区 + 关联 + 行动）。

## 5. 索引目录不存在

**表现**：配置的 `indexes_folder` 目录不存在

**处理**：自动 `mkdir -p` 创建，不询问用户。

## 6. 同一条链接重复处理

**表现**：链接在 `processed.md` 中已存在

**处理**：提示用户"该链接已在 YYYY-MM-DD 处理过"，询问是否重新处理。不要静默跳过。
