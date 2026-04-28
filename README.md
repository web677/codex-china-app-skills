# Codex China App Skills

[中文](#zh-cn) | [English](#en)

让 Codex / Claude Code / Cursor / Trae 在设计和开发中国大陆市场 App 时，优先遵循中国大陆主流 App 的产品结构、交互习惯、页面密度、商业化路径和增长机制，而不是默认生成欧美 SaaS、海外独立开发者或空白极简风格。

> Make Codex design and implement mobile apps like mainstream China mainland consumer apps instead of defaulting to minimal SaaS or landing-page style outputs.

---

<a id="zh-cn"></a>

## 中文

## 项目定位

这个 Skill Pack 解决一个高频问题：

> 模型生成的 App 看起来不像中国大陆用户熟悉的产品，首页空、登录轻、转化弱、状态少、商业化和留存链路不完整。

本仓库通过一组可组合的 Skills，把模型的默认倾向从：

- 欧美极简
- SaaS 工具站
- Apple Showcase
- 低信息密度
- 缺少运营位
- 缺少转化路径

调整为：

- 中国大陆主流 App 信息结构
- 首页功能入口 + 运营位 + 推荐区
- 手机号 / 微信优先的登录方式
- Tab + 功能宫格 + 卡片流
- 免费次数、会员转化、签到、任务体系
- 下拉刷新、上拉加载、空状态和错误恢复
- 更接近小红书、抖音、美团、支付宝、夸克、WPS、Keep、知乎等产品的交互习惯

## 本次升级

当前版本在保留原定位的基础上，做了更谨慎的增强：

- 强化 `00-master.md`，收敛为轻量总控，负责命中条件、底线与输出压缩
- 新增 `18-task-routing-and-delivery.md`，约束模型先识别任务，再选择最小充分 Skill 组合
- 新增 `19-common-failures-and-corrections.md`，专门纠正常见跑偏、误命中和无效展开
- 升级模板与文档，让“怎么调用”和“怎么交付”更清晰
- 将 `README.md` 改为中英文双语，并提供可点击的语言跳转

## 适用场景

- 中国大陆 Android / iOS App
- 工具类 App
- 内容流 App
- 会员订阅 App
- 本地生活 / 服务类 App
- AI 工具 App
- 习惯打卡 / 健康 / 记账 / PDF / 图片处理 / 情绪陪伴等小型商业 App

## 不适用场景

- 纯海外市场产品
- 极简主义独立开发者产品
- B 端后台管理系统
- 微信小程序专用设计规范
- 游戏 UI 完整设计规范

## 核心设计原则

- 先像中国大陆主流 App，再追求“好看”
- 先保证结构、状态、承接完整，再做视觉细化
- 先有转化和留存路径，再讨论功能是否“高级”
- 先识别任务类型，再启用最小但足够的 Skills

## 仓库结构

```bash
codex-china-app-skills/
├─ README.md
├─ LICENSE
├─ skills/
│  ├─ 00-master.md
│  ├─ 01-mainland-product-principles.md
│  ├─ 02-navigation-and-information-architecture.md
│  ├─ 03-login-and-onboarding.md
│  ├─ 04-home-page.md
│  ├─ 05-list-search-filter.md
│  ├─ 06-detail-and-result-page.md
│  ├─ 07-vip-and-monetization.md
│  ├─ 08-growth-retention.md
│  ├─ 09-tool-app-patterns.md
│  ├─ 10-content-feed-patterns.md
│  ├─ 11-ai-app-patterns.md
│  ├─ 12-visual-language.md
│  ├─ 13-interaction-and-motion.md
│  ├─ 14-empty-loading-error-states.md
│  ├─ 15-compliance-and-trust.md
│  ├─ 16-implementation-quality.md
│  ├─ 17-review-checklist.md
│  ├─ 18-task-routing-and-delivery.md
│  └─ 19-common-failures-and-corrections.md
├─ examples/
│  ├─ ai-id-photo-app.md
│  ├─ pdf-tool-app.md
│  ├─ habit-checkin-app.md
│  └─ content-community-app.md
├─ templates/
│  ├─ app-brief-template.md
│  ├─ page-spec-template.md
│  └─ codex-task-template.md
└─ docs/
   ├─ how-to-use.md
   ├─ import-guide.md
   └─ contribution-guide.md
```

## 快速使用

### 方式一：项目内使用

将 `skills/` 目录复制到你的 App 项目中：

```bash
mkdir -p .codex/skills
cp -r skills/* .codex/skills/
```

然后对 Codex 说：

```md
请读取并严格遵循 .codex/skills/00-master.md、.codex/skills/18-task-routing-and-delivery.md 和 .codex/skills/19-common-failures-and-corrections.md。
我要开发一个中国大陆市场的 AI 证件照 App。
先识别这是产品定义还是代码实现任务，并按最小充分原则选择相关 Skills。
如果输出跑偏、过长、过空，先按 19 纠正再继续。
先输出产品结构、页面清单、首页结构、登录页结构、会员页结构，再开始实现代码。
```

### 方式二：全局使用

如果你的 Codex 环境支持全局 Skills，可放到全局目录，例如：

```bash
mkdir -p ~/.codex/skills/china-app
cp -r skills/* ~/.codex/skills/china-app/
```

然后在每个项目中提示：

```md
启用 china-app skills。
优先遵循 00-master、18-task-routing-and-delivery 和 19-common-failures-and-corrections，并根据当前任务自动启用相关 Skills。
```

### 方式三：不支持 Skills 的工具

如果你的工具暂不支持自动读取 Skills，可直接把 `00-master.md`、`18-task-routing-and-delivery.md`、`19-common-failures-and-corrections.md` 和当前最相关的 Skill 文件复制到上下文中。

## 推荐调用方式

### 最小通用组合

- `00-master`
- `18-task-routing-and-delivery`
- `19-common-failures-and-corrections`

### 工具类 App

```md
启用以下 Skills：
- 00-master
- 01-mainland-product-principles
- 03-login-and-onboarding
- 04-home-page
- 05-list-search-filter
- 06-detail-and-result-page
- 07-vip-and-monetization
- 08-growth-retention
- 09-tool-app-patterns
- 15-compliance-and-trust
- 17-review-checklist
- 18-task-routing-and-delivery

目标：设计并实现一个中国大陆市场 PDF 工具 App。
要求：不要欧美极简风，必须符合夸克、WPS、美图秀秀这类大陆工具 App 的信息结构和交互习惯。
```

### 内容类 App

```md
启用以下 Skills：
- 00-master
- 01-mainland-product-principles
- 04-home-page
- 05-list-search-filter
- 07-vip-and-monetization
- 08-growth-retention
- 10-content-feed-patterns
- 12-visual-language
- 15-compliance-and-trust
- 17-review-checklist
- 18-task-routing-and-delivery

目标：设计并实现一个中国大陆市场内容社区 App。
要求：首页必须是内容流，包含推荐、关注、搜索、话题、互动、评论、收藏、分享。
```

### AI 类 App

```md
启用以下 Skills：
- 00-master
- 01-mainland-product-principles
- 03-login-and-onboarding
- 04-home-page
- 06-detail-and-result-page
- 07-vip-and-monetization
- 08-growth-retention
- 11-ai-app-patterns
- 15-compliance-and-trust
- 16-implementation-quality
- 17-review-checklist
- 18-task-routing-and-delivery

目标：设计并实现一个中国大陆市场 AI 工具 App。
要求：输出时必须同时考虑功能完成率、结果页承接、会员触发点和免责声明。
```

## 输出质量要求

每次让模型设计页面或功能时，建议强制要求它按以下顺序输出：

1. 当前任务类型判断
2. 启用哪些 Skills 以及原因
3. 页面目标
4. 中国大陆用户为什么习惯这种结构
5. 页面结构图
6. 关键组件清单
7. 状态设计：默认 / 加载 / 空 / 错误 / 未登录 / 会员限制 / 无权限
8. 转化与留存入口
9. 信任与合规模块
10. 高保真 UI 或代码实现
11. 自检清单

## 开源协议

MIT License。可自由复制、修改、商业使用、二次发布。

## 贡献方向

欢迎补充：

- 更多行业 App 模式
- 更细的会员转化结构
- 更强的中国大陆广告 / ASO / 商店审核规范
- Android / iOS 国内上架差异
- 适合 Flutter / React Native / UniApp 的实现模板

---

<a id="en"></a>

## English

## Positioning

This skill pack helps Codex / Claude Code / Cursor / Trae design and implement apps that feel like mainstream consumer apps in mainland China, rather than defaulting to minimal SaaS, landing-page, or indie-style outputs.

It is built for cases where model-generated app drafts often feel off:

- the home page is too empty
- login is too light or email-first
- monetization is missing or weak
- operational modules are absent
- state coverage is incomplete
- the result looks more like a web dashboard than a China mainland mobile app

## What's Improved

This iteration keeps the original positioning and upgrades execution quality in a careful way:

- strengthens `00-master.md` with clearer scope, routing, delivery order, state matrix, and trust baseline
- strengthens `00-master.md` into a lightweight controller for scope, baseline, and output compression
- adds `18-task-routing-and-delivery.md` to make the model classify the task before choosing skills
- adds `19-common-failures-and-corrections.md` to catch common misfires and correct them early
- upgrades templates and docs so usage is more actionable
- rewrites `README.md` into a bilingual, clickable language-switch version

## Best For

- mainland China Android / iOS apps
- utility apps
- content feed apps
- subscription apps
- local service apps
- AI utility apps
- small commercial apps such as habit tracking, health, accounting, PDF, image tools, or emotional support products

## Not For

- overseas-only products
- minimalist indie products
- B2B admin systems
- WeChat Mini Program specific UI rules
- full game UI design systems

## Core Principle

Make it feel like a mainstream mainland China app first, then refine the aesthetics.

This means:

- richer information density
- clear home page operations and promotional modules
- phone number / WeChat-first login
- built-in conversion and retention paths
- complete loading, empty, error, login, and paywall states
- stronger trust signals such as agreements, privacy, permissions, and support entry points

## Repository Structure

```bash
codex-china-app-skills/
├─ README.md
├─ LICENSE
├─ skills/
│  ├─ 00-master.md
│  ├─ 01-mainland-product-principles.md
│  ├─ 02-navigation-and-information-architecture.md
│  ├─ 03-login-and-onboarding.md
│  ├─ 04-home-page.md
│  ├─ 05-list-search-filter.md
│  ├─ 06-detail-and-result-page.md
│  ├─ 07-vip-and-monetization.md
│  ├─ 08-growth-retention.md
│  ├─ 09-tool-app-patterns.md
│  ├─ 10-content-feed-patterns.md
│  ├─ 11-ai-app-patterns.md
│  ├─ 12-visual-language.md
│  ├─ 13-interaction-and-motion.md
│  ├─ 14-empty-loading-error-states.md
│  ├─ 15-compliance-and-trust.md
│  ├─ 16-implementation-quality.md
│  ├─ 17-review-checklist.md
│  ├─ 18-task-routing-and-delivery.md
│  └─ 19-common-failures-and-corrections.md
├─ examples/
├─ templates/
└─ docs/
```

## Quick Start

### Option 1: Use Inside a Project

Copy the `skills/` directory into your app project:

```bash
mkdir -p .codex/skills
cp -r skills/* .codex/skills/
```

Then prompt Codex like this:

```md
Please read and strictly follow .codex/skills/00-master.md, .codex/skills/18-task-routing-and-delivery.md, and .codex/skills/19-common-failures-and-corrections.md.
I want to build an AI ID photo app for the mainland China market.
First identify whether this is product definition or implementation work, then activate the minimum sufficient set of skills.
If the output becomes too long, too empty, or drifts toward SaaS / landing-page style, correct it through skill 19 before continuing.
Output product structure, page list, home page structure, login structure, and VIP page structure before coding.
```

### Option 2: Global Skills

If your environment supports global skills:

```bash
mkdir -p ~/.codex/skills/china-app
cp -r skills/* ~/.codex/skills/china-app/
```

Then use a project prompt such as:

```md
Enable china-app skills.
Prioritize 00-master, 18-task-routing-and-delivery, and 19-common-failures-and-corrections, then automatically activate the relevant skills for the current task.
```

### Option 3: Tools Without Native Skill Loading

If your tool cannot auto-load skills, paste `00-master.md`, `18-task-routing-and-delivery.md`, `19-common-failures-and-corrections.md`, and the most relevant skill files directly into the working context.

## Recommended Skill Sets

### Minimum General Set

- `00-master`
- `18-task-routing-and-delivery`
- `19-common-failures-and-corrections`

### Utility App

- `00` `01` `03` `04` `05` `06` `07` `08` `09` `15` `17` `18`

### Content App

- `00` `01` `04` `05` `07` `08` `10` `12` `15` `17` `18`

### AI App

- `00` `01` `03` `04` `06` `07` `08` `11` `15` `16` `17` `18`

## Recommended Output Contract

When asking the model to design a page or feature, require this order:

1. task type classification
2. selected skills and why
3. page goal
4. why mainland China users expect this structure
5. page structure
6. key component list
7. state design
8. conversion and retention entries
9. trust and compliance modules
10. UI implementation or code
11. self-review checklist

## License

MIT License.

## Contribution Directions

Contributions are welcome for:

- more industry-specific app patterns
- stronger VIP and monetization structures
- mainland China ad / ASO / store review norms
- Android / iOS publishing differences in China mainland
- implementation templates for Flutter, React Native, or UniApp
