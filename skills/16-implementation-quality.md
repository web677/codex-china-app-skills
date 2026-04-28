# 16 Implementation Quality Skill

## 代码目标

实现中国大陆 App 页面时，必须不仅“能跑”，还要具备可维护性、组件复用和后续扩展能力。

## 技术实现原则

1. 先抽象主题 Token
2. 再实现基础组件
3. 再实现业务页面
4. 状态必须完整
5. 文案必须中文本地化
6. 页面必须适配 iOS / Android 安全区
7. 组件命名清晰
8. 不要硬编码过多样式

## 推荐组件

- AppPage
- AppHeader
- SearchBar
- BannerCarousel
- FunctionGrid
- ToolCard
- ContentCard
- RecordListItem
- VipCard
- EmptyState
- LoadingState
- ErrorState
- BottomTabBar
- FixedBottomAction
- LoginPanel

## 页面实现顺序

1. Theme Tokens
2. Mock Data
3. Layout Components
4. Basic Components
5. Page Components
6. State Handling
7. Interaction
8. Review Checklist

## 文案规范

- 中文优先
- 按钮文案短
- 错误文案友好
- 会员文案明确
- 避免机翻腔

## 禁止项

- 禁止所有样式写死在页面里
- 禁止没有 mock 数据导致页面很空
- 禁止没有移动端安全区
- 禁止页面只有静态 UI 无状态
- 禁止英文占位文案

