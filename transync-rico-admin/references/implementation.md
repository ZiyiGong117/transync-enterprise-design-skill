# TranSyncWeb 实现入口

路径相对于前端项目根目录。做截图评审或设计稿时，可直接使用技能中的图例与规则。

| 要实现的内容 | 现有实现 |
| --- | --- |
| 操作区和关闭按钮 | `src/renderer/components/common/` 下的 `CustomModal.vue`（`appearance="unified"`）、`BaseDialog.vue`、`PrimaryButton.vue` / `SecondaryButton.vue`（`size="dialog"`）、`CloseIconButton.vue`。以企业 `BalanceAlertDialog.vue` 与 `InviteMemberDialog.vue` 对照普通确认。 |
| 表格、筛选和图标 | `src/renderer/views/organization/components/` 下的 `MemberTable.vue`、`DashboardTab.vue`、`resizableColumns.ts`、`OrganizationFilterMenu.vue`。菜单滚动用 `language-list-scrollbar`；导出参见 `LedgerExportButton.vue` 和 `CostTableTab.vue`，用 `@mdi/js` 的 `mdiDownloadOutline` 交给公共 `SvgIcon` 绘制。 |
| 可视化、入门和状态 | 同一组件目录的 `DiscountTiersDialog.vue`、`CostOverviewTrend.vue`、`OrganizationLoading.vue`；企业 `gettingStarted/` 下的 `EnterpriseGettingStarted.vue`、`SetupTaskDetail.vue`、`SetupDestinationHint.vue`。 |
| 主题与响应式 | 沿用项目的 `bg-canvas`、`bg-surface`、`bg-input`、`bg-hover`、`border-line`、`text-content`、`text-secondary` 等语义色，深色模式取相应 token。优先用现有 Tailwind 布局和组件；列拖动、伪元素及循环光效可使用局部样式。 |

需要回看布局灵感且有 FigJam 权限时，可查原始参考：[侧栏](https://www.figma.com/board/TAHonFwDzC9CXGkFvBMkJz/VI-UI-Reference?node-id=564-2)、[工作区切换](https://www.figma.com/board/TAHonFwDzC9CXGkFvBMkJz/VI-UI-Reference?node-id=565-30)、[成员表](https://www.figma.com/board/TAHonFwDzC9CXGkFvBMkJz/VI-UI-Reference?node-id=613-4)、[分类标签](https://www.figma.com/board/TAHonFwDzC9CXGkFvBMkJz/VI-UI-Reference?node-id=565-25)、[邀请](https://www.figma.com/board/TAHonFwDzC9CXGkFvBMkJz/VI-UI-Reference?node-id=612-5)、[额度](https://www.figma.com/board/TAHonFwDzC9CXGkFvBMkJz/VI-UI-Reference?node-id=565-40)、[深色指标](https://www.figma.com/board/TAHonFwDzC9CXGkFvBMkJz/VI-UI-Reference?node-id=598-2)。
