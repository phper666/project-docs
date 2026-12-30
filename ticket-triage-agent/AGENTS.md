# 项目

<!-- team-workflow:begin -->
## AI 研发工作流（已接入）

- 流程定义见全局 AGENTS.md `team-workflow` 段；未加载 → 跑 phper666-teamflow-workflow-setup 或按 README 加载
- 文档地图：docs/spec/（共识/规则索引/团队配置/tools.json/变更摘要）、docs/spec/inputs/<slug>.json（输入元数据）、docs/spec/输入索引.md（由 inputs 生成）、docs/api/（契约）、docs/qa/、docs/quality/、docs/design/、docs/prd/、docs/prototype/、docs/ui/、docs/lessons/
- 载体：Q-items 见 docs/spec/团队配置.md；工具配置见 docs/spec/tools.json（未配置/未验证风险会记录）
- 设计与评审（Design-first）：所有产品需求必产共识/契约/QA/Design Review 四件套；新需求使用 `phper666-teamflow-tech-design/references/design-review-template.md`（含流程图/数据库表字段设计/API 接口与数据结构/依赖服务与上下游）；评审通过/frozen 后再冻结契约；开发前 Design Review 文档与契约均须 frozen；外部接口固定可 Contract-first
- 项目专属（ticket-triage-agent）：
  - 仓库布局：mode=A（独立文档仓 + 前后端各一仓），docs_root=ticket-triage-agent；代码仓 remote：BE https://github.com/phper666/ticket-triage-agent ，FE https://github.com/phper666/ticket-triage-agent-client （本机路径用 `layout_setup.py where --repo . --role be|fe|docs` 解析；实时接入状态用 `layout_setup.py status --repo <目录>` 查）
  - 角色/载体/合并/评审/worktree 模式见 `ticket-triage-agent/docs/spec/团队配置.md`；成员登记见文档仓根 `团队成员目录.json`
  - 学习/面试作品，去敏后公开：全部示例与测试用合成数据，**不写公司内部细节、真实 ticket、真实密钥**；API key 走环境变量不入库
  - 定位 copilot 非自动闭环：对外动作（发消息/回客户/commit/push/部署）一律人审；MVP 不接外部 IM API，日志由人工转发与回填
  - 学习导向节奏：技术点是什么 → 为什么选 → 最小实现 → 用户动手跑 → 面试话术；拆小步（15–60 分钟闭环）
  - 存量文档：代码仓 `docs/00-context.md` 起（Phase 7 增量接入，不重写、不改名），后续新需求从共识文档起走流程
<!-- team-workflow:end -->
