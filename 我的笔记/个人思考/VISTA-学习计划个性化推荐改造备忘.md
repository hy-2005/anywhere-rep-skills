# VISTA 学习计划 · 个性化推荐改造备忘

> 前进言：2026-06 在 VISTA-Platform 上完成「质检驱动个性化陪练推荐」全链路（数据源 → Job → 多租户 → Admin 列表/详情）；**主文档在此**，会话排查细节见 [[AI工作区/会话存档/2026-06-25_学习计划推荐与Admin详情_AI摘要.md]]、[[AI工作区/临时分析/2026-06-25_learn表缺少tenant_id报错.md]]。

---

## 1. 数据源：`ai_call_qc_result` 走 master

| 项 | 说明 |
|----|------|
| 表位置 | 主库 `dtap.ai_call_qc_result`（不再用 `12366_assistant` 多数据源） |
| 代码 | 移除 `AiCallQcResultMapper/Service` 上 `@DS(12366_assistant)` 及 `onAssistantDb` 切换逻辑 |
| 部署 | Nacos 里 `12366_assistant` 对该表已无依赖；表需在 master 建全（含 `user_id`） |

---

## 2. 用户 ID 链路（system_users）

```
ai_call_qc_result.user_id  (= system_users.id)
  → XXL Job LearningPlanRecommendJob
  → SceneSemanticRerankService（rerankAsync 带 userId）
  → RecommendPlanOutputBO.userId
  → learn_personal_recommend.user_id
```

**管理端展示**：`PersonalRecommendServiceImpl.fillUserInfo()` 通过 **`AdminUserApi` + `DeptApi`**（Feign → `dtap-module-system`）反查昵称、账号、手机、部门。

**前提**：写入质检表的 `user_id` 必须是 **`system_users.id`**，否则列表显示「未关联系统用户」。

---

## 3. 管理端（Admin2222 · learningplan）

| 能力 | 位置 |
|------|------|
| 推送对象列 | `views/learn/learningplan/index.vue`，`min-width: 280`，允许换行（长部门名） |
| 详情抽屉 | `PersonalRecommendDetailDrawer.vue` 展示推送对象 |
| 搜索 | 用户 ID、**用户昵称**（后端先查 system 用户再 `IN user_id`）、坐席工号等 |
| 权限 | `learn:personal-recommend:query` → **租户内全部**推送记录，非「只看自己」 |

---

## 4. 编译坑：Mapper 分页方法重载歧义

**现象**：`LearnPersonalRecommendMapper.selectPage(reqVO, null)` 与 `BaseMapperX.selectPage(PageParam, Wrapper)` 二义性。

**处理**：自定义方法改名为 **`selectPageByReqVO(reqVO, userIds)`**，内部再调父类 `selectPage(reqVO, wrapper)`。

---

## 5. 涉及模块/文件（速查）

**后端**

- `dtap-module-learn`：`aicallqcreport/*`、`job/LearningPlanRecommendJob`、`service/recommend/*`、`service/personalrecommend/*`
- `dtap-module-system-api`：`AdminUserRespDTO` 补了 `username` 字段供 RPC 带出

**前端**

- `VISTA-Platform-Ui-Admin/src/views/learn/learningplan/`
- `src/api/learn/personalrecommend/index.ts`

**SQL**

- `dtap-module-learn/sql/learn_personal_recommend.sql`（`user_id` 注释指向 `system_users.id`）

---

## 6. 上线前待验证

- [ ] master 库已有 `ai_call_qc_result`，Job 扫描链路可用（与 §1 代码一致）
- [ ] 新质检记录 `user_id` = `system_users.id` 后再跑 `learningPlanRecommendJob`
- [ ] 执行 `learn_personal_recommend_add_tenant.sql` 后，新写入 `tenant_id=1`，列表可见
- [ ] 详情 `/get` 在真实 `qcResultId` 下 `qcReport` 维度完整；无关联时 fallback 弱项区
- [ ] 昵称搜索、导出 Excel 在真实数据下结果一致
- [ ] 菜单手动配置 + 角色赋权后，各按钮权限生效

---

## 7. 多租户：固定 tenant_id = 1（2026-06-25）

**背景**：MyBatis 多租户默认给所有 SQL 加 `tenant_id`；Job 曾用 `@TenantIgnore` 写入 `tenant_id=0`，管理端登录 tenant=1 导致列表查不到。

| 项 | 说明 |
|----|------|
| 常量 | `RecommendConstants.FIXED_TENANT_ID = 1L` |
| XXL-Job | `learningPlanRecommendTaskGenerateJob`、`learningPlanRecommendJob` 用 `TenantUtils.execute(1L, ...)`，去掉 `@TenantIgnore` |
| AI 精排入库 | `SceneSemanticRerankServiceImpl.persistRecommendPlan` 异步线程内同样 `TenantUtils.execute(1L, ...)` |
| 质检扫描 | `AiCallQcResultServiceImpl.buildRecommendQueryWrapper` 显式 `.eq(tenantId, 1)`（跨库方法仍 `@TenantIgnore`） |
| 表结构 | `learn_personal_recommend` / `_scene` / `learn_recommend_task` 均需 `tenant_id BIGINT NOT NULL DEFAULT 0` |
| 历史数据 | 执行 `sql/learn_personal_recommend_add_tenant.sql`（ALTER + `UPDATE ... SET tenant_id=1 WHERE tenant_id=0`） |

---

## 8. 管理端菜单（建议手动配，SQL 易失败）

**层级**：灵砥培训/AI陪练（已有目录）→ **菜单**「学习计划管理」→ **按钮** ×8

| 类型 | 名称 | 权限标识 |
|------|------|----------|
| 菜单 | 学习计划管理 | （空）path=`learning-plan`，component=`learn/learningplan/index`，componentName=`LearningPlan` |
| 按钮 | 学习计划查询 | `learn:personal-recommend:query` |
| 按钮 | 学习计划创建 | `learn:personal-recommend:create` |
| 按钮 | 学习计划更新 | `learn:personal-recommend:update` |
| 按钮 | 学习计划删除 | `learn:personal-recommend:delete` |
| 按钮 | 学习计划导出 | `learn:personal-recommend:export` |
| 按钮 | 推荐任务查询 | `learn:recommend-task:query` |
| 按钮 | 推荐任务创建 | `learn:recommend-task:create` |
| 按钮 | 推荐任务删除 | `learn:recommend-task:delete` |

字典 SQL 可单独执行：`learn_personal_recommend_menu.sql` 第 1–2 节（菜单段可跳过）。

---

## 9. 详情抽屉 UI 结构（PersonalRecommendDetailDrawer）

**原则**：计划信息与质检信息不重复；弱项与质检维度合并；JSON 收进调试折叠。

```
学习计划概要（编号/坐席/对话ID/状态/精排/时间/标签/说明）
  ↓
质检报告（一行摘要：综合分+状态+时间+违规/复核标签；通话摘要；维度表含弱项等级+训练方向；对话文本折叠）
  ↓ 无 qcReport 时 fallback
弱项分析（仅手动计划等无质检关联时）
  ↓
推荐场景（#优先级/名称/训练方向/理由/学习状态）
  ↓
原始数据（调试）：推荐快照 / 质检 reportJson / raw_result
```

**后端**：`/learn/personal-recommend/get` 返回 `qcReport`（`AiCallQcReportViewBuilder` 解析 `ai_call_qc_result.raw_result`，按 `qcResultId` 关联）。

**涉及文件**

- 后端 VO：`PersonalRecommendQcReportVO`、`PersonalRecommendQcDimensionVO`
- 解析：`service/aicallqcreport/support/AiCallQcReportViewBuilder.java`
- 前端：`PersonalRecommendDetailDrawer.vue`、`api/learn/personalrecommend/index.ts`

---

## 10. 避坑清单（个人提炼）

| 现象 | 根因 | 做法 |
|------|------|------|
| `Unknown column 'tenant_id'` | 建表漏列，框架仍追加租户条件 | ALTER + 新 SQL 带列；见 [[AI工作区/临时分析/2026-06-25_learn表缺少tenant_id报错.md]] |
| 列表空、库里有数据 | Job `@TenantIgnore` 写入 `tenant_id=0`，Admin 查 tenant=1 | 写路径 `TenantUtils.execute(1L, ...)`，与读端一致 |
| 推送对象「未关联系统用户」 | 质检表 `user_id` 不是 `system_users.id` | 上游写入对齐 system 用户主键 |
| `selectPage` 编译二义性 | 自定义分页与 `BaseMapperX` 重名 | 改名为 `selectPageByReqVO` |
| 菜单 SQL 执行失败 | `@parent_menu_id=0` 等变量未就绪 | 后台手动配菜单 + 按钮，字典 SQL 可单独跑 |

**设计原则（下次改类似功能时先想）：**

1. **读写 tenant 一致** — Job/异步线程也算「写端」，不能只管 HTTP 请求的租户。
2. **详情页先定信息层级** — 概要 → 质检（含弱项）→ 业务列表 → 调试 JSON；重复字段先删再补。
3. **外脑与内核分工** — 排查过程、会话结论进 `AI工作区/`；可复用的架构与决策沉淀在本备忘（个人思考）。

---

## 11. 复盘要点（2026-06-25）

**做得好的**

- 从「列表查不到」反推到 Job 写入 tenant，而不是只改查询。
- 详情抽屉用 qcReport 统一质检展示，弱项并入维度表，减少运营看两遍。

**下次注意**

- 新表建 DDL 时对照框架多租户字段，别等运行时 SQL 报错。
- 长会话有结论就同步 AI 工作区；个人备忘在里程碑或「升华」时再合并，避免双份维护。

---

关联：[[Cursor-Juyao安装备忘]] · [[AI工作区/会话存档/2026-06-25_学习计划推荐与Admin详情_AI摘要.md]]
