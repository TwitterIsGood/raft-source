# Raft v1.45.0 上游功能迭代内审清单

> 内部审阅用，不对外发布。

## 基线信息

| 项 | 值 |
|---|---|
| 上游基线 | `upstream/main` @ `8a89bcc6`（tag `v1.45.0-source.1`，2026-12-04） |
| 对比母版本 | v1.24.0-source.1（我们生产当前运行版本） |
| release 快照 | v1.29.3-source.1 → v1.33.1-source.1 → v1.45.0-source.1 |
| PG 迁移 | 新增 143 条（0693–0836） |
| RisingWave | 新增 081「computed joint members」整条链 |
| 运行时 | Node 24.22.3、`@oxc-node/core` 1.0.3、Vite 8 |

**本分支说明：** 上游代码原样快照，仅做两处改动——移除 `LICENSE`、加入本清单。不包含我们的定制补丁、部署证书、密钥或 `.env`。

## 一、功能迭代列表（按主题）

### 1. 语音（Raft Voice）
- [ ] Agent 语音通话：浏览器加入 LiveKit 房间，holt-live agent session 以 Agent 身份说话，Raft 不传音频；通话中可 `ask_agent` 追问、查状态；有每人每 Agent 每日预算和单次时长上限。证据：`services/agentVoiceCallService.ts`、迁移 0701/0717、依赖 `@holtjs/live-client`。
- [ ] Composer 语音听写：按 server/user/UTC 日做配额桶。证据：`routes/voiceDictation.ts`、迁移 0815。
- [ ] 旧的 `agent_call_v0` 退休。证据：迁移 0697/0698。
- 开关：`agent_voice_v1`，默认关。

### 2. 收件箱 / 未读体系重构（架构级）
- [ ] 收件箱行内更新、行位置 v1、`change_log_inbox_rows`、Agent 事件投递、通知事件 traceparent。证据：迁移 0700/0714/0733/0745/0806。
- [ ] 通知降噪：`messages_counts_unread`、`quiet_for_people`、频道静音提示、system message 仅历史可见、空闲预取。证据：迁移 0795/0811/0781/0796/0789。
- [ ] RisingWave 081：26 个新视图 + PG 逻辑复制 publication 准备脚本，joint channel 成员计算整体迁移。证据：`infra/risingwave/sql/081-computed-joint-members/`。
- [ ] Agent Lounge 保留 slug、频道改名历史。证据：迁移 0776/0797。

### 3. Artifacts / 对象窗口
- [ ] Settled Artifacts：记录结算人、时间、版本。证据：`apps/artifacts/settle.ts`、迁移 0749。
- [ ] Artifact 链接来源/目标、反链、OG 图、评论位置。证据：`apps/artifacts/contentLinks.ts`、`references.ts`、迁移 0748/0750/0766。
- [ ] 迷你窗口 `artifact_mini_window_v0`；桌面端 Chat object windows `chat_object_window_v0`。证据：迁移 0758/0773。
- [ ] App card 执行者、按安装维度按钮、卡片加密 key 与 kid 轮换。证据：迁移 0705/0709/0712/0835。

### 4. Computer / Daemon 管理
- [ ] 一键配对：`raft-computer --pair <id>` + 同机浏览器 loopback 登录（RFC 8252 + PKCE）。证据：`routes/computerPairings.ts`、迁移 0736/0756。
- [ ] Computer 交接/转移、吊销原因、升级失败自动重试、`workerRuntimes` 等 computer settings。证据：迁移 0782/0783/0785/0708/0816。
- [ ] daemon 实例、worker runtimes / worker events / 运行中 worker 可见性。证据：迁移 0718/0814、`routes/computerWorkerRuntimesRoutes.ts`。

### 5. 登录与安全
- [ ] Passkey RP ID 从 `raft.build` → `app.raft.build`，每条凭据记录注册时的 RP ID。证据：迁移 0737。
- [ ] App 网页端 step-up、App 登录请求区分客户端平台。证据：`services/appStepUpService.ts`、迁移 0755/0774。
- [ ] 「我的登录」：查看/撤销其他登录、断连预览。证据：`routes/mySessions.ts`。
- [ ] Handle 仿冒防护（UTS #39 skeleton）。证据：迁移 0830/0831。
- [ ] App 卸载后通知 `installation_removed`；移除旧 provider connections 表；NUL 字符拒绝。证据：迁移 0726/0744/0820–0822。

### 6. 数据导出
- [ ] 个人 / 整个 Server 的导出任务，流式 ZIP。证据：`routes/dataExports.ts`、`services/dataExport/`、迁移 0734、依赖 `yazl`。

### 7. 商业计费
- [ ] $20/人/月 Pro 定价（person_v2），新老价格切换脚本。证据：迁移 0780、`scripts/pro-pricing-cutover.ts`。
- [ ] FFA server plan entitlement 输入/变更。证据：迁移 0716/0724。

### 8. Agent 迁移
- [ ] 可恢复迁移包、用户忽略名单、迁移预检/落地、可 dismiss 的迁移通知。证据：`packages/daemon/src/agentMigration*.ts`、迁移 0770/0819。

### 9. App / Marketplace
- [ ] 安装/卸载事件与 removals。证据：迁移 0820–0822、`services/appInstallationRemovals.ts`。
- [ ] App release notes（审核、撤回语义）。证据：迁移 0808/0818。
- [ ] App agent access / runtime control / 通知唤醒规则。证据：迁移 0799/0802/0793。
- [ ] Action card 状态与根频道、marketplace 权限审查、managed MCP 个人账号与 Server 背书、Perplexity MCP 模板。证据：迁移 0803/0784/0742/0731/0732/0696。

### 10. 聊天体验
- [ ] Quote Reply v0（同会话引用回复，内联 Markdown）。证据：迁移 0747。
- [ ] DM 回复位置、线程排序、task v2 conversations、外部邀请/mention、timeline conversation id。证据：迁移 0754/0738/0707/0725/0832/0764。

### 11. 基础设施 / 可观测性
- [ ] ingress 区分 CloudFront / Global Accelerator、响应压缩、未知路由处理。证据：`lib/requestIngress.ts`、`middleware/responseCompression.ts`、`lib/unknownRoute.ts`。
- [ ] trace-client、PG activity monitor、搜索服务重构。证据：`packages/trace-client`、`db/pgActivityMonitor.ts`、`services/coreSearchService.ts`。
- [ ] 依赖升级：Node 24.22.3、`@oxc-node/core` 1.0.3、Vite 8、CodeMirror、turndown/remark、undici 8、`@cursor/sdk` + `@earendil-works/pi-*`。

### 12. 已下线，不是新功能
- [ ] Raft Code 是**加了又删**：0809 建表 + `raft_code_v0`，v1.40 前后移除（0825–0828 删表删外键）。升级到 v1.45 不会有这个功能。

## 二、重点内审项

- [ ] **数据迁移风险**：143 条迁移是否含破坏性变更、锁表时间、是否可逆；是否需要提前备份/演练。
- [ ] **RisingWave 081**：publication/slot 准备、parity 校验、回滚路径。
- [ ] **安全**：passkey RP ID 迁移、step-up、handle 仿冒防护、App 卸载通知、provider connections 表移除的影响面。
- [ ] **隐私**：数据导出包含哪些字段、谁能发起、保留期。
- [ ] **计费**：person_v2 定价切换脚本是否会在我们环境误触发。
- [ ] **供应链**：新增依赖（`@botiverse/oar`、`porthole`、`@holtjs/live-client`、`@cursor/sdk`、`@earendil-works/pi-*`、CodeMirror、yazl 等）的来源与许可证。
- [ ] **默认开关**：确认哪些 flag 默认开、哪些默认关；升级本身不应意外打开新功能。
- [ ] **移除项**：provider connections、legacy reminder 路径、Raft Code 等下线是否影响现有数据。

## 三、审阅命令

```bash
# 只看业务代码，排除 drizzle snapshot
git diff upgrade/v1.24.0..review/upstream-v1.45.0 -- \
  packages/server/src packages/web/src packages/shared/src packages/daemon/src packages/cli/src

# 只看迁移
git diff --stat upgrade/v1.24.0..review/upstream-v1.45.0 -- packages/server/drizzle

# 只看 RisingWave
git diff --stat upgrade/v1.24.0..review/upstream-v1.45.0 -- infra/risingwave

# 新功能开关
git grep -n "_v[0-9]'" review/upstream-v1.45.0 -- packages/server/src | head -50
```

## 四、确认结论

- [ ] 功能范围已确认，无未知的对外能力扩张
- [ ] 证书/密钥/内部地址未进入仓库
- [ ] 迁移与 RisingWave 升级方案已评审
- [ ] 依赖与许可证已评审
- [ ] 同意进入合并/升级排期
