# HTML 模板说明与常见问题

## 模板文件位置

- `assets/architecture-template.html` — 主模板，self-contained，包含 CSS + JS + 占位符
- `assets/card-snippet.html` — 卡片片段格式参考

## 模板结构

```
<body>
  <div class="toolbar">      ← 顶部工具栏（配色/字号/导出按钮）
  <div class="arch">         ← 架构图主体
    <div class="arch-title"> ← 标题
    <div class="layer reach">   ← 触达层
    <div class="flow">       ← 层间流转说明
    <div class="layer scene">   ← 场景层
    <div class="flow">
    <div class="layer ability"> ← 能力层
    <div class="flow">
    <div class="layer data">    ← 数据层
    <div class="recycle-note">  ← 底部回流说明
```

每层结构：

```
<div class="layer [reach|scene|ability|data]">
  <div class="layer-title">          ← 左侧 100px 标题列
    <div class="name">XX 层</div>
  </div>
  <div class="cards">                ← 右侧卡片网格
    [卡片片段...]
    <button class="add-card">+ 添加</button>
  </div>
</div>
```

## 占位符完整列表

| 占位符 | 含义 | 示例 |
|--------|------|------|
| `{{PRODUCT_NAME}}` | 产品名称 | "豆包" |
| `{{REACH_CARDS}}` | 触达层卡片 HTML 片段 | （多个 card div） |
| `{{SCENE_CARDS}}` | 场景层卡片 HTML 片段 | 同上 |
| `{{ABILITY_CARDS}}` | 能力层卡片 HTML 片段 | 同上 |
| `{{DATA_CARDS}}` | 数据层卡片 HTML 片段 | 同上 |
| `{{FLOW_REACH_DOWN}}` | 触达→场景的下行描述 | "用户请求（文本/语音/图片）" |
| `{{FLOW_REACH_UP}}` | 场景→触达的上行描述 | "返回生成结果" |
| `{{FLOW_SCENE_DOWN}}` | 场景→能力的下行描述 | "场景调用能力" |
| `{{FLOW_SCENE_UP}}` | 能力→场景的上行描述 | "能力返回结果" |
| `{{FLOW_ABILITY_DOWN}}` | 能力→数据的下行描述 | "能力读取数据" |
| `{{FLOW_ABILITY_UP}}` | 数据→能力的上行描述（也是回流说明位） | "对话记录 + UGC 沉淀回数据层" |
| `{{RECYCLE_NOTE}}` | 底部回流说明 | "场景层 → 数据层（用户行为/UGC 沉淀，让产品越用越好）" |

**生成完成后必查**：搜索文件中是否还有 `{{`，确保所有占位符都被替换。

## 卡片 HTML 片段格式

每张卡片：

```html
<div class="card"><button class="del" onclick="del(this)">×</button>
  <div class="title" contenteditable="true">主标题</div>
  <div class="sub"   contenteditable="true">副标题</div></div>
```

多张卡片直接连续排列（HTML 内部缩进无所谓，浏览器会按 flex 自动布局）：

```html
<div class="card">...</div>
<div class="card">...</div>
<div class="card">...</div>
```

## 卡片内容书写规则

| 字段 | 长度 | 风格 |
|------|------|------|
| 主标题 (title) | 2-6 字 | 业务名词，名词为主 |
| 副标题 (sub) | 3-12 字 | 用 ` · ` 或 ` / ` 分隔关键词 |

**好的例子：**
- 主："长期记忆管理" 副："存取 · 检索 · 遗忘"
- 主："Agent 编排" 副："多步任务调度"
- 主："用户记忆库" 副："偏好 · 关系 · 事件"

**避免：**
- 副标题写整句话："这个模块负责管理用户的长期记忆数据" ❌
- 副标题写技术细节："基于 Redis + PostgreSQL 的混合存储" ❌
- 副标题留空：用户汇报时只看到光秃秃的主标题，缺少解释力 ❌

## 卡片数量建议

| 层 | 推荐数量 | 原因 |
|----|---------|------|
| 触达层 | 1-3 | 入口本来就少 |
| 场景层 | 3-6 | 用户感知最直接的部分，太少显单薄 |
| 能力层 | 3-7 | 核心能力一般 5 个左右 |
| 数据层 | 3-6 | 太多会让架构散，按"类"归并 |

每层超过 7 个 → 考虑归并或拆分。

## 配色（已固定，不要在 HTML 里改）

| 层 | 背景色 | 边框色 |
|----|--------|--------|
| 触达层 | `#FCE8E6` 浅粉 | `#C5221F` 红 |
| 场景层 | `#FEF7E0` 浅黄 | `#B06000` 棕 |
| 能力层 | `#E6F4EA` 浅绿 | `#137333` 绿 |
| 数据层 | `#E8F0FE` 浅蓝 | `#1A73E8` 蓝 |

用户可在打开 HTML 后自行调整顶部工具栏的颜色，所以生成时不需要担心配色不合适。

## 文件命名

`《产品名》产品架构图.html`

例：
- `豆包产品架构图.html`
- `NotionAI产品架构图.html`
- `智能报销助手产品架构图.html`

**避免文件名中出现：**
- 空格（双击打开可能有问题）
- 斜杠 `/`、反斜杠 `\`
- 特殊字符 `: * ? " < > |`
- 数字后缀（如 -1 -2）—— 除非用户已有同名文件需要避免覆盖

## 输出路径

默认当前工作目录。使用 Write 工具的 `file_path` 参数时用**绝对路径**，避免歧义。可以通过 `pwd` 命令获取当前目录。

## 常见问题与排错

### Q: 生成的 HTML 打开后某层是空的
A: 检查对应的 `{{XXX_CARDS}}` 占位符是否被替换，可能模型遗漏了某层。

### Q: 卡片显示成一行很长，没有换行
A: 缺少卡片之间的换行，但实际不影响显示（CSS flex-wrap 会自动换行）。如果用户截图反馈了，再修。

### Q: 配色看起来太重，能不能淡一点
A: 模板里的颜色是 Google Material Design 的浅色调，已经足够淡。如果用户觉得重，引导他用顶部工具栏的颜色选择器自己调。

### Q: 用户想加第 5 层（如生态层）
A: 当前模板只支持 4 层。要么劝用户把内容归并到现有 4 层，要么手动给 HTML 增加一个 layer div（复制现有 layer 结构，改 className 和颜色）。

### Q: 导出 PNG 后图片有空白
A: html2canvas 在某些浏览器下会有边距问题，建议用户用 Chrome / Safari，截图工具兜底。
