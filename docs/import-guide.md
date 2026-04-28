# Import Guide

## Codex 项目级导入

在你的项目根目录创建：

```bash
.codex/skills/
```

复制本仓库的 skills 文件：

```bash
cp -r skills/* your-app/.codex/skills/
```

然后在 Codex 中提示：

```md
请读取 .codex/skills/00-master.md，并根据项目类型自动调用相关 Skills。
```

如果你已经同步了最新版，建议额外提示：

```md
请同时遵循 .codex/skills/18-task-routing-and-delivery.md。
先识别当前任务属于产品定义、页面设计、代码实现还是评审优化，再按最小充分原则选择相关 Skills。
```

## 全局导入

如果你的 Codex 环境支持全局 Skills：

```bash
mkdir -p ~/.codex/skills/china-app
cp -r skills/* ~/.codex/skills/china-app/
```

## Claude Code / Cursor / Trae 使用方式

如果工具不支持 Skill 自动读取，可以：

1. 把 `00-master.md` 放入项目规则文件
2. 把相关 Skill 文件作为上下文引用
3. 每次任务前明确要求“严格遵循 China Mainland App Skills”

## 推荐项目规则

```md
本项目面向中国大陆 Android/iOS App。
所有页面、交互、登录、会员、首页、列表、详情、状态设计，必须遵循 codex-china-app-skills。
禁止欧美 SaaS 风格，禁止空白极简风，禁止邮箱登录优先。
任务开始前先识别任务类型，并选择最小但足够的 Skills 组合。
```
