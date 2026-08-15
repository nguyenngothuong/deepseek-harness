# Agent Note：掩码间隙保持已上台会话的投影与持久化

Status: implemented

[English](2026-08-15-masked-gap-holds-current-projection.md) | 中文

## 问题

重连重拉或任何瞬时列表基线都可能让所选会话的行暂时缺席。`list.current` 此时按设计掩码为 `undefined`，但有两个消费者把掩码当成了真正的清除：

1. `SessionProvideChannel.resolveCurrent` 只读 `list.current`，于是掩码期间整个提供通道翻到无会话投影：所有 session 作用域插槽卸载（对话体渲染为 null），composer 转入 inert（正在输入的草稿看起来“字丢了”），行回来后一切又装回来。聊天进行中表现为“聊天框消失、输入的字没了颜色”。
2. `projectList` 在 `current === undefined` 时无条件抹掉持久化选择单元（`dsh.sessions.current`）——间隙期间刷新页面会落回空态，而不是用户原来所在的会话。

而 staged-scope 机制本就已把会话实例跨间隙保活（`watched` 将拆除延后到舞台移动），所以修复只是把投影与持久化对齐到已有的 frozen-view 契约上。

## 决策

1. **投影跟随舞台，不跟随掩码。** `resolveCurrent` 在 `current` 被掩码且管理器仍持有选择（新增 `manager.selectedSessionId`）时，回退到 `watched`（台上会话）；真正的 `clear()` 依旧投影无会话投影。
2. **持久化单元只在真正的清除时抹掉。** `projectList` 仅在 `manager.selectedSessionId === undefined` 时清空持久化单元；掩码间隙保留它，间隙期间刷新会重新水合到同一会话（照旧经列表校验，行不回来仍落空态）。
3. **新增单一信号区分两者。** `SessionManager.selectedSessionId` 暴露内存选择——它跨掩码存活，只在 `clearSelection()`/移动时归 `undefined`——作为“瞬时间隙 vs 真正清除”的唯一判据。

## 后果

掩码间隙期间对话体、composer 与全部 session 作用域插槽保持挂载——frozen-view 契约端到端成立，用户输入与流式渲染不再被瞬时列表状态打断。列表快照仍按原契约掩码 `current`、隐藏侧栏行，行为不变。移除语义不变：被真正移除的台上会话保持冻结（置灰、禁输入）直到舞台移动；其持久化单元保留 id，但重水合校验在行永不回来时仍落空态。测试新增两条（投影跨间隙保持、持久化单元跨间隙保留/清除时抹掉），`client/runtime` 345/345 通过。

## 备选方案

- **间隙期间不掩码 `current`。** 否决：掩码是列表快照的既定契约，侧栏行隐藏与 `clear()` 语义都依赖它。
- **`current` 为 `undefined` 时无条件投影 `watched`。** 否决：真正的 `clear()` 之后必须显示无会话空态（现有测试覆盖）。
- **先抹后修（wipe-then-rehydrate）。** 否决：为没有恢复收益的动作毁掉正在流式写入的会话实例。
