# Codex China App Skills

让 Codex / Claude Code / Cursor / Trae 在设计和开发中国大陆市场 App 时，严格按照中国大陆主流 App 的产品结构、交互习惯、页面密度、商业化路径和增长机制输出，而不是默认生成欧美 SaaS、海外独立开发者或空白极简风格。

> Make Codex design and implement mobile apps like mainstream China mainland consumer apps.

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

## 核心目标

这个 Skill Pack 解决一个常见问题：

> Codex 生成的 App 看起来不像中国大陆用户熟悉的 App，登录页、首页、列表页、会员页、功能页都很别扭。

本仓库通过一组 Skills 将 Codex 的默认倾向从：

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
- 会员转化、免费次数、签到、任务体系
- 下拉刷新、上拉加载、空状态引导
- 更接近小红书、抖音、美团、支付宝、夸克、WPS、Keep、知乎等产品的交互习惯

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
│  └─ 17-review-checklist.md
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
请读取并严格遵循 .codex/skills/00-master.md。
我要开发一个中国大陆市场的 AI 证件照 App。
先输出产品结构、页面清单、首页结构、登录页结构、会员页结构，然后再开始实现代码。
```

### 方式二：全局使用

如果你的 Codex 环境支持全局 Skills，可放到全局目录，例如：

```bash
mkdir -p ~/.codex/skills/china-app
cp -r skills/* ~/.codex/skills/china-app/
```

然后在每个项目中提示：

```md
启用 china-app skills，尤其是 00-master、03-login、04-home、07-vip、09-tool-app。
```

### 方式三：不支持 Skills 的工具

如果你的工具暂不支持自动读取 Skills，可直接把 `00-master.md` 和相关 Skill 文件内容复制到上下文中。

## 推荐调用方式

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
- 12-visual-language
- 17-review-checklist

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
- 10-content-feed-patterns
- 07-vip-and-monetization
- 08-growth-retention
- 12-visual-language
- 17-review-checklist

目标：设计并实现一个中国大陆市场内容社区 App。
要求：首页必须是内容流，包含推荐、关注、搜索、话题、互动、评论、收藏、分享。
```

## 输出质量要求

每次让 Codex 设计页面时，建议强制要求它按以下顺序输出：

1. 页面目标
2. 中国大陆用户为什么习惯这种结构
3. 页面结构图
4. 关键组件清单
5. 状态设计：默认 / 加载 / 空 / 错误 / 未登录 / 会员限制
6. 转化与留存入口
7. 高保真 UI 实现
8. 自检清单

## 开源协议

MIT License。可自由复制、修改、商业使用、二次发布。

## 贡献方向

欢迎补充：

- 更多行业 App 模式
- 更细的会员转化结构
- 更强的中国大陆广告 / ASO / 商店审核规范
- Android / iOS 国内上架差异
- 适合 Flutter / React Native / UniApp 的实现模板

