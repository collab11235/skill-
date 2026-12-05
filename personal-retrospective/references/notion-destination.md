# Notion 归档位置

个人复盘中心：https://app.notion.com/p/42ca9c9ffa7a8188b778c59b345a9d15

页面 ID：42ca9c9f-fa7a-8188-b778-c59b345a9d15

该页是用户授权建立的个人复盘中心。创建时为私有草稿；权限与位置以当前 fetch 结果为准。

## 记录库与模板

- 记录库页面：https://app.notion.com/p/42ca9c9ffa7a81fe8261c85c8e806d13
- 数据源：collection://42ca9c9f-fa7a-81ec-8b8a-000b8fcfc7b5
- 任务复盘模板：https://app.notion.com/p/42ca9c9ffa7a81b5ae89e7dcd607dd6b
- 游戏复盘模板：https://app.notion.com/p/42ca9c9ffa7a81c6a381fa44347ce178
- 首篇游戏阶段复盘：https://app.notion.com/p/42ca9c9ffa7a814f9defecbbafc0a8ae

新记录优先放入记录库，可使用相应 template_id。写前 fetch 数据源，以当前 schema 为准；创建时字段为“名称”“类型”（任务复盘/游戏复盘）和“复盘状态”（待补充/待验证/已回看）。模板只确定结构，须将占位内容替换为实际复盘材料；不可把尚未验证的行动标为已回看。

同一事件的补充先读取原记录再更新。仅当数据库不可用且用户仍要求保存时，按连接器规则创建私有草稿并报告实际位置。此文件只定位，不把历史位置当作永久可用或永久写入授权。

## 时间字段与管理视图

自动字段：创建时间（created_time）、最后修改时间（last_edited_time），由系统维护，不写入固定日期。

事件日期（date）只填写已知的真实任务/对局日期或阶段范围；写入工具使用 date:事件日期:start、date:事件日期:end、date:事件日期:is_datetime，以实时 schema 为准。未知留空。解释日期时以用户 Asia/Shanghai 时区为准，不将工具返回的 UTC 时间直接当成本地时间。

四个表格视图均按创建时间降序：

- 全部复盘：view://42ca9c9f-fa7a-815e-8c72-000c0ab1a696，无分类筛选。
- 游戏复盘：view://42ca9c9f-fa7a-81a0-bcdd-000cdbc58a5a，类型为游戏复盘。
- 任务复盘：view://42ca9c9f-fa7a-812c-a2d6-000cabc99092，类型为任务复盘。
- 待跟进：view://42ca9c9f-fa7a-818b-962e-000c329dc69a，复盘状态为待补充或待验证。

模板默认类型分别为任务复盘/游戏复盘，默认状态待补充；正文就绪且有验证行动时按实际改为待验证。回看后记录结论，若仍有待验证行动不要过早标为已回看。
