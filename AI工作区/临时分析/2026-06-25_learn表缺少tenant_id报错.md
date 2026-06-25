# learn 表缺少 tenant_id 报错

> 前进言：学习计划列表/详情报 `Unknown column 'tenant_id'` 时对照。

**症状：** `SELECT ... FROM learn_personal_recommend WHERE deleted = 0 AND tenant_id = 1` 失败。

**根因：** 建表 SQL 未含 `tenant_id`，但框架多租户拦截器默认追加该条件。

**解法：**

1. 执行 `dtap-module-learn/sql/learn_personal_recommend_add_tenant.sql`（ALTER + 历史 UPDATE）
2. 新环境直接用已更新的 `learn_personal_recommend.sql` / `learn_recommend_task.sql` 建表
3. Job 侧用 `TenantUtils.execute(1L, ...)` 保证新写入 tenant=1

**标签：** #多租户 #learn #问题排查

**来源：** [[会话存档/2026-06-25_学习计划推荐与Admin详情_AI摘要.md]] · 已升华 [[我的笔记/个人思考/VISTA-学习计划个性化推荐改造备忘.md#10-避坑清单个人提炼]]
