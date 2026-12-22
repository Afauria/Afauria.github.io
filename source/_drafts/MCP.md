	PO(Skill)不会取代MCP
		核心区别：MCP提供能力/连接；Skill提供策略/方案
		官方定义：MCP用于连接；Skill用于程序化知识
		通俗例子：MCP=搜索工具；Skill=搜索策略+结果处理方法
	4个常用MCP
		Context Seven MCP
			定位：编程利器
			作用：自动获取编程库最新文档，解决模型知识滞后问题
		Markdown MCP
			定位：开源下载量最高
			作用：网页转Markdown，减少Token消耗，保留核心文本
		EXA MCP
			定位：口碑好的搜索MCP
			作用：语义搜索，匹配关键词+理解语义，搜索最新动态
		Playwright MCP
			定位：强大浏览器操作工具
			模式：有头/无头
			作用：操作浏览器、截图分析、获取动态网页DOM数据
	补充MCP
		BO C Store MCP
			适用：Cherry Studio等AI客户端
			作用：创建/修改文件、重构文件夹结构

	🔥 核心观点
		90%的人跟风MCP踩坑
		CLI+markdown >> MCP（编码Agent最优解）
	⚠️ MCP核心问题
		架构复杂：三层分布式，4条链路，故障点多：Agent->Client->Server->工具
		调试困难：工具/协议/传输层报错难定位
		Token爆炸：初始化全量schema，占用数万token
		模型受限：僵化JSON，扼杀自学习能力
		成本高：开发部署周期长，维护繁琐
		搭Server、写Client、鉴权、会话状态
	✅ CLI+Markdown优势
		架构极简：2条链路，直接调用子进程
		极省Token：三层渐进披露，启动仅50token
		模型友好：Shell/Git等预训练知识，认知阻力小
		落地高效：改造周期短，复用现有工具
		稳定可靠：无状态、无多余进程
	📊 真实落地案例
		背景：企业级CICD平台工具接入
		MCP方案：初始25000token，周期1-2周
		CLI+Skill方案：初始50token，1天完成
		效果：效率提升约500倍，更稳更快省成本
	💡 适用场景
		MCP适用：跨网络实时双向通信、长连接、订阅推送
		CLI+Markdown适用：90%编码Agent、本地工具、现有API封装
	🧠 核心结论
		链路越短，稳定性越高
		UNIX哲学更适配现有大模型
		选方案：以Agent高效为核心，不盲目追新

# OpenClaw

	一、OpenCloud核心认知
		项目：GitHub 33万star，橙皮书百万人阅读
		核心价值：非聊天，可操作电脑、自动执行、远程干活、持续学习
		演示工具：Q Cloud（一分钟安装、免配环境、免费token、微信官方插件）
	二、9个使用技巧
		入门技巧
			三份核心配置文件
				soul.md：AI行为准则（先结论、不废话、不编造）
				user.md：个人信息（姓名、时区、工作、输出偏好）
				A卷尺.md：操作手册（执行流程、交付标准、安全确认）
			微信远程操控
				工具：Cloud boat官方插件
				功能：手机发指令→电脑自动执行→结果回传微信
				拓展：支持企业微信/QQ/飞书/钉钉/微信客服号
			灵感广场+Skill市场
				灵感广场：现成技能SOP（办公、学习、娱乐、自律）
				Cloud hub：3万8000+技能，自然语言一键安装
				注意：按需安装，避免占用上下文
		进阶技巧
			双层记忆系统
				长期记忆：memory.md（偏好、纠错、关键决策，≤100行）
				每日记忆：自动生成当日交互文件
				维护：定期排查、精简内容
			定时任务
				两种模式：Crontab定点执行、Heartbeat心跳检测
				Q Cloud：可视化界面，自动推送结果
			模型省钱策略
				免费额度：每日4000万免费token
				多模型切换：deepseek、kimi、通义千问等
				包月计划：对接厂商coding plan
		高级技巧
			多Agent协作
				优势：省钱、上下文不串
				创建：独立人格、记忆、工具权限
				示例：research（调研）、monitor（监控）
			安全防护
				风险：Prompt注入攻击
				防护：安全规则、权限控制、定期体检
				Q Cloud：AI沙箱、Skill自动扫描
			备份与同步
				方式：Git版本控制
				操作：初始化→提交→跨设备同步
				注意：不提交API密钥
	三、OpenCloud进化阶段
		会聊天→会干活→会自动干活



SKILL：Skill Vetter、Tavily Search、Summarize、Playwright、Find skill、skill Creator、Self-Improving Agent、
kepano/obsidian-skills



