# 16 Implementation Quality Skill

## 代码目标

实现中国大陆 App 页面时，必须不仅“能跑”，还要具备可维护性、组件复用、状态完整和后续扩展能力。

## 技术实现原则

1. 先抽象主题 Token 与设计变量
2. 再实现基础组件与通用布局
3. 再实现业务页面与交互链路
4. 状态必须完整，不能只有默认态
5. 文案必须中文本地化
6. 页面必须适配 iOS / Android 安全区
7. 组件命名清晰，职责单一
8. 不要硬编码过多样式或业务文案

## 建议分层

推荐至少区分以下层次：

- `tokens`：颜色、圆角、阴影、间距、字号
- `components`：按钮、卡片、输入框、弹层、状态组件
- `modules`：Banner、功能宫格、会员卡、记录列表等业务模块
- `pages`：页面级编排
- `mocks` 或 `fixtures`：页面演示数据
- `types` 或 `models`：页面状态、卡片数据、用户权益等结构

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
- PermissionExplainSheet
- BenefitCompareTable

## 页面实现顺序

1. Theme Tokens
2. Types / Mock Data
3. Layout Components
4. Basic Components
5. Business Modules
6. Page Composition
7. State Handling
8. Interaction / Motion
9. Review Checklist

## 状态实现要求

核心页面默认补齐：

- 默认态
- 加载态
- 空状态
- 错误态
- 未登录态
- 无权限态
- 会员限制态
- 提交中 / 处理中态

## 交互实现要求

- 下拉刷新、上拉加载、重试等行为要有可见反馈
- 固定底部按钮要考虑安全区和键盘遮挡
- 弹窗、抽屉、底部面板要有关闭路径
- 支付、登录、授权、保存等关键链路要能返回原流程

## 文案规范

- 中文优先
- 按钮文案短
- 错误文案友好
- 会员文案明确
- 避免机翻腔
- 结果说明具体，不要只写“操作成功”

## 禁止项

- 禁止所有样式写死在页面里
- 禁止没有 mock 数据导致页面很空
- 禁止没有移动端安全区
- 禁止页面只有静态 UI 无状态
- 禁止英文占位文案
- 禁止只实现默认态，不实现异常和边界状态
