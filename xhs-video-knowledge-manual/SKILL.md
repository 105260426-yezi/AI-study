---
name: xhs-video-knowledge-manual
description: 小红书博主知识手册整理。从小红书视频博主的全部视频中提取音频、语音转写、整理成结构化知识手册(MD+HTML)。适用于用户要求"把某个博主的视频内容整理成手册/文档/知识库"或"提取博主口播内容"时。
version: 1.0.0
enabled_at: 1787190813171
---

# 小红书视频博主→完整口播知识手册

将任意小红书视频博主的全部视频，经过音频提取、语音识别、人工校对、主题整理，输出为结构化知识手册（Markdown + 交互式 HTML）。

---

## 前置条件

1. **xiaohongshu-mcp** 已安装并运行（`~/.local/bin/xiaohongshu-mcp -headless=true` 监听 `:18060`）
2. **ffmpeg** 已安装（`brew install ffmpeg`）
3. **whisper-cli** 已安装（`/opt/homebrew/bin/whisper-cli`），模型文件 `ggml-large-v3-turbo.bin` 已下载到 `~/.local/share/whisper/` 或 `/tmp/`
4. 工作目录准备：`/tmp/xhs_audio/`、`/tmp/xhs_txt/`

---

## Steps

### Step 1：获取博主全部笔记元数据

```bash
# 先拿博主主页信息（确认 user_id）
qw_mcp_call xiaohongshu-mcp::user_profile { "user_id": "<博主user_id>" }

# 分页拉取全部笔记（每页约20条，cursor翻页）
qw_mcp_call xiaohongshu-mcp::list_feeds { "user_id": "<博主user_id>", "cursor": "" }
# 持续翻页直到 has_more=false
```

将全部笔记 JSON 合并保存为 `/tmp/all_notes.json`。

### Step 2：逐条获取视频详情（含 CDN 流地址）

```bash
# get_feed_detail 带浏览器自动化，每条30-60秒，建议并行3条
qw_mcp_call xiaohongshu-mcp::get_feed_detail { "note_id": "<note_id>" }
```

**关键字段路径**：`note.video.media.stream` → 选 `streamType=259`（720p H264）或 `261`（1080p）→ 取 `masterUrl`。

**并行策略**：每批3条同时发起，等全部返回后发下一批。将每条的 masterUrl 和元数据（标题、发布时间、noteId）追加到 `/tmp/all_notes.json`。

### Step 3：批量下载音频

创建 `/tmp/dl_audio.sh`：

```bash
#!/bin/bash
# 幂等：已存在且 >200 字节的跳过
AUDIO_DIR="/tmp/xhs_audio"
mkdir -p "$AUDIO_DIR"

declare -A URLS=(
  ["01_标题缩写"]="https://cdn-url..."
  # ... 逐条填入
)

for key in "${!URLS[@]}"; do
  OUT="$AUDIO_DIR/${key}.wav"
  [ -f "$OUT" ] && [ $(stat -f%z "$OUT" 2>/dev/null || stat -c%s "$OUT") -gt 200 ] && continue
  ffmpeg -y -i "${URLS[$key]}" -vn -ar 16000 -ac 1 "$OUT" 2>/dev/null
  echo "Done: $key"
done
echo "ALL AUDIO DONE"
```

**运行方式**（防止 2 分钟超时）：
```bash
nohup bash /tmp/dl_audio.sh > /tmp/dl_audio.log 2>&1 &
```

**验证**：
```bash
ls /tmp/xhs_audio/*.wav | wc -l          # 应等于视频总数
find /tmp/xhs_audio -size -200c -name "*.wav"  # 应为空（无截断文件）
```

**CDN 截断检测**：对每个 WAV 用 ffprobe 检查时长：
```bash
ffprobe -v error -show_entries format=duration -of csv=p=0 file.wav
```
时长明显短于视频时长（差 >30s）的标记为截断，在最终手册中注明。

### Step 4：批量语音转写

创建 `/tmp/transcribe_all.sh`：

```bash
#!/bin/bash
MODEL="/path/to/ggml-large-v3-turbo.bin"
AUDIO_DIR="/tmp/xhs_audio"
TXT_DIR="/tmp/xhs_txt"
mkdir -p "$TXT_DIR"

for wav in "$AUDIO_DIR"/*.wav; do
  base=$(basename "$wav" .wav)
  OUT="$TXT_DIR/${base}.txt"
  [ -f "$OUT" ] && [ $(stat -f%z "$OUT" 2>/dev/null || stat -c%s "$OUT") -gt 200 ] && continue
  /opt/homebrew/bin/whisper-cli -m "$MODEL" -f "$wav" -l zh -otxt -of "$TXT_DIR/$base" --no-prints -t 8
  echo "Transcribed: $base"
done
echo "ALL TRANSCRIPTION DONE"
```

**运行方式**：
```bash
nohup bash /tmp/transcribe_all.sh > /tmp/transcribe.log 2>&1 &
```

每条视频约 30-90 秒转写时间（M1/M2 芯片），36 条视频约 20-40 分钟总计。

**验证**：
```bash
ls /tmp/xhs_txt/*.txt | wc -l   # 应等于视频总数
wc -c /tmp/xhs_txt/*.txt | tail -1  # 总字节数，中文视频36条通常 80K-120K bytes
```

### Step 5：合并元数据 + 转写文本

创建 `/tmp/full_transcripts.txt`，格式：

```
=== 第01条 ===
标题：XXX
发布时间：2026-06-21
noteId: xxx
描述：xxx

【口播原文】
（转写内容）

=== 第02条 ===
...
```

按发布时间排序。这个文件是后续写手册的唯一输入源。

### Step 6：ASR 误识别校正

中文财经领域的常见误识别对照表（在撰写手册时逐一替换）：

| 误识别 | 正确 |
|--------|------|
| 镜头/订投/硬头 | 定投 |
| 护生300/护身300 | 沪深300 |
| 拉斯达克 | 纳斯达克 |
| 比股500 | 标普500 |
| 厂内/厂外 | 场内/场外 |
| 指引 | 止盈 |
| 宽机/宽地/宽级 | 宽基 |
| 基存金 | 积存金 |
| 毛定效应 | 锚定效应 |
| 负利 | 复利 |
| 生见少年 | 商界少年 |

不同博主的领域词不同，需根据实际内容建立当次的校正表。

### Step 7：撰写结构化知识手册（Markdown）

阅读 `/tmp/full_transcripts.txt` 全文，按以下原则组织：

1. **按主题聚类**，不按视频发布顺序。一个主题可能横跨多条视频。
2. **保留原话**：核心观点、金句、类比用 `>` blockquote 引用博主原话。
3. **数字交叉核对**：口播数字与文案/简介有冲突时以文案为准，并注明。
4. **标注来源**：每个知识点后标注视频序号（如 7-13 = 7月13日），便于回溯。
5. **补充说明**：对明显口误、数量级错误、专业术语做行内注释。
6. **截断声明**：音轨截断的视频在涉及段落注明「（音轨末尾截断）」。

输出结构参考：

```markdown
# 博主名｜知识手册（完整口播版）

> 素材来源 / 版本说明 / 整理时间

## 目录（列出所有部分标题）

# 第一部分 主题名
## 1.1 子话题
正文...
> 「博主原话」

# 第二部分 ...

附录 A 视频完整清单（表格）
附录 B 推荐资源
```

### Step 8：生成交互式 HTML

用 Python 脚本将 MD 转为单文件 HTML，设计规范：

- **扁平设计**：CSS 变量控色，无渐变、无阴影、无模糊
- **布局**：顶部导航栏（部分 pill 按钮 + 搜索框）、阅读进度条、Hero 区（统计数据网格）、左侧固定 TOC、正文卡片式分区
- **交互**：搜索高亮、返回顶部、响应式（移动端隐藏侧边栏）
- **打印友好**：`@media print` 隐藏导航/搜索，正文全宽
- **引用样式**：金色左边框 + 浅金背景，突出原话

脚本核心逻辑：
```python
# 1. 按 # 拆分 parts，按 ## 拆分 subsections
# 2. 逐行判断 block 类型：paragraph / blockquote / table / list
# 3. 内联格式：**bold** → <strong>，「」→ <span class="cn-quote">
# 4. 生成 TOC、stats（部分数/引用数/小节数）、导航 JS
# 5. 输出到 outputs/ 目录
```

运行：
```bash
python3 /tmp/build_html.py
```

### Step 9：验证与交付

1. 检查 HTML 文件大小合理（通常 50-100KB）
2. 用 `grep -c '<blockquote' output.html` 确认引用数量
3. 用 `grep -c '<article' output.html` 确认小节数量
4. 确认搜索功能可用（打开 HTML 搜索关键词）
5. 将 MD + HTML 都放入 `outputs/` 目录，用 present_files 交付

---

## Pitfalls

- **2 分钟超时**：音频下载和转写都是长时间任务，必须用 `nohup ... &` 后台运行，用 `tail -5 log` 轮询进度。
- **CDN 签名过期**：masterUrl 有时效（约 2 小时），Step 2 拿到 URL 后应尽快执行 Step 3。如果过期重新调用 `get_feed_detail`。
- **幂等设计**：所有批处理脚本检查输出文件 >200 bytes 才跳过，这样中途失败可安全重跑。
- **get_feed_detail 并发限制**：超过 3 条并行会触发风控，建议每批 3 条。
- **whisper 中文误识别**：财经/医疗/法律等专业领域误识别率高，必须建领域校正表。
- **视频 vs 图文**：`list_feeds` 返回的笔记可能包含图文笔记（无 video 字段），需过滤 `note.type == "video"` 或检查 `video.media` 是否存在。
- **流格式选择**：优先选 streamType=259（720p H264），体积小、兼容性好；1080p 文件大但音质无区别（音轨相同）。
- **stat 命令兼容**：macOS 用 `stat -f%z`，Linux 用 `stat -c%s`，脚本里做兼容判断。

---

## Verification

- [ ] 音频文件数 = 视频笔记数
- [ ] 转写文件数 = 音频文件数
- [ ] 转写总字数合理（中文博主，每分钟约 200-300 字，10 分钟视频约 2000-3000 字）
- [ ] MD 手册覆盖全部视频内容（附录清单与实际视频数一致）
- [ ] HTML 中 blockquote 数量与 MD 中 `>` 行数基本一致
- [ ] HTML 搜索功能可正常高亮
- [ ] 无明显 ASR 残留错误（抽查 5 条引用与原视频对照）
