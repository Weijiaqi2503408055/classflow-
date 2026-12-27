# CHANGELOG · ClassFlow 增量优化

本项目遵循「按版本记录、按类别（新增 / 变更 / 修复 / 安全 / 测试 / 文档）记录」的变更日志。基线为 GitHub `djy-ar/ClassFlow0`（下称 **v1.0 基线**），本仓库在其上做两轮增量优化并整合为最终交付。

---

## 版本总览

| 版本 | 日期 | 主题 | 关键变化 | 验证结果 |
| --- | --- | --- | --- | --- |
| v1.0 基线 | — | 原型 | 前端 + 零依赖 Node 局域网服务器；名单 / 弹幕 / 发题 / 答题 / 统计 | 前端自测 238 / 241（3 项失败） |
| **v1.1.0** | 2026-12-25 | 身份可信 · 当堂课 · 档案可证 | 服务端教师鉴权、当堂课（开课/课堂码/签到/点名/抢答/结算）、可验真课堂档案、修复基线 3 项断言 | 241/241；140/140；39/39 |
| **v1.2.0** | 2026-12-25 | 公平性 · 智能性 · PPT 嵌入 | 承诺—揭示点名、公平窗口抢答、一次有效提交与完整性信号、规则冻结公开、确定性学情、异常发言暂扣审核、AI 草稿 + D8、PowerPoint 加载项联动 | 241/241；192/192；74/74；12/12 |
| **v1.2.0-hotfix** | 2026-12-27 | 线上真实课堂联调修复 | 修复身份弹窗字段遮挡、导入名单令牌擦除、学生扫码丢失平台分享码；补充学生端实测证据 | 专项 10/10 + 11/11；全套回归通过；学生端扫码签到实测通过 |
| **v1.2.0 最终交付** | 2026-12-27 | D1–D8 整合 | 按课程交付清单整合文档、附件、D8 原始证据与实验过程；`package.json` 保持 1.2.0 | 线上复测通过；交付包校验通过 |

---

## v1.2.0（2026-12-25）—— 公平性 · 智能性 · PPT 嵌入

> 主题：按第二轮要求，把「随机」变成可复算的机制，把「智能」建立在确定性统计之上，把互动嵌进真实 PPT 放映。

### Added（新增）

**公平性**

- `server/fairness.js`（184 行，纯函数）：`newSeed`、`seedCommit`、`rollcallScore`、`buzzerScore`、`pickRollcall`、`pickBuzzerWinner`、`poolDigest`、`verifyFairness`；导出算法常量 `ROLLCALL_ALGORITHM / BUZZER_ALGORITHM / SEED_COMMIT_RULE / FAIR_BUZZ_WINDOW_MS / BUZZ_WINDOW_MIN_MS / BUZZ_WINDOW_MAX_MS`。
- 开课生成 `draw_seed` + 公布 `seed_commit`（`SHA256("CF-ROLLCALL-SEED|" + live_id + "|" + seed)`），课中不下发 seed（`POST /api/live/open`）。
- 点名：每轮冻结已签到池、公开 `pool_digest`、HMAC 最小者中签、同轮不重复、抽完自动开新轮；记录 `method:"fair-v1"`、`draw_seq`、`pool_size`、`pool_digest`、`chosen_score`、`seed_commit`、`cycle_reset`。
- 公平抢答（默认）：`POST /api/live/buzzer/open` 不传 `mode` 时默认 `fair`，`window_ms` 默认 2000（800–5000 夹取）；窗口内 `POST /api/live/buzz` 每人一次入池且幂等（`already:true`）；到期 `finalizeDueBuzzers → settleFairBuzzer` 按 `HMAC-SHA256(seed, "CF-BUZZER|live_id|buzzer_id|ref")` 选赢家，`selected_by:"hmac-sha256-fair-window"`、`chosen_score`。
- 速度模式保留：`mode:"race"` 先到先得（`selected_by:"race"`，后到 409「手慢了」）。
- 完整性事件：`db.integrityEvents` + `logIntegrity` / `integrityView`；`repeat_answer`、`fast_answer`（<1000 ms，PPT 触发题以 `active_question.opened_at` 起算）、`shared_device`、`device_rebind_in_live`；**只提示不判罚**，对外去掉完整学号。
- 规则冻结：`live.rule_snapshot`（`pointRules` + 当堂点名/抢答分值 + `rules_version: classflow-rules-2026.12` + `frozen_at`）；`GET /api/scoring/rules` 免登录返回 `items / policies`；课中改积分规则或满分权重 → 409；积分记录带 `rule_id / event_key / session_id / delta`，同 `event_key` 幂等。
- 档案清单新增：`manifest.fairness`（`randomness` 揭示 `seed`、`rollcall.cycles`、`buzzer` 规则）、`manifest.scoring_rules`、`manifest.analytics`、`manifest.ai_assist`、`manifest.ppt`、`manifest.privacy`。
- `POST /api/archives/verify` 扩展：在哈希链校验外重放点名与公平抢答，返回 `fairness_ok / fairness_skipped / rollcall_ok / buzzer_ok / checked_rollcalls / checked_buzzers / fairness_reason`；旧档案无 `fairness` 时安全跳过。
- 教师端「随机性承诺」「公平性复算凭据（承诺 → 揭示）」「评分规则（本堂冻结）」「作答完整性（仅提示）」展示；学生端公平抢答等待开奖文案、答题一次提交与截止后公布判定。

**智能性**

- `questionAnalytics`：`answered / objective_answered / correct / accuracy / accuracy_pct / difficulty（易≥80%、中≥50%、难<50%）/ option_counts / top_wrong_option / top_wrong_count / answered_rate / unanswered / too_fast_count`。
- `computeLiveInsights`（`generated_by:"deterministic-rules-v1"`）：出勤（含 `expected_count / pending_leave / checkin_rate_pct`）、逐题、弹幕预警、完整性计数与最近事件、`hints`（`attendance_low / late_many / question_hard / question_easy / question_unanswered / participation_low / answer_integrity / device_sharing / danmaku_pending / all_good`）；`GET /api/live/insights`（教师令牌，学生 401）。
- 弹幕分类 `classifyDanmaku`：`link / contact / ad`（high）→ 自动暂扣 `visible:false, auto_hidden:true, review_state:"pending"`；`repeat_chars / mass_same`（warn）→ `review_state:"flagged"` 仍可见；`POST /api/danmaku/approve {id, visible}`（教师）放行 / 保持隐藏，学生 401；`POST /api/danmaku/hide`。
- AI 辅助：`POST /api/ai/assist {task:"comment"|"questions", instruction}`（教师令牌、进行中课堂）；`POST /api/ai/feedback {id, action:"accepted"|"edited_accepted"|"rejected", edited_output?, adopted_question_ids?, note?}`；`GET /api/ai/interactions`（倒序并合并教师动作）。
  - `buildAiContext`：仅 5 项脱敏汇总（签到 / 题干与正确率 / 弹幕计数 / 完整性计数 / 确定性提示），不含姓名、学号、弹幕原文、作答人；`aiDataSource()` 固定 5 项写入每条记录。
  - Provider 标注：无 `CF_AI_ENDPOINT/CF_AI_API_KEY/CF_AI_MODEL` 时 `provider:"offline-template", model:"classflow-offline-draft-v1", is_llm:false`，页面徽标「本地草稿模板（非大模型）」，正文注明「未调用外部大模型」；配置后 `openai-compatible`，失败降级 `external-failed`。
  - D8：数据目录 `D8-ai-interactions.jsonl`，每次生成追加 `record_type:"ai_interaction"`，每次教师反馈追加 `record_type:"teacher_feedback"`；`appendD8` 失败仅记控制台错误，不阻断主流程。
- 前端：`#aiProviderBadge`、AI 草稿卡与 D8 列表、学情卡、规则卡、完整性列表、弹幕审核区（`pages/ppt-bridge.html`）。

**PPT 嵌入**

- `pages/ppt-bridge.html`（教师控制台）：生成 / 断开配对码、下载 `classflow-bridge.txt`（CRLF，两行：服务器地址 + 配对码）、翻页绑定（`question` / `wall` / `none`，`none` 不落库）、现场出题、当前页与事件、学情/统计、待审弹幕审核、打开弹幕墙、断开联动；约 1.5 s 轮询 `/api/ppt/state`。
- `pages/wall.html`（投影弹幕墙，`?bridge=CODE`）：深色全屏；约 1.2 s 轮询 `/api/ppt/wall`；显示当前随堂题 / 待机页、课堂码与扫码二维码、已审核弹幕、全屏；失效提示。
- `assets/vendor-qrcode.js`：离线二维码生成（开课页与投影墙使用）。
- PPT 桥接接口：`POST /api/ppt/session`（6 位码、4h、绑定本堂课、旧码失效）、`POST /api/ppt/bindings`、`POST /api/ppt/slide`（**仅配对码**；无效 403、课堂结束 409）、`POST /api/ppt/disconnect`、`GET /api/ppt/state`（教师）、`GET /api/ppt/wall`（仅配对码）。
- `applyPptSlide`：命中随堂题 → 截止旧题并发布/激活（`triggered_by:"ppt"`）；命中弹幕墙 → 开启并记 `wall.slide_index`，翻离自动关闭；未绑定页仅截止旧题；记录 `ppt_slide`、`ppt_events`（最近 50 条）与心跳 `last_seen_at / slide_index`。
- `reports/ppt/ClassFlow-PPT-Link.ppam`：PowerPoint 加载项（标准模块 `CFLink` + 类模块 `CFEvents`，`Auto_Open` 挂接 `WithEvents Application`，`SlideShowBegin / SlideShowNextSlide → CFNotifySlide`；`ReadConfig` 兼容 CRLF/LF；`Utf8Bytes` 跳 BOM + `JsonEsc` `\uXXXX`；`SlideTitle` 最大字号回退）。
- `reports/ppt/ClassFlow-Interactive-Slides.pptx`：8 页演示课件（960×540；第 3 页随堂题、第 4 页知识点、第 5 页弹幕讨论）。
- 实测证据：`reports/ppt/ppt-show-slide-1/3/4/5.png`、`ppt-web-*.png`（共 13 张）、`ppt-e2e-results.json`（12/12）、`ppt-live-evidence.json`、`ppt-run-log.json`。
- `pages/live-class.html` / `assets/live-class.js`：PPT 触发题在学生端同步显示；提交后不可改；截止后显示判定与正确答案；弹幕墙开启后学生可发弹幕；扫码自动带入课程与课堂码。

**工具与文档**

- `package.json`：version `1.2.0`；`scripts.start = node server/classroom-server.js --no-open`、`scripts.test = node assets/run-tests.js && node server/live-selftest.js`、`scripts.test:live`；`engines.node >=18`。
- `OPTIMIZATION.md` 重写为 v1.2.0（九节：结论、对照表、公平性、智能性、PPT、文件变化、验证、边界、下一步）；`USAGE.md` 重写为 v1.2.0（新增第 6 节 PPT 嵌入指南与排障、第 7 节自测与截图）。
- `思考过程与思维导图.pdf` 更新为 19 页两轮合册；新增 `思维导图-第二轮.svg`。
- `reports/`：`live-selftest-results.md`（192 项）、`e2e-v2-results.json`（74 项）、`screenshots/v2/`（19 张）、`ppt/*`。

### Changed（变更）

- `POST /api/answers`：同题已提交后再次提交**不同**答案，由允许改答改为 **400「本题已提交，不能修改」** 并记 `repeat_answer`；首次提交锁定。
- 抢答默认模式：由「先到先得」改为「公平窗口」；速度模式需教师显式 `mode:"race"`（页面下拉默认公平窗口）。
- 作答计时的「过快」判定基准：由题目创建/发布时间改为 `active_question.opened_at`（PPT 触发题避免误判）。
- `POST /api/ppt/bindings`：`none` 页不落库，只保存有效动作；同页去重、按页升序、最多 200 条。
- 规则卡 meta 文案补充 `rule_id` 说明；档案详情补充公平性复算凭据、冻结规则、AI 计数。
- `server/classroom-server.js` 由 1,409 行增长到 3,050 行；`assets/live-class.js` 扩至 1,408 行；`OPTIMIZATION.md`/`USAGE.md` 整体重写。
- 线上实例重新发布同步 v1.2（代码先发布，`package.json` 版本号随后更新为 1.2.0）。

### Fixed（修复）

- 实测修复 5 类 PowerPoint 联动问题：`.pptx` 无法注入 `ThisPresentation` 事件 → `.ppam`；VBA `Line Input` 只认 CR（LF 被读成一行）；ADODB BOM 导致 `MidB` 返回字符串、`WinHttp.Send` 发出非法 JSON（400）；空白版式 `Shapes.Title` 为空（最大字号回退）；200% DPI 截图裁切与窗口遮挡（`SetProcessDPIAware` + `PrintWindow`）。
- 测试脚本稳定性：去掉会令 `SlideShowWindows.Item(1)` 为空的置顶调用，每步重取放映窗口；截图前等待页面渲染目标文本。
- 自测回归：旧抢答用例显式 `mode:"race"`；第二堂课补王五签到并修正期望积分；重复提交断言由 409 改为 400 + `/已提交/`。
- 端到端：修正弹幕页标题断言（`/最难的是什么/`）；规则卡 `rule_id` 文案与断言一致。

### Security（安全）

- 新增配对码鉴权模型：`/api/ppt/slide` 与 `/api/ppt/wall` 不要求教师令牌，但仅能执行本堂课已保存动作 / 读取投影只读数据；不返回学号姓名；配对码 4h TTL、内存存储、重启失效、单课程单码。
- `/api/ppt/wall` 仅返回 `visible !== false` 的已审核弹幕与当前题；待审弹幕不上墙。
- 投影页 URL 含 `bridge=` 属敏感信息，文档多处提示勿投屏；`classflow-bridge.txt` 明文勿外发。
- 学生调用 `/api/danmaku/approve`、`/api/live/insights`、`/api/ai/*`、`/api/ppt/state` 一律 401。

### Tests（测试）

| 套件 | 变化 | 结果 |
| --- | --- | --- |
| 前端规则 `node assets/run-tests.js` | 断言源 `suite.js` 未改 | 241 / 241 |
| 服务端 `node server/live-selftest.js` | 140 → **192** 项：新增 公平性 15、智能性 15、PPT联动 12、AI辅助 9（并调整鉴定/当堂课/档案组） | 192 / 192 |
| 端到端 `_e2e/run-e2e-v2.js`（工作区） | 新增公平复算、D8、PPT 控制台、篡改定位 | 74 / 74 |
| 真实 PowerPoint `_tmp/ppt-e2e.js`（工作区） | 新增 | 12 / 12 |

---

## v1.1.0（2026-12-25）—— 身份可信 · 当堂课 · 档案可证

### Added

- `server/archive-chain.js`（143 行）：`sha256Hex`、`hmacHex`、`canonicalJson`、记录哈希链（`GENESIS` / `prev_hash` / `hash`）、`signManifest` 清单签名、`verifyArchive` 验真与 `broken_at` 定位、跨卷 `prev_archive_hash` 衔接。
- 服务端教师鉴权：`crypto.scryptSync` 口令哈希（`teacherAuth`）、HMAC-SHA256 令牌（12 小时、绑定 room、`payload.sig` 格式）、登录失败限流（同一来源 5 分钟内最多 8 次失败，429）、`POST /api/auth/teacher`、`POST /api/auth/teacher/password`；教师接口统一 `needTeacher`。
- 学生身份：`POST /api/student/verify`（名单内核验本人学号）；设备绑定与换绑审批（`/api/course/rebind`、`/api/course/rebinds/approve`）。
- 当堂课（`/api/live/open|join|checkin|checkin/close|state|me|rollcall|rollcall/award|buzzer/open|buzz|buzzer/close|close`）：一键开课、6 位课堂码、二维码、当堂签到（前 5 分钟正常 / 之后迟到）、随机点名（已签到池、同轮不重复、自动下一轮）、抢答、结束结算与封存。
- 课堂档案（`/api/archives`、`/api/archives/detail`、`/api/archives/verify`）：记录哈希链 + 清单签名 + 跨卷衔接；学号打码 + `student_ref` / `device_ref`；档案包不含密钥与完整学号；可下载 JSON。
- `pages/live-class.html`、`assets/live-class.js`、`assets/live-class.css`：当堂课教师 / 学生双视图。
- `server/live-selftest.js`（初版 140 项）与 `reports/live-selftest-results.md`。

### Changed

- `server/classroom-server.js`：教师接口改为校验令牌；`/api/roster` 非教师只返回姓名，`students` 为空；教师身份不再信任 `X-CF-Role` 头。
- `assets/cloud-http.js`：登录 / 令牌管理（`localStorage`）、请求头带 `X-CF-Teacher-Token`。
- `index.html`、`assets/classflow.js`、`pages/course-settings.html`、`pages/course-rules.html`、`pages/data-statistics.html`：接入服务端登录与「当堂课」入口（保留旧路径）。

### Fixed

- 基线 3 项失败断言修复（归档出勤率、缺勤人数、请假恢复状态），前端自测由 **238 / 241 → 241 / 241**：
  - 归档 · 出勤率（正常+迟到）/总数：`75%` → `50%`；
  - 归档 · 缺勤人数：`undefined` → `1`；
  - 签到 · 请假选择：未勾选的原请假恢复「正常」：`其他` → `正常`。

### Security

- 教师身份由客户端自报（`X-CF-Role`）改为服务端口令哈希 + HMAC 令牌；口令错误返回 401；跨课程令牌 401；限流 429。
- `/api/roster` 隐私收紧；档案导出脱敏。

### Tests

- 前端规则：241 / 241（`reports/self-test-results.md`）。
- 服务端：140 / 140（`reports/live-selftest-results.md`，后随 v1.2 扩展为 192）。
- 端到端 v1（`_e2e/run-e2e.js`）：39 / 39（`reports/e2e-results.json`，历史记录保留）。

---

## v1.2.0-hotfix（2026-12-27）—— 线上真实课堂联调修复

> 主题：线上发布后由真实教师 / 学生操作暴露的三个问题，逐一复现、修复、回归并重新发布；结论与学生端实测截图见 D6 第 5–6 节。

### Fixed（修复）

1. **教师身份弹窗字段遮挡**（`assets/style.css`）：`.cf-field{display:block}` 覆盖 HTML `hidden` 属性，导致选「我是教师」后教师口令框隐藏、学号框可见。新增 `[hidden]{display:none !important}`。
2. **导入名单 401 死循环**（`pages/course-settings.html`、`assets/classflow.js`）：`switchCourse` 重建身份时擦掉服务端签发的 `teacher_token`，点「导入名单」返回 401、首页清身份又弹框。新增 `keepTeacherToken()` 保留令牌，失效时清旧身份并回到带口令框入口；同步修正 `pages/live-class.html` / `USAGE.md` 过时文案。
3. **学生扫码「链接不完整」**（`server/classroom-server.js`、`assets/live-class.js`、`pages/wall.html`、`pages/ppt-bridge.html`）：托管平台首访 `?sharecode=` 后 302 抹掉查询参数并写 HttpOnly Cookie，二维码只拼 `room/code` 导致学生手机首次扫码被拦。新增 `GET /api/public-share` 下发 `CF_SHARE_CODE`（默认 `QMEAREIJMD`，设空关闭），教师端 / 投影墙 / PPT 联动页链接自动携带 `sharecode` 并过滤无关参数。

### Added（新增）

- `GET /api/public-share`：免登录返回分享码，仅用于二维码拼接，不含任何学生或课程敏感数据。
- `选课名单.xlsx`：按截图生成的导入用名单（学号文本格式），附于 `05-实施成果/`。
- `实验过程截图/`：教师开课后学生端扫码身份确认、进入课堂未签到、已签到迟到共 3 张连续实测截图。
- D6 第 5 节完整实验过程、D7 部署交付手册、D8 AI 交互过程证明；D8 原始对话导出更新至 913 次工具调用。

### Tests（验证）

- 专项：教师入口 / 名单导入修复 **10/10**（`reports/entry-fix-results.json`）；扫码分享码修复 **11/11**（`reports/share-qr-results.json`）。
- 全套回归：241/241、192/192、74/74 通过；线上无 Cookie 上下文扫码实测通过；学生手机端真实扫码签到 3 张截图留证。

---

## v1.0 基线（原始仓库 `djy-ar/ClassFlow0`）

- 未改动文件（保持与原仓库字节一致）：`ClassFlow.cmd`、`assets/CHANGELOG.md`、`assets/classflow-pages.css`、`assets/classflow-pages.js`、`assets/cloud-mock.js`、`assets/course-calendar.css`、`assets/course-calendar.js`、`assets/course-core.js`、`assets/export-transcript.js`、`assets/run-tests.js`、`assets/stop-classroom.ps1`、`assets/style.css`、`assets/suite.js`、`server/README.md`、`.github/**`。
- 基线已知问题：教师身份可伪造（`actor(req)` 读 `x-cf-role`）；`/api/roster` 全量返回；无当堂课 / 档案 / 公平性 / 学情 / PPT；前端自测 3 项失败。

---

## 兼容性与迁移说明

- **数据向后兼容**：`ensureDb()` 为旧库补 `integrityEvents / aiInteractions / teacherAuth / authSecret / archiveSalt` 等字段；旧 `liveSessions` 由 `ensureLiveState()` 补公平性与 PPT 字段；旧档案无 `fairness` 时验真返回 `fairness_skipped:true`。
- **接口变更**：新增接口不影响旧接口；两处行为变更需注意：`POST /api/answers` 重复提交返回 400；`POST /api/live/buzzer/open` 默认模式为 `fair`（旧先到先得语义需显式 `mode:"race"`）。
- **静态资源**：新增页面与脚本均为独立文件；未引入构建工具，直接由 `server/classroom-server.js` 提供。
- **环境变量**：新增 `CF_AI_ENDPOINT / CF_AI_API_KEY / CF_AI_MODEL / CF_AI_TIMEOUT_MS`（可选）；`PORT / HOST / CLASSROOM_DB_FILE` 沿用。
- **D8 路径**：`D8-ai-interactions.jsonl` 跟随主库目录（`CLASSROOM_DB_FILE` 的 `dirname`），备份时与主库一并复制。

---

## 未变更 / 保留

- 前端规则断言源 `assets/suite.js`（696 行）保持原样，241 项断言全部通过，证明修复发生在被测业务代码而非改动测试。
- 原型的弹幕（60 秒冷却）、发题、投票、试卷、统计、课程设置与校历等能力保留；旧入口继续可用。
- 交付包未改动 `classflow-optimized/` 之外的工作区脚本（`_e2e/`、`_tmp/` 为测试与打包用，不随最终交付包分发，测试结果与截图已入库至 `reports/`）。
