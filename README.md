# 产品架构图构建器 · Claude Skill

> 0→1 帮产品经理/创业者把模糊产品想法梳理成可编辑、可汇报的 HTML 产品架构图。

这是一个 [Claude Code](https://docs.claude.com/en/docs/claude-code) skill。安装后，当你跟 Claude 说 "帮我画一下 XX 产品的架构图" / "梳理一下这个产品的模块" / "复盘一下 XX 项目" 时，Claude 会：

- 通过 7 轮渐进式对话引导你想清楚「为什么做」+「怎么搭」（如果你只给出模糊想法）
- 跳过对话直接生成（如果你已经有详细 PRD/产品介绍）— **但会先用 WebSearch 验证产品/公司真实定位**，避免凭空推断
- 最终输出一个 self-contained 的 HTML 文件，含 6 个 tab：产品背景 / 产品流程 / 系统架构 / 数据壁垒 / 长尾场景 / AI 能力详情
- 系统架构默认是 4 层骨架（数据 → 能力 → 场景 → 触达）+ 数据流转
- 支持锁定/编辑模式切换、双击改文字、增删卡片、下载 PNG

## 它适合什么场景

- **早期产品经理**：把脑子里的"我想做一个 XX"理出可汇报的产品架构
- **创业者**：跟投资人、合伙人、技术负责人快速对齐产品定义
- **求职复盘**：把已下线 / 已离职的项目重新梳理成简历里的作品集
- **跨部门汇报**：给老板、客户、市场部讲清楚产品在做什么

它**不**适合：纯技术架构图（这是给业务人看的，刻意排除了 Redis / Kafka / React 等技术组件名词）。

## 安装

### 方法 1（推荐）：直接安装打包后的 .skill 文件

从本仓库 [Releases](https://github.com/YOUR_USERNAME/claude-product-architecture-builder/releases) 页面下载最新的 `product-architecture-builder.skill`，然后在 Claude Code 里：

```bash
# 假设下载到 ~/Downloads/
cp ~/Downloads/product-architecture-builder.skill ~/.claude/skills/
```

下次启动 Claude Code 就生效。

### 方法 2：克隆仓库到 skill 目录

```bash
cd ~/.claude/skills/
git clone https://github.com/YOUR_USERNAME/claude-product-architecture-builder.git product-architecture-builder
```

### 方法 3：项目级安装（只在某个项目里生效）

```bash
cd /path/to/your/project
mkdir -p .claude/skills/
git clone https://github.com/YOUR_USERNAME/claude-product-architecture-builder.git .claude/skills/product-architecture-builder
```

## 怎么用

安装好后，开一个新对话直接说：

> "我想画一下 XX 产品的架构图"

或者：

> "我有一个产品的详细介绍，帮我梳理成架构图：[贴 PRD]"

Claude 会自动调用此 skill。

### 它会按这个流程跑

**情况 A：你只给了产品名 + 模糊想法**

1. 开场告知"总共约 7 轮对话"
2. 阶段一（3 轮）问清楚：目标用户、核心问题、核心价值
3. 阶段二（4 轮）问清楚：数据层、能力层、场景层、触达层
4. 复述四层让你最终确认
5. 生成 HTML 并报告路径

**情况 B：你给了完整 PRD（≥500 字）或已有产品介绍**

1. 跳过对话，直接进入生成流程
2. **强制：先用 WebSearch 验证公司/产品定位**（避免望文生义）
3. 合成 6 个 tab 的内容（事实 vs 推断分层）
4. 交付时明确列出"我做了哪些检索 / 引用了你的哪些原话 / 我做了哪些推断"

## 生成的 HTML 长什么样

> 截图待补。简单说：顶部 6 个 tab（产品背景、产品流程、系统架构、数据壁垒、长尾场景、AI 能力详情），右上角 ✏️ 编辑 / ⬇ 下载 PNG。默认打开「系统架构」tab，4 层用不同底色（红/橙/绿/蓝）从上到下排列，层名+卡片+层间数据流转说明。

每个 tab 都有针对性的可视化形态：
- **产品背景** = 金字塔（顶部一句话 + 5 阶段：行业背景 → 用户痛点 → 市场机会 → 目标用户 → 产品价值）
- **产品流程** = 横向步骤图（4-7 步，自动编号 + 箭头）
- **系统架构** = 4 层结构（数据 → 能力 → 场景 → 触达）+ 上下层数据流转标注
- **数据壁垒** = 飞轮 SVG（4 节点环形）+ 飞轮说明 + 三列明细（独家数据 / 沉淀机制 / 飞轮节点）
- **长尾场景** = 场景卡片网格（场景名 + 用户群 + 解决问题 + 调用能力）
- **AI 能力详情** = 能力详情卡（能力名 + 调用模型 + 输入 + 输出 + 应用场景）

## 设计原则

### 4 层骨架 + 数据流转

最小完整结构是 4 层，层名固定：

| 层 | 回答的问题 |
|----|-----------|
| 数据层 | 数据/资源从哪来？ |
| 能力层 | 拿数据做什么处理？ |
| 场景层 | 能力怎么组合成场景？ |
| 触达层 | 结果怎么交付给用户？ |

加上两类数据流转箭头：
1. **主流**：数据层 → 能力层 → 场景层 → 触达层
2. **回流**：场景层 → 数据层（用户行为/UGC 沉淀，让产品越用越好）

### 铁律

- 每层只写**业务名词**，禁止出现 Redis / Kafka / React 等技术组件名（这是给业务人看的图）
- 没有数据流转 = 功能清单，不是架构图
- 涉及具体产品/公司时，**必须先用 WebSearch 验证定位**（不凭训练数据印象推断）

## 文件结构

```
claude-product-architecture-builder/
├── README.md               ← 你正在看这个
├── LICENSE                 ← MIT
├── SKILL.md                ← skill 的核心定义
├── assets/
│   ├── architecture-template.html   ← 6-tab HTML 模板
│   └── card-snippet.html            ← 卡片片段模板
└── references/
    ├── methodology.md               ← 4 层骨架方法论 + 4 个产品案例
    ├── example-doubao.md            ← 完整对话样本（豆包 App 案例）
    └── html-template-notes.md       ← 模板细节说明
```

## 贡献

欢迎提 Issue / PR。如果你用这个 skill 生成了不错的架构图，也欢迎在 Issue 区分享（隐藏敏感信息后）。

## License

MIT — 见 [LICENSE](LICENSE)。
