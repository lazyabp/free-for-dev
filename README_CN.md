# free-for.dev

如今,开发者和开源作者有很多提供免费额度的服务,但要找齐所有信息并做出明智决策需要花费大量时间。

这是一份提供开发者免费额度的软件(SaaS、PaaS、IaaS 等)及其他服务的列表。

本列表的范围限于基础设施开发者(系统管理员、DevOps 从业者等)可能会觉得有用的内容。我们热爱所有免费的服务,但最好保持主题聚焦。这条界线有时比较模糊,因此本列表带有主观性;如果你的贡献未被接受,请不要感到被冒犯。

本列表凝聚了 1600 多人的 Pull Request、评审、创意与付出。你也可以通过提交 [Pull Requests](https://github.com/ripienaar/free-for-dev) 来提供帮助,添加更多服务,或移除那些优惠已变更或已停用的条目。

[![Track Awesome List](https://www.trackawesomelist.com/badge.svg)](https://www.trackawesomelist.com/ripienaar/free-for-dev)

**注意**:本列表只收录 as-a-Service(即服务类)产品,不收录自托管软件。要符合条件,服务必须提供免费额度,而不仅仅是免费试用。如果免费额度按时间划分,则必须至少持续一年。我们还会从安全角度评估免费额度,因此支持 SSO 没问题,但我不会接受将 TLS 限制为仅付费层级可用的服务。

# 目录


  * [主要云服务商的永久免费额度](#主要云服务商的永久免费额度)
  * [云管理解决方案](#云管理解决方案)
  * [源代码托管仓库](#源代码托管仓库)
  * [API 数据与机器学习](#api-数据与机器学习)
  * [软件制品仓库](#软件制品仓库)
  * [团队与协作工具](#团队与协作工具)
  * [内容管理系统 CMS](#内容管理系统-cms)
  * [代码生成](#代码生成)
  * [代码质量](#代码质量)
  * [代码搜索与浏览](#代码搜索与浏览)
  * [CI 和 CD](#ci-和-cd)
  * [测试](#测试)
  * [安全与 PKI](#安全与-pki)
  * [认证授权与用户管理](#认证授权与用户管理)
  * [移动应用分发与反馈](#移动应用分发与反馈)
  * [管理系统](#管理系统)
  * [消息与流处理](#消息与流处理)
  * [日志管理](#日志管理)
  * [翻译管理](#翻译管理)
  * [监控](#监控)
  * [崩溃与异常处理](#崩溃与异常处理)
  * [搜索](#搜索)
  * [教育与职业发展](#教育与职业发展)
  * [电子邮件](#电子邮件)
  * [功能开关管理平台](#功能开关管理平台)
  * [字体](#字体)
  * [表单](#表单)
  * [生成式 AI](#生成式-ai)
  * [CDN 与防护](#cdn-与防护)
  * [平台即服务 PaaS](#平台即服务-paas)
  * [后端即服务 BaaS](#后端即服务-baas)
  * [低代码平台](#低代码平台)
  * [Web 托管](#web-托管)
  * [DNS](#dns)
  * [域名](#域名)
  * [基础设施即服务 IaaS](#基础设施即服务-iaas)
  * [托管数据服务](#托管数据服务)
  * [隧道 WebRTC WebSocket 服务器与其他路由](#隧道-webrtc-websocket-服务器与其他路由)
  * [问题跟踪与项目管理](#问题跟踪与项目管理)
  * [存储与媒体处理](#存储与媒体处理)
  * [设计与 UI](#设计与-ui)
  * [地图数据可视化](#地图数据可视化)
  * [软件包构建系统](#软件包构建系统)
  * [IDE 与代码编辑](#ide-与代码编辑)
  * [分析与事件统计](#分析与事件统计)
  * [访客会话录制](#访客会话录制)
  * [国际手机号码验证 API 与 SDK](#国际手机号码验证-api-与-sdk)
  * [支付与账单集成](#支付与账单集成)
  * [Docker 相关](#docker-相关)
  * [开发者博客平台](#开发者博客平台)
  * [评论系统](#评论系统)
  * [截图 API](#截图-api)
  * [Flutter 相关与无 Mac 构建 iOS 应用](#flutter-相关与无-mac-构建-ios-应用)
  * [隐私管理](#隐私管理)
  * [杂项](#杂项)
  * [远程桌面工具](#远程桌面工具)
  * [其他免费资源](#其他免费资源)

























































## 主要云服务商的永久免费额度

  * [Google Cloud Platform](https://cloud.google.com)
    * [App Engine](https://cloud.google.com/appengine) - 每天 28 个前端实例小时、每天 9 个后端实例小时
    * [Cloud Firestore](https://cloud.google.com/firestore) - 1GB 存储,每天 50,000 次读取、20,000 次写入、20,000 次删除
    * [Compute Engine](https://cloud.google.com/compute) - 1 台非抢占式 e2-micro,30GB HDD,5GB 快照存储(仅限某些区域),每月 1GB 从北美到所有区域目的地(不含中国澳大利亚)的网络流出流量
    * [Cloud Storage](https://cloud.google.com/storage) - 5GB,1GB 网络流出流量
    * [Cloud Shell](https://cloud.google.com/shell) - 基于网页的 Linux shell/主 IDE,带 5GB 持久存储。每周 60 小时上限
    * [Cloud Pub/Sub](https://cloud.google.com/pubsub) - 每月 10GB 消息
    * [Cloud Functions](https://cloud.google.com/functions) - 每月 200 万次调用(包含后台和 HTTP 调用)
    * [Cloud Run](https://cloud.google.com/run) - 每月 200 万个请求,360,000 GB-秒内存,180,000 vCPU-秒计算时间,每月 1GB 从北美出网的网络流出流量
    * [Google Kubernetes Engine](https://cloud.google.com/kubernetes-engine) - 一个可用区(zonal)集群免集群管理费。每个用户节点按标准 Compute Engine 定价计费
    * [BigQuery](https://cloud.google.com/bigquery) - 每月 1TB 查询量,每月 10GB 存储
    * [Cloud Build](https://cloud.google.com/build) - 每天 120 分钟构建时长
    * [Google Colab](https://colab.research.google.com/) - 免费的 Jupyter Notebooks 开发环境。
    * [Kaggle](https://www.kaggle.com/) - Jupyter Notebooks,提供 4 个 CPU 核心和 30GB 内存的计算环境,且无任何每周使用限制。通过电话号码验证后,可免费获得 1 块 Nvidia Tesla P100 GPU 或 2 块 Nvidia Tesla T4 GPU,使用限额为每周 30 GPU 小时。通过身份验证后,可获得 1 个 TPU v3-8(含 96 个 CPU 核心和 330GB 内存),使用限额为每周 20 小时,免费。更多详情见 [Technical Specifications](https://www.kaggle.com/docs/notebooks#technical-specifications)。
    * [ChromeRemoteDesktop](https://remotedesktop.google.com/) - 免费的远程桌面应用,设备数量几乎没有上限,由 Google 运营,因此需要 Google 账号。
    * [Google AI Studio](https://aistudio.google.com/) - 免费访问 Gemini 3.5 Flash、Gemini 3 Flash 和 Gemma 4 模型。Flash 免费层提供每分钟 5 次请求、每天 20 次请求,以及每分钟 25 万输入 token。Gemma 4 免费层提供每分钟 30 次请求、每天 14,400 次请求,但(仅)每分钟 1.6 万输入 token。
    * 完整详细列表 - https://cloud.google.com/free

  * [Amazon Web Services](https://aws.amazon.com)
    * [CloudFront](https://aws.amazon.com/cloudfront/) - 每月 1TB 流出流量、1000 万次 HTTP 请求,以及每月 200 万次 Function 调用
    * [CloudWatch](https://aws.amazon.com/cloudwatch/) - 10 个自定义指标和告警,100 万次 API 请求,5GB 日志数据摄取和 5GB 日志数据归档
    * [CodeBuild](https://aws.amazon.com/codebuild/) - 每月 100 分钟构建时长
    * [CodeCommit](https://aws.amazon.com/codecommit/) - 5 个活跃用户,每账号 5000 个仓库,每月 50GB 存储和每月 1 万次请求
    * [CodePipeline](https://aws.amazon.com/codepipeline/) - 每月 1 条活跃流水线
    * [DynamoDB](https://aws.amazon.com/dynamodb/) - 25GB NoSQL 数据库
    * [Lambda](https://aws.amazon.com/lambda/) - 每月 100 万次请求
    * [SNS](https://aws.amazon.com/sns/) - 每月 100 万次发布
    * [SES](https://aws.amazon.com/ses/) - 每月 3,000 条消息(6 个月)
    * [SQS](https://aws.amazon.com/sqs/) - 100 万次消息队列请求
    * 完整详细列表 - https://aws.amazon.com/free/

  * [Microsoft Azure](https://azure.microsoft.com)
    * [App Service](https://azure.microsoft.com/services/app-service/) - 10 个 Web、移动或 API 应用(每天 60 CPU 分钟)
    * [Functions](https://azure.microsoft.com/services/functions/) - 每月 100 万次请求
    * [DevTest Labs](https://azure.microsoft.com/services/devtest-lab/) - 快速、轻松、精简地搭建开发测试环境
    * [Active Directory](https://azure.microsoft.com/services/active-directory/) - 500,000 个对象
    * [Active Directory B2C](https://azure.microsoft.com/services/active-directory/external-identities/b2c/) - 每月 50,000 个注册用户
    * [Azure DevOps](https://azure.microsoft.com/services/devops/) - 5 个活跃用户,无限私有 Git 仓库
    * [Azure Pipelines](https://azure.microsoft.com/services/devops/pipelines/) - 1 个免费作业,每个作业限 60 分钟,Linux、macOS 和 Windows 每月共 1800 分钟
    * [Microsoft IoT Hub](https://azure.microsoft.com/services/iot-hub/) - 每天 8,000 条消息
    * [Load Balancer](https://azure.microsoft.com/services/load-balancer/) - 750 小时,15GB 数据处理和 5 条规则(12 个月)
    * [Notification Hubs](https://azure.microsoft.com/services/notification-hubs/) - 100 万次推送通知
    * [Bandwidth](https://azure.microsoft.com/pricing/details/bandwidth/) - 15GB 出站流量(12 个月)
    * [Cosmos DB](https://azure.microsoft.com/services/cosmos-db/) - 25GB 存储和 1000 RU 预配吞吐量
    * [Static Web Apps](https://azure.microsoft.com/pricing/details/app-service/static/) - 构建、部署并托管静态应用和 Serverless 函数,附带免费 SSL、认证/授权和自定义域名
    * [Storage](https://azure.microsoft.com/services/storage/) - 100GB LRS 事务(Azure Files),5GB Blob 存储,10GB LRS 归档存储,2x64GB SSD(12 个月)
    * [Cognitive Services](https://azure.microsoft.com/services/cognitive-services/) - AI/ML API(计算机视觉、翻译、人脸识别、机器人等),免费层包含有限次数的交易
    * [Cognitive Search](https://azure.microsoft.com/services/search/#features) - 基于 AI 的搜索与索引服务,10,000 个文档以内免费
    * [Azure Kubernetes Service](https://azure.microsoft.com/services/kubernetes-service/) - 托管 Kubernetes 服务,集群管理免费
    * [Event Grid](https://azure.microsoft.com/services/event-grid/) - 每月 10 万次操作
    * [Service Bus](https://azure.microsoft.com/products/service-bus/) - Standard 层基础单元 750 小时和 1300 万次操作(12 个月)
    * 完整详细列表 - https://azure.microsoft.com/free/

  * [Oracle Cloud](https://www.oracle.com/cloud/)
    * 计算
       - 2 台基于 AMD 的计算 VM,每台 1/8 OCPU 和 1GB 内存
       - 2 个基于 Arm 的 Ampere A1 核心和 12GB 内存,可作为一台 VM 或最多 2 台 VM 使用
       - 实例被[判定为空闲](https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier_topic-Always_Free_Resources.htm#compute__idleinstances)时将被回收
    * Block Volume - 2 个卷,共 200GB(用于计算)
    * Object Storage - 10GB
    * 负载均衡器 - 1 个实例,带宽 10 Mbps
    * 数据库 - 2 个数据库,每个 20GB
    * 监控 - 5 亿个摄取数据点,10 亿个检索数据点
    * 带宽 - 每月 10TB 流出流量,x64 VM 限速 50 Mbps,ARM VM 限速 500 Mbps * 核心数
    * 公网 IP - 虚拟机 2 个 IPv4,负载均衡器 1 个 IPv4
    * 通知 - 每月 100 万个投递选项,每月发送 1000 封邮件
    * 完整详细列表 - https://www.oracle.com/cloud/free/

  * [IBM Cloud](https://www.ibm.com/cloud/free/)
    * Cloudant database - 1GB 数据存储
    * Db2 database - 100MB 数据存储
    * API Connect - 每月 50,000 次 API 调用
    * Availability Monitoring - 每月 300 万个数据点
    * Log Analysis - 每日 500MB 日志
    * 完整详细列表 - https://www.ibm.com/cloud/free/

  * [Cloudflare](https://www.cloudflare.com/)
    * [Application Services](https://www.cloudflare.com/plans/) - 无限域名免费 DNS,DDoS 防护,带免费 SSL 的 CDN,防火墙规则和页面规则,WAF,机器人缓解,免费不限量的速率限制(每个域名 1 条规则),分析,邮件转发
    * [Zero Trust & SASE](https://www.cloudflare.com/plans/zero-trust-services/) - 最多 50 个用户,24 小时活动日志,3 个网络位置
    * [Cloudflare Tunnel](https://www.cloudflare.com/products/tunnel/) - 你可以使用 [Quick Tunnels](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/do-more-with-tunnels/trycloudflare/) 通过隧道将本地运行的 HTTP 端口暴露到 trycloudflare.com 上的随机子域名,无需账号。更多功能(TCP 隧道、负载均衡、VPN)包含在 [Zero Trust](https://www.cloudflare.com/products/zero-trust/) 免费计划中。
    * [Workers](https://developers.cloudflare.com/workers/) - 在 Cloudflare 全球网络上免费部署 Serverless 代码,每天 10 万次请求。
    * [Workers KV](https://developers.cloudflare.com/kv) - 每天 10 万次读取请求、每天 1000 次写入请求、每天 1000 次删除请求、每天 1000 次列表请求,1GB 存储数据
    * [R2](https://developers.cloudflare.com/r2/) - 每月 10GB,每月 100 万次 Class A 操作,每月 1000 万次 Class B 操作
    * [D1](https://developers.cloudflare.com/d1/) - 每天读取 500 万行,每天写入 10 万行,1GB 存储
    * [Pages](https://developers.cloudflare.com/pages/) - 在 Cloudflare 快速、安全的全球网络上开发和部署你的 Web 应用。每月 500 次构建,100 个自定义域名,集成 SSL,无限可访问席位,无限预览部署,并可通过 Cloudflare Workers 集成实现全栈能力。
    * [Queues](https://developers.cloudflare.com/queues/) - 每月 100 万次操作
    * [TURN](https://developers.cloudflare.com/calls/turn/) - 每月 1TB 免费(出站)流量。

  * [Zoho](https://www.zoho.com) - 从电子邮件服务商起步,如今提供一系列服务,其中部分有免费计划。有免费计划的服务列表:
    * [Catalyst by Zoho](https://catalyst.zoho.com) -  PaaS/全栈云平台,附带慷慨的[免费额度](https://catalyst.zoho.com/free-tier.html)
    * [Zoho Apptics](https://www.zoho.com/apptics/) - 统一且可操作的产品分析,用于监控性能、分析用户行为并收集移动、Web 和桌面应用的反馈,附带慷慨的永久免费计划。
    * [Email](https://zoho.com/mail) 5 个用户免费。每用户 5GB 和 25 MB 附件限制,一个域名。
    * [Zoho Assist](https://www.zoho.com/assist) - Zoho Assist 的永久免费计划包含 1 个并发远程支持许可证,以及 5 个无人值守计算机许可证,可无限期使用,专业和个人用途均可。
    * [Sprints](https://zoho.com/sprints) 5 个用户、5 个项目和 500MB 存储免费。
    * [Docs](https://zoho.com/docs) - 5 个用户免费,上传限制 1GB,存储 5GB。随附 Zoho 办公套件(Writer、Sheets 和 Show)。
    * [Projects](https://zoho.com/projects) - 3 个用户、2 个项目和 10 MB 附件限制免费。[Bugtracker](https://zoho.com/bugtracker) 适用相同计划。
    * [Connect](https://zoho.com/connect) - 团队协作工具,25 个用户免费,含三个群组、三个自定义应用、3 个 Boards、3 个 Manuals 和 10 个集成,以及频道、活动与论坛。
    * [Meeting](https://zoho.com/meeting) - 会议最多 3 名参会者,网络研讨会最多 10 名观众。
    * [Vault](https://zoho.com/vault) - 密码管理,个人用户可用。
    * [Showtime](https://zoho.com/showtime) - 另一款会议软件,用于最多 5 人参加的远程培训会议。
    * [Notebook](https://zoho.com/notebook) - Evernote 的免费替代品。
    * [Wiki](https://zoho.com/wiki) - 3 个用户免费,50 MB 存储,无限页面,zip 备份,RSS 与 Atom 订阅源,访问控制与可自定义 CSS。
    * [Subscriptions](https://zoho.com/subscriptions) - 周期性账单管理,20 个客户/订阅和 1 个用户免费,所有支付托管由 Zoho 完成。保留最近 40 条订阅指标
    * [Checkout](https://zoho.com/checkout) - 产品账单管理,含 3 个页面和最多 50 笔付款。
    * [Desk](https://zoho.com/desk) - 客户支持管理,含 3 个坐席、私有知识库和邮件工单。可与 [Assist](https://zoho.com/assist) 集成,支持 1 名远程技术员和 5 台无人值守计算机。
    * [Cliq](https://zoho.com/cliq) - 团队聊天软件,100GB 存储,无限用户,每频道 100 用户,支持 SSO。
    * [Campaigns](https://zoho.com/campaigns) - 邮件营销
    * [Forms](https://zoho.com/forms) - 表单创建器
    * [Sign](https://zoho.com/sign) - 无纸化签名
    * [Surveys](https://zoho.com/surveys) - 在线调查
     * [Bookings](https://zoho.com/bookings) - 预约日程管理

**[⬆️ Back to Top](#table-of-contents)**

## 云管理解决方案

  * [Brainboard](https://www.brainboard.co) - 协作式解决方案,可视化地端到端构建和管理云基础设施。
  * [Cloud 66](https://www.cloud66.com/) - 个人项目免费(包含 1 个部署服务器和 1 个静态站点),Cloud 66 为你提供在任何云上构建、部署和扩展应用所需的一切,免除"服务器杂务"的烦恼。
  * [Cloud Cost Analyzer](https://cca.dragonfractal.com/) - 以 92 项自动化检查扫描 AWS 和 Azure 的成本浪费,包括空闲 NAT 网关、gp2 卷和过度配置的实例。通过只读、开发者优先的 CLI 获取节省估算。免费层覆盖单个 AWS 账号每次扫描最多 5,000 个资源。付费层增加资源 ID 和精确的修复步骤。
  * [deployment.io](https://deployment.io) - Deployment.io 帮助开发者在 AWS 上自动化部署。在免费层,单个开发者可以部署无限的静态站点、Web 服务和环境。每月提供免费执行 10 个作业,预览和自动部署也包含在免费层中。
  * [Parsivex](https://www.parsivex.com) - Parsivex 扫描你的 AWS 账号,查找空闲 EC2、未挂载 EBS、超配 RDS、过期快照、NAT 网关过度使用等问题。免费层为单个 AWS 账号提供每月一次扫描,返回每月总浪费量及分类明细。付费计划可访问逐项发现和定时重扫。
  * [Pulumi](https://www.pulumi.com/) - 现代基础设施即代码平台,让你使用熟悉的编程语言和工具来构建、部署和管理云基础设施。
  * [scalr.com](https://scalr.com/) - Scalr 是一款 Terraform 自动化与协作(TACO)产品,用于改进 Terraform 管理的基础设施和配置的协作与自动化。完整支持 Terraform CLI、OPA 集成和分层配置模型。不收取 SSO 额外费用。包含所有功能。每月最多 50 次运行免费。

**[⬆️ Back to Top](#table-of-contents)**

## 源代码托管仓库

  * [Bitbucket](https://bitbucket.org/) - 最多 5 个用户的无限公开和私有 Git 仓库,带用于 CI/CD 的 Pipelines
  * [Codeberg](https://codeberg.org/) - 为免费和开源项目提供无限的公开和私有 Git 仓库(协作者数量不限)。由 [Forgejo](https://forgejo.org/) 驱动。通过 [Codeberg Pages](https://codeberg.page/) 提供静态网站托管。通过 [Codeberg's CI](https://docs.codeberg.org/ci/) 提供 CI/CD 托管。通过 [Codeberg Translate](https://translate.codeberg.org/) 提供翻译托管。还包括包与容器托管、项目管理和 Issue 跟踪
  * [framagit.org](https://framagit.org/) - Framagit 是基于 Gitlab 软件构建的 Framasoft 软件铸造厂,包含 CI、静态页面、项目页面和 Issue 跟踪。
  * [GitGud](https://gitgud.io) - 无限的私有和公开仓库。永久免费。由 GitLab 和 Sapphire 驱动。包括 CI/CD、静态托管、容器镜像仓库、项目管理和 Issue 跟踪。
  * [GitHub](https://github.com/) - 无限的公开仓库和无限的私有仓库(协作者不限)。包括 CI/CD、开发环境、静态托管、包与容器托管、项目管理和 AI Copilot
  * [gitlab.com](https://about.gitlab.com/) - 最多 5 名协作者的无限公开和私有 Git 仓库。包括 CI/CD、静态托管、容器镜像仓库、项目管理和 Issue 跟踪
  * [heptapod.net](https://foss.heptapod.net/) - Heptapod 是 GitLab 社区版的友好分支,提供对 Mercurial 的支持
  * [pijul.com](https://pijul.com/) - 无限免费的开源分布式版本控制系统。其特色在于建立在健全的补丁理论之上,易于学习、使用和分发。解决了 git/hg/svn/darcs 的许多问题。
  * [projectlocker.com](https://projectlocker.com) - 一个免费私有项目(Git 和 Subversion),50 MB 空间
  * [RocketGit](https://rocketgit.com) - 基于 Git 的仓库托管。无限的公开和私有仓库。
  * [savannah.gnu.org](https://savannah.gnu.org/) - 作为自由软件项目的协作式软件开发管理系统(用于 GNU 项目)
  * [savannah.nongnu.org](https://savannah.nongnu.org/) - 作为自由软件项目的协作式软件开发管理系统(用于非 GNU 项目)
  * [Upstream](https://upstream.codes/) - 每秒超过 10,000 次 push,最快的 Git 托管服务。100 个免费仓库,公开或私有均可,支持 LFS、合并检查、语义代码搜索和 AI

**[⬆️ Back to Top](#table-of-contents)**

## API 数据与机器学习

  * [Abstract API](https://www.abstractapi.com) - 适用于多种场景的 API 套件,包括 IP 地理位置查询、电话号码验证和邮箱验证。
  * [AlphaAI](https://alphai.io/developers) - 金融新闻 API 和 MCP 服务器。每篇文章都会获得按股票代码的影响分析、分类以及 1-10 的相关性评分,SEC Form 4 内部人交易申报会被转化为带评分的事件。免费层在 REST 和 MCP 上均为每分钟 20 次请求、每天 100 次请求,无需信用卡。
  * [AnyHook](https://anyhook.net) - 入站 Webhook 中继:将 Stripe、GitHub 或 LINE 机器人的 webhook 指向它,它会在投递到你的处理程序前先存储每个事件,在你的端点宕机时自动重试,并保留可重放的日志。可通过 API 创建端点而无需注册账户。免费方案包含每月 3,000 个事件、1 个应用、3 次重试和 3 天数据保留,无需信用卡。
  * [Apify](https://www.apify.com/) - 网页抓取与自动化平台,可为任意网站创建 API 并提取数据。提供现成的爬虫、集成代理和定制解决方案。免费方案每月赠送 5 美元平台积分。
  * [APITemplate.io](https://apitemplate.io) - 通过简单的 API 或 Zapier、Airtable 等自动化工具自动生成图片和 PDF 文档,无需 CSS/HTML。免费方案包含每月 50 张图片和三个模板。
  * [APIVerve](https://apiverve.com) - 即时访问 430 多个 API,以质量、一致性和可靠性为核心构建。免费方案包含每月 200 积分,无需信用卡。
  * [App AI Gateway](https://appaigateway.com/) - 从 iOS 应用调用 AI 服务商的网关/代理,无需在应用中内置服务商密钥或自建后端。仅通过 App Attest 允许来自你真实应用的请求,并按用户和应用设置速率限制与预算。免费方案包含每月 1,000 次请求,无需信用卡。
  * [AssetFeed](https://assetfeed.com/models) - 提供 AI 文本检测、OCR、文本嵌入、重排序和金融新闻分类模型。免费方案包含 100 积分,浏览器中的 AI 模型部分请求免费。
  * [Beeceptor](https://beeceptor.com) - 无代码云端平台,用于模拟和调试多协议 API(REST、SOAP、gRPC 和 GraphQL),提供带规则逻辑的即时服务器、CRUD 与有状态模拟、代理转发和 CORS 管理,加速集成与测试。免费方案包含每天 50 次请求,并提供公开面板/端点,任何拥有面板 URL 的人都可以查看提交的请求和响应。
  * [Beliq](https://beliq.eu) - 面向电子发票的欧洲 REST API 平台,支持生成、验证和投递电子发票。免费方案包含每月 20 份正式文档,外加每月 400 份沙箱文档(无需信用卡)。
  * [BigDataCloud](https://www.bigdatacloud.com/) - 为现代 Web 提供快速、准确且免费(不限量或每月 10K-50K 次)的 API,如 IP 地理位置、反向地理编码、网络洞察、邮箱与电话验证、客户端信息等。
  * [Brave Search API](https://brave.com/search/api/) - 独立的网页、新闻、图片、视频搜索以及 AI/LLM 上下文 API,适用于 RAG 流水线和 AI 智能体。免费层包含每月 5 美元积分(需信用卡验证)。
  * [Browse AI](https://www.browse.ai) - 在网页上提取和监控数据,每月免费 1k 积分,相当于 1k 次并发请求。
  * [Calendarific](https://calendarific.com) - 企业级公共假日 API 服务,覆盖 200 多个国家。免费方案包含每月 500 次调用。
  * [Canopy](https://www.canopyapi.co/) - 用于 Amazon.com 商品、搜索和分类数据的 GraphQL API。免费方案包含每月 100 次调用。
  * [CarAPI.dev](https://carapi.dev) - 全面的汽车数据 API,支持 VIN 解码、被盗车辆查询、车辆估值、检测数据等。免费层在全部 9 个端点上共包含每月 100 次请求。
  * [CatchDoms](https://catchdoms.com) - 聚合来自 16 个交易市场的过期和即将释放域名列表,并提供 SEO 增强信息(反链、Trust Flow、Wayback 历史)和质量评分。免费方案:10 个可解锁列表、5 个收藏、3 个保存的搜索。注册后含 7 天 Pro 试用,包括完整的 REST API 和 MCP 服务器访问。
  * [Cloudmersive](https://cloudmersive.com/) - 实用 API 平台,可完整访问庞大的 API 库,包括文档转换、病毒扫描等,每月 600 次调用,仅限北美可用区,文件大小上限 2.5MB。
  * [CometML](https://www.comet.com/site/) - MLOps 平台,用于实验跟踪、模型生产管理、模型注册表和完整数据血缘,覆盖从训练到生产的整个工作流。个人和学术用户免费。
  * [Commerce Layer](https://commercelayer.io) - 可组合商务 API,可从任意前端构建、下单和管理订单。开发者方案每月允许 100 个订单,并免费支持最多 1,000 个 SKU。
  * [Composio](https://composio.dev/) - 面向 AI 智能体和 LLM 的集成平台,可跨智能体互联网集成 200 多种工具。
  * [Context.dev](https://www.context.dev/) - 网页抓取 API,每月 1,000 个 API 积分(1,000 次标准抓取),外加 10,000 次一次性 Logo Link 请求,无需信用卡。
  * [Conversion Tools](https://conversiontools.io/) - 在线文件转换器,支持文档、图片、视频、音频和电子书。提供 REST API,以及 Node.js、PHP、Python 的库。支持最大 50GB 文件(付费方案)。免费层受文件大小(20MB)和转换次数(每天 30 次、每月 300 次)限制。
  * [cors.dev](https://cors.dev/) - 用于在前端代码中调用第三方 API 的 CORS 代理:在任意 HTTPS URL 前加上 `https://proxy.cors.dev/` 即可。GET 和 HEAD 请求无需注册或 API 密钥即可免费使用,每 IP 每分钟 600 次请求,响应最大 1 MiB,无月度配额。
  * [Country-State-City Microservice API](https://country-state-city.rebuscando.info/) - 提供国家、地区、省份、城市、邮编等丰富信息的 API 与微服务。免费层包含每天最多 100 次请求。
  * [Coupler](https://www.coupler.io/) - 在各应用之间同步数据的数据集成工具。可创建实时面板和报表,转换和处理数值,收集并备份洞察。免费方案限制为一个用户、一个数据连接、一个数据源和一个数据目标,且需手动刷新数据。
  * [CraftMyPDF](https://craftmypdf.com) - 通过拖放编辑器和简单 API,从可复用模板自动生成 PDF 文档。免费方案包含每月 100 份 PDF 和三个模板。
  * [Crystal Ball Markets rates API](https://crystalballmarkets.com/markets/rates-api) - 以 JSON 提供按国家划分的汇率、实时市场报价和黄金价格。免费、无需注册,每分钟最多 60 次请求。仅需在页面可见位置放置致谢链接。
  * [Cube](https://cube.dev/) - Cube 帮助数据工程师和应用开发者从现代数据存储中访问数据,将其组织为一致的定义,并交付给每个应用。使用 Cube 最快的方式是 Cube Cloud,其免费层限制为每天 1,000 次查询。
  * [CurlHub](https://curlhub.io) - 用于检查和调试 API 调用的代理服务。免费方案包含每月 10,000 次请求。
  * [CurrencyBeacon](https://currencybeacon.com/) - 面向金融科技应用的实时货币数据 API。免费方案包含每月 5,000 次调用。
  * [CustomJS](https://www.customjs.space) - HTML 转 PDF 或 PDF 转 PNG/文本,以及 PDF 合并/提取 API。免费层每月 600 次调用。
  * [Data Fetcher](https://datafetcher.com) - 无代码将 Airtable 连接到任意应用或 API。类 Postman 界面,可在 Airtable 中运行 API 请求,内置与数十个应用的集成。免费方案包含每月 100 次运行。
  * [Dataimporter.io](https://www.dataimporter.io) - 用于连接、清洗并将数据导入 Salesforce 的工具。免费方案包含每月最多 20,000 条记录。
  * [Datalore](https://datalore.jetbrains.com) - JetBrains 出品的 Python 笔记本。每月包含 10GB 存储和 120 小时运行时间。
  * [DB Designer](https://www.dbdesigner.net/) - 云端数据库架构设计与建模工具,免费入门方案含 2 个数据库模型,每个模型 10 张表。
  * [DB-IP](https://db-ip.com/api/free) - 免费 IP 地理位置 API,每个 IP 每天 1k 次请求。基于 CC-BY 4.0 许可的 lite 数据库同样免费。
  * [DeepAR](https://developer.deepar.ai) - 使用一个 SDK 即可在任意平台实现增强现实人脸滤镜。免费方案提供最多 10 个月活跃用户 (MAU),并可追踪最多 4 张人脸。
  * [Deepnote](https://deepnote.com) - 新一代数据科学笔记本,兼容 Jupyter,支持实时协作和云端运行。免费层包含无限个人项目、无限的 5GB 内存 2vCPU 基础机器,以及最多 3 名编辑者的团队。
  * [Disease.sh](https://disease.sh/) - 提供准确数据的免费 API,用于构建 Covid-19 相关的实用应用。
  * [DocSpring](https://docspring.com) - 填写 PDF 表单、生成 PDF 和 Word 文档并收集电子签名。免费开发者方案包含无限测试 PDF 和每月 10 份已填写 PDF,最多 10 个模板、2 个用户和 2 个集成。无需信用卡,没有时间限制。
  * [Doczilla](https://www.doczilla.app/) - SaaS API,可直接从 HTML/CSS/JS 代码生成截图或 PDF。免费方案允许每月生成 250 份文档。
  * [Doppio](https://doppio.sh/) - 使用顶级渲染技术生成并私密存储 PDF 与截图的托管 API。免费方案允许每月 400 份 PDF 和截图。
  * [Doqlo](https://doqlo.com/) - 通过 Web 应用或公共 API,使用 CSV 批量填写 PDF 表单并执行邮件合并。免费方案包含每月 100 份输出 PDF。
  * [Dynamic Document API](https://dynamicdocumentapi.com/) - 将数据转换为像素级精准的 PDF 和图片。免费方案包含每月 50 次渲染,并可访问模板库或你自己的 2 个模板。
  * [DynamicDocs](https://advicement.io) - 基于 LaTeX 模板的 JSON 转 PDF API,用于生成 PDF 文档。免费方案允许每月 50 次 API 调用并访问模板库。
  * [Earnings Feed](https://earningsfeed.com/api) - 实时 SEC 申报、内部人交易和机构持仓 API。免费层包含每分钟 15 次请求。
  * [Estuary](https://estuary.dev/) - 面向 CDC、流式和批量数据集成的实时数据集成平台,拥有 200 多个托管连接器。免费方案包含每月 10GB 数据移动和最多 2 个连接器实例,没有时间限制,无需信用卡。
  * [Export SDK](https://exportsdk.com) - PDF 生成 API,带拖放式模板编辑器,提供 SDK 和无代码集成。免费方案包含每月 250 页、无限用户和三个模板。
  * [Financial Data](https://financialdata.net/) - 股票市场和金融数据 API。免费方案允许每天 300 次请求。
  * [finlight](https://finlight.me) - 实时金融新闻 API,具备实体解析(股票代码、ISIN)和情感标注,支持 REST、WebSocket、webhook 和 MCP 服务器。免费层:REST 和 MCP 每月各 5,000 次请求,文章延迟 12 小时,无需信用卡。
  * [Firecrawl](https://www.firecrawl.dev/) - 抓取网站并将其转换为干净的、LLM 就绪的 Markdown 或结构化数据的 API,可处理 JavaScript 渲染、代理和速率限制。免费方案包含每月 1,000 积分,无需信用卡。
  * [flaky](https://flakyapi.dev) - 一个模拟 API,你可以粘贴 JSON 并模拟 API 问题,如延迟、错误、失败请求和畸形响应。无密钥每天 1,000 次请求,使用免费密钥则每天 10,000 次请求。没有付费层级。
  * [Formfeed](https://formfeed.dev) - 从 JSON 生成 PDF 和图片的 API,可通过简单 API 或 Zapier、Make 等自动化工具使用。免费方案包含每月 100 次免费 PDF 转换。
  * [FraudLabs Pro](https://www.fraudlabspro.com) - 筛查订单交易中的信用卡支付欺诈。该 REST API 会根据订单输入参数检测所有可能的欺诈特征。Free Micro 方案每月 500 笔交易。
  * [FreeIPAPI](https://freeipapi.com) - 面向商业和非商业用户的免费、快速、可靠的 IP 地理位置 API,提供 JSON 格式。
  * [Geolocated.io](https://geolocated.io) - 跨多大洲服务器的 IP 地理位置 API,免费方案提供每天 2,000 次请求。
  * [Hex](https://hex.tech/) - 面向笔记本、数据应用和知识库的协作数据平台。免费社区层最多 5 个项目。
  * [Hook0](https://www.hook0.com/) - Hook0 是一个开源的 Webhooks 即服务 (WaaS),让在线产品轻松提供 webhook 功能。免费每天派发最多 100 个事件,并保留 7 天历史。
  * [Hoppscotch](https://hoppscotch.io) - 免费、快速、美观的 API 请求构建器。
  * [HS Ping](https://hsping.com) - 多国别 HS(协调制度)和 HTS(协调关税制度)编码查询 API,免费方案提供每天 100 次查询。
  * [huggingface.co](https://huggingface.co) - 为 Pytorch、TensorFlow 和 JAX 构建、训练和部署 NLP 模型。免费额度为每月 30k 输入字符。
  * [Insomnia](https://insomnia.rest) - 用于设计和测试 API 的开源 API 客户端,支持 REST 和 GraphQL。
  * [Inngest](https://www.inngest.com) - 面向 TypeScript、Python 和 Go 的持久执行与事件驱动工作流。Hobby 方案免费,包含每月 50k 次执行、5 个并发步骤、500k 次事件摄取,无需信用卡。
  * [Invantive Cloud](https://cloud.invantive.com/) - 使用 Invantive SQL 或 OData4(通常是 Power BI 或 Power Query)访问 Exact Online、Twinfield、ActiveCampaign 或 Visma 等 70 多个(云)平台。包含数据复制与交换。面向开发者和实施顾问的免费方案。特定平台免费,但数据量有限制。
  * [IP Geolocation API by ipwho.org](https://ipwho.org/) - 每天 2,000 次免费请求。快速、企业级的 API,非企业级价格。深受开发者、企业、政府和教育客户信赖。服务器分布在 12 个以上区域。
  * [IP Geolocation API](https://www.abstractapi.com/ip-geolocation-api) - 来自 Abstract 的 IP 地理位置 API - 允许 1,000 次免费请求。
  * [IPGeolocation.io](https://ipgeolocation.io/) - IP 地理位置 API - 免费开发者方案包含每天 1,000 个 API 积分,允许生产和商业用途。
  * [ip-api](https://ip-api.com) - IP 地理位置 API,非商业用途免费,无需 API 密钥,免费方案同一 IP 每分钟限制 45 次请求。
  * [IP.City](https://ip.city) - 每天 100 次免费 IP 地理位置请求。
  * [IP2Location.io](https://www.ip2location.io/) - 免费增值、快速、可靠的 IP 地理位置 API。获取城市、坐标、ISP、ASN、AS 数据等。免费方案包含每月 50k 积分。IP2Location.io 还提供每月 500 次免费的 WHOIS 和托管域名查询,可查看域名注册详情并查找托管在特定 IP 上的域名。升级到付费方案可获得更多功能。
  * [Proxmint GeoIP](https://proxmint.com/tools/ip-lookup) — 免费的 IP → 国家/城市/ASN JSON API,无需密钥,开放 CORS,基于 MaxMind GeoLite2。
  * [ip2geo.dev](https://ip2geo.dev) - IP 地理位置 API,将 IP 地址转换为包含城市、国家、时区、ASN 和货币的位置数据。免费方案包含每月 1,000 次请求。
  * [IP99](https://ip99.com/) - 带被动 DNS 和证书透明度的 IP 风险与地理位置 API。无密钥免费:每天 500 次 IP 查询;每天 10 次域名/证书试用查询。
  * [ipaddress.sh](https://ipaddress.sh) - 以不同[格式](https://about.ipaddress.sh/)获取公网 IP 地址的简单服务。
  * [ipapi.is](https://ipapi.is/) - 由开发者为开发者打造的可靠 IP 地址 API,拥有业界最佳的托管检测能力。免费方案提供 1000 次无需注册的查询。
  * [ipapi](https://ipapi.co/) - 由 Kloudend, Inc 提供的 IP 地址定位 API - 基于 AWS 构建的可靠地理位置 API,受财富 500 强企业信赖。免费层无需注册即可每月 30k 次查询(每天 1k 次)。
  * [ipbase.com](https://ipbase.com) - IP 地理位置 API - 永久免费方案,每月 150 次请求。
  * [IPDatum](https://www.ipdatum.com) - IPv4/IPv6 地理位置、ASN 以及基于 12 个信号的 VPN/代理/Tor/云/anycast 分类 API,带置信半径。免费层不注册每天 1,000 次请求,或使用免费 API 密钥每天 50,000 次请求(批量最多 100 个 IP)。
  * [IPinfo](https://ipinfo.io/) - 快速、准确且免费(每月最多 50k 次)的 IP 地址数据 API。提供涵盖地理位置、公司、运营商、IP 段、域名、滥用联系信息等的 API。所有付费 API 均可免费试用。
  * [IPLocate](https://www.iplocate.io) - IP 地理位置 API,免费每天最多 1,000 次请求。包含代理/VPN/托管检测、ASN 数据、IP 到公司等。IPLocate 还提供免费下载 IP 到国家和 IP 到 ASN 数据库,支持 CSV 或兼容 GeoIP 的 MMDB 格式。
  * [IPTrace](https://iptrace.io) - 极其简单的 API,为你的业务提供可靠且实用的 IP 地理位置数据,每月 50,000 次免费查询。
  * [JSON IP](https://getjsonip.com) - 返回发起请求客户端的公网 IP 地址。免费层无需注册。支持 CORS,可通过客户端 JS 直接从浏览器请求数据。适用于监控客户端和服务器 IP 变化的服务。请求次数无限。
  * [JSON to Table](https://jsontotable.org) - 将 JSON 转换为交互式表格,以便快速在线查看、编辑和分享。
  * [JSON2Video](https://json2video.com) - 视频编辑 API,以编程方式或无代码自动化视频营销和社交媒体视频制作。
  * [JSONing](https://jsoning.com/api/) - 从 JSON 对象创建模拟 REST API,并可自定义 HTTP 状态码、请求头和响应体。
  * [Jsonpage](https://jsonpage.com/en/) - 面向法国及其他 13 个国家的公司数据 API(SIREN、SIRET、VAT 查验)。免费方案:每天 1,000 次请求,无需信用卡。
  * [Kardinal](https://kardinal.ai/) - 面向配送和外勤车队的路径优化 API:支持时间窗、车辆容量及其他现实约束的多车辆路径规划,AI 智能体也可直接使用。免费层包含永不过期的 1,000 个途经点,无需信用卡。
  * [Labelixa](https://labelixa.com) - Zebra ZPL 标签渲染与验证 API 及浏览器查看器。免费层包含匿名渲染配额和无水印条码生成,无需信用卡。
  * [LayerCall](https://www.layercall.com) - 一次调用即可对 IP、邮箱、电话、域名或设备进行欺诈与信任评分,并为 AI 智能体提供授权和 Web Bot Auth 验证。每月 1,000 次查询免费,无需信用卡。
  * [LoginLlama](https://loginllama.app) - 登录安全 API,用于检测欺诈和可疑登录并通知你的客户。每月 1,000 次登录免费。
  * [Market Data API](https://www.marketdata.app) - 提供股票、期权、共同基金等的实时和历史金融数据。永久免费 API 层允许每天 100 次 API 请求,不收取费用。
  * [Maxim AI](https://getmaxim.ai/) - 模拟、评估和观测你的 AI 智能体。Maxim 是端到端的评估与可观测性平台,帮助团队可靠地交付 AI 智能体并快 5 倍以上。独立开发者和小型团队(3 个席位)永久免费。
  * [microlink.io](https://microlink.io/) - 将任意网站转化为数据,提供元标签规范化、精美链接预览、抓取能力或截图即服务。每天 50 次请求,天天免费。
  * [Mintlify](https://mintlify.com) - API 文档的现代标准。美观易维护的 UI 组件、应用内搜索和交互式演练场。单个编辑者免费。
  * [MockAPI](https://www.mockapi.io/) - MockAPI 是一个简单的工具,让你快速模拟 API、生成自定义数据,并通过 RESTful 接口执行操作。MockAPI 定位为原型设计/测试/学习工具。免费一个项目/每个项目 2 个资源。
  * [Mockerito](https://mockerito.com/) - 免费模拟 REST API 服务,覆盖 9 个领域(电商、金融、医疗、教育、招聘、社交媒体、股票市场、天气和航空)的真实数据。无需强制注册、无需 API 密钥、请求无限。非常适合前端原型设计、API 测试以及 Web 开发的教学与学习。
  * [Mockfly](https://www.mockfly.dev/) - Mockfly 是备受信赖的 API 模拟与特性开关管理开发工具。通过直观界面快速生成并控制模拟 API。免费层提供每天 500 次请求。
  * [Mocko.dev](https://mocko.dev/) - 代理你的 API,选择要在云端模拟的端点并免费检查流量。加速你的开发和集成测试。
  * [Multi-Exit IP Address Checker](https://ip.alstra.ca/) - 免费简单的工具,在多个节点上检查你的出口 IP 地址,了解你的 IP 在不同全球区域和服务眼中呈现为何。适用于测试 Control D 等基于规则的 DNS 分流工具。
  * [NASdisks Drive Data API](https://www.nasdisks.com/data/) - 免费、无需密钥、支持 CORS 的 API,提供 NAS 机械硬盘/固态硬盘规格、按型号的 CMR/SMR 分类,以及基于 Backblaze Drive Stats 得出的年化故障率。返回 JSON 或 CSV,CC BY 4.0,无需注册。
  * [Network Data Labs](https://www.networkdatalabs.com) - 带精度半径与置信等级的 IP 地理位置 API,提供 ASN 以及 Tor、已知 VPN、隐私中继和托管信号。免费方案包含每天 1,000 次请求。
  * [News API](https://newsapi.org) - 用代码在网上搜索新闻并获取 JSON 结果。开发者每天可免费查询 100 次。文章有 24 小时延迟。
  * [nosocial Embed API](https://nosocial.eu/api-docs) - 面向开发者的免费 API,可在网站上嵌入来自 X、Instagram、TikTok、YouTube、Bluesky、Threads、Facebook、Telegram、Reddit 和 LinkedIn 的公开帖子。以 JSON 返回嵌入 HTML 及所需脚本。无需 API 密钥,无请求限制。
  * [OCR.Space](https://ocr.space/) - OCR API,解析图片和 PDF 文件并以 JSON 格式返回文本结果。每月 25,000 次请求免费,文件大小限制 1MB。
  * [Onyxcine PDF API](https://onyxcine.com/pdf) - 从 HTML、Markdown、URL 或 JSON 模板生成 PDF、截图和 OG 卡片。免费层包含每月 50 次渲染并支持 2 倍结转,无需信用卡。
  * [OpenAPI3 Designer](https://openapidesigner.com/) - 免费可视化创建 Open API 3 定义。
  * [OpenFingerprint](https://openfingerprint.com) - 开源浏览器指纹与注册滥用检测,包含服务端。可自行托管或使用托管 API。每月 500 个独立访客免费。
  * [Orshot](https://orshot.com) - 通过 API、n8n、Zapier 和 AI 智能体从模板自动化生成视频、PDF 和图片。在可视化编辑器中设计模板(或从 Canva 或 Figma 导入),然后从数据源自动化批量生成。免费方案每月包含 100 个渲染积分。
  * [ogcut](https://ogcut.rjdp.space) - 从 URL 生成截图和 Open Graph 图片。每月 100 次渲染免费,缓存的重复请求不计数。
  * [Parseur](https://parseur.com) -  每月 20 页免费:从 PDF 和邮件中提取数据。AI 驱动,完整的 API 访问。
  * [PDF-API.io](https://pdf-api.io) - PDF 自动化 API,可视化模板编辑器或 HTML 转 PDF,动态数据集成,并通过 API 渲染 PDF。免费方案含一个模板,每月 100 份 PDF。
  * [PDFBolt](https://pdfbolt.com) - 面向开发者的 PDF 生成 API,以隐私为设计理念。提供 Stripe 风格的文档,每月包含 500 次免费 PDF 转换。
  * [Pexafy](https://docs.pexafy.com) - 跨 9 个免费图片源(Unsplash、Pexels、Pixabay、Kaboompics 等)的语义图片搜索 API,900 多万张照片统一在一个 JSON 架构下,无需逐个源集成。支持自然语言查询、以图搜图,以及颜色、方向和许可的过滤。读取端点开放 CORS,可直接在浏览器中运行。免费方案包含每月 5,000 次 API 请求和 1 个密钥,无需应用审核。
  * [Pixela](https://pixe.la/) - 免费的日流数据库服务,所有操作均通过 API 完成,还支持热力图和折线图可视化。
  * [PlanVortex](https://planvortex.com) - 发布 API:在你所有社交网络(Instagram、Facebook、TikTok、YouTube、LinkedIn 等)发帖、排期、查看评论或私信。包含 API、webhook 以及面向 AI 智能体的 MCP,还有 ChatGPT 插件。2 个连接账户永久免费,无限帖子和用户及 API 访问,无需信用卡。 
  * [PolyDoc](https://polydoc.tech) - 用于 HTML 转 PDF 和截图生成的 REST API,支持模板、PDF/A 和 PDF/UA 输出、注重隐私等特性。免费方案包含每月 150 次转换。
  * [Posthook](https://posthook.io) - 计划 webhook 在未来时间触发,具备自动重试、投递跟踪和失败告警。免费方案包含每月 1,000 个 webhook。
  * [Postman](https://postman.com) - 使用 Postman(一个 API 开发协作平台)简化工作流并更快地创建更好的 API。Postman 应用永久免费使用,Postman 云端功能在特定限制内同样永久免费。
  * [PrefectCloud](https://www.prefect.io/cloud/) - 数据流自动化的完整平台。免费方案包含每月 5 个已部署工作流和 500 分钟无服务器计算积分。
  * [Preset Cloud](https://preset.io/) - 托管的 Apache Superset 服务。5 人及以下团队永久免费,提供无限仪表板和图表、无代码图表构建器和协作 SQL 编辑器。
  * [Publora](https://publora.com) - 发布 API:通过一次 HTTPS 调用或 AI 智能体经 MCP 向 10 个社交网络发帖或排期。永久免费:每月 15 个帖子、3 个连接账户,除 X 外的所有网络。
  * [Reducto](https://reducto.ai) - 将任意非结构化文档(PDF、XLSX、JPG、PPTX 等)转换为结构化 JSON 数据。解析、提取数据并编辑 PDF 表单。免费层含 15k 免费积分并按量付费。
  * [Rendi](https://rendi.dev) - FFmpeg API - FFmpeg 的 REST API,在线运行 FFmpeg 而无需处理基础设施。免费层含每月处理配额,可用 4 个 vCPU。
  * [Revecto](https://revecto.dev) - HTML 转 PDF API,包含每月 500 份 PDF 和 2 个模板。
  * [Rizamo](https://rizamo.com) - 社交媒体发布 API:通过 REST、webhook 或面向 AI 智能体的 MCP 服务器,向 Instagram、Facebook、TikTok、Threads、YouTube 等排期并发布内容,附带评论收件箱和数据分析。2 个连接账户永久免费,无限帖子,所有功能均包含,无需信用卡。
  * [ROIC.ai](https://www.roic.ai/) - 金融数据 API:为 68k+ 家公司提供利润表、资产负债表、现金流量表和财报电话会议记录(含音频和幻灯片)。免费层:每分钟 5 次请求,2 年历史数据,无需信用卡。
  * [Simplescraper](https://simplescraper.io) - 每次操作后触发你的 webhook。免费方案包含 100 个云端抓取积分。
  * [Geekflare API](https://geekflare.com/api/) - Geekflare API 让你将网站抓取为 Markdown、截取屏幕快照、执行 TLS 扫描和 DNS 查询、测试加载时间等。免费方案提供每月 500 个 API 积分(例如 500 次 DNS 查询、250 次网页抓取或 100 次截图)。参见[积分对照表](https://docs.geekflare.com/api/api-credit-mapping)。
  * [SmartParse](https://smartparse.io) - SmartParse 是数据迁移和 CSV 转 API 平台,提供省时省钱开发者工具。免费层包含每月 300 个处理单元、浏览器上传、数据隔离、熔断器和任务告警。
  * [Sofodata](https://www.sofodata.com/) - 从 CSV 文件创建安全的 RESTful API。上传 CSV 文件即可立即通过其 API 访问数据,加快应用开发。免费方案包含 2 个 API 和每月 2,500 次 API 调用,无需信用卡。
  * [Svix](https://www.svix.com/) - Webhooks 即服务。每月最多 50,000 条消息免费发送。
  * [Tavily AI](https://tavily.com/) - 用于在线搜索、快速洞察和全面研究的 API,具备整理研究结果的能力。免费层每月 1000 次请求,无需信用卡。
  * [TemplateFox](https://templatefox.com) - PDF 生成 API,带可视化模板编辑器、动态数据合并以及 7 种语言的 SDK。免费方案包含每月 60 份 PDF 和 3 个模板。
  * [The IP API](https://theipapi.com/) - IP 地理位置 API,每天 1000 次免费请求。提供 IP 地址的位置信息,包括国家、城市、地区等。
  * [TimeLogic API](https://timelogicapi.com) - 世界时间与时区 API,响应带加密签名的 JSON,可验证时间未被篡改。按时区、IP 地址或坐标获取当前时间、在时区之间转换、检查夏令时变化并进行工作日日期运算。为曾使用 worldtimeapi.org 的应用提供 WorldTimeAPI 兼容端点。免费方案在所有端点上包含每月 10,000 次请求。
  * [timezone.io](https://www.timezone.io/docs/worldtimeapi) - 为任意时区或 IP 地址提供当前时间、UTC 偏移和夏令时,与已停服的 WorldTimeAPI 兼容(客户端只需更换主机)。免费,无需 API 密钥或注册,每 IP 每分钟 60 次请求,支持 HTTPS 或纯 HTTP。
  * [TinyMCE](https://www.tiny.cloud) - 富文本编辑 API。核心功能不限用量免费。
  * [Tomorrow.io Weather API](https://www.tomorrow.io/weather-api/) - 提供天气 API 的免费方案。以全球覆盖、历史数据和天气监控解决方案提供准确、最新的天气预报。
  * [TradingCalendars](https://tradingcalendars.com) - 提供市场假日 API 的免费方案(每天 10 次 API 调用,无需信用卡)。面向金融科技和市场基础设施的外汇、银行、支付系统和交易所日历 —— 还可通过一个 API 查询每个交易所实时开盘、半天休市或闭市状态。
  * [Treblle](https://www.treblle.com) - Treblle 帮助团队构建、交付和治理 API,具备高级 API 日志聚合、可观测性、文档和调试能力。所有功能均可免费使用,但免费层每月请求上限为 250k 次。
  * [Trophy](https://trophy.so) - Trophy 是面向消费级应用的游戏化层。使用现成的 API 和开源 UI 组件,快速上线成就、连击、积分、排行榜等功能。每月活跃用户最多 1,000 人免费。
  * [UniRateAPI](https://unirateapi.com) - 为 590 多种货币和加密货币提供实时汇率。免费方案 API 调用不限量,非常适合开发者和金融应用。
  * [URLpipe](https://urlpipe.dev) - 在页面 JavaScript 执行完毕后读取任意页面:Markdown、截图、元数据、控制台错误和 Lighthouse 审计。每月 1000 积分免费。
  * [vatcheckapi.com](https://vatcheckapi.com) - 简单免费的 VAT 号码验证 API。每月 150 次免费验证。
  * [vatnode](https://vatnode.dev) - EU VAT 号码验证 REST API,支持 VIES 和各国税务登记系统回退,返回官方 VIES 咨询编号以便审计留痕。免费层每月 100 次验证,无需信用卡。
  * [VPNDetection](https://vpndetection.io) - 针对任意 IP 地址的 VPN、代理和托管检测 API。免费方案返回 VPN、Tor 和中继标记、国家和 ASN,无需 API 密钥、注册或月度上限。
  * [WeatherXu](https://weatherxu.com/) - 通过 API 提供全球天气数据,包括当前状况、逐小时和逐日预报以及天气预警。集成 AI 模型和 ML 系统,分析和组合多个天气模型以提升预报准确度。免费层包含每月 10,000 次 API 调用。
  * [Webhooker](https://webhooker.eu/) - 托管于德国的 Webhook 网关,提供签名验证、重试、死信队列和重放。免费方案:每月 10,000 个事件。
  * [WebScraping.AI](https://webscraping.ai) - 简单的网页抓取 API,内置解析、Chrome 渲染和代理。每月两千次免费 API 调用。
  * [What Is My IP](https://whatismyip.help) - 一个免费服务,通过 API 检查你的公网 IPv4 和 IPv6 地址及相关请求数据,为自动化、脚本和网络排障提供多种输出格式。
  * [What The Diff](https://whatthediff.ai) - AI 驱动的代码评审助手。免费方案每月限额 25,000 token(约 10 个 PR)。
  * [Worklittle](https://docs.worklittle.com) - 覆盖 750 万+ 空缺职位的职位 API 和 MCP 服务器:搜索、职位详情、公司搜索、薪资均值和市场统计。免费使用,无需信用卡。个人密钥每月免费获得 1,000 条搜索结果、10,000 次职位详情调用和 100 次统计调用。
  * [XFlux](https://www.xfluxapi.com) - X/Twitter 读取 REST API(资料、搜索、时间线)及账户监控。免费层:每月 1,000 次 API 调用、1 个监控器、即时 API 密钥。付费方案从每月 19 美元起提供 HTTP webhook。
  * [wolfram.com](https://wolfram.com/language/) - 云端内置基于知识的算法。
  * [wrapapi.com](https://wrapapi.com/) - 将任意网站变成带参数的 API。每月 30k 次 API 调用。
  * [Zipcodebase](https://zipcodebase.com) - 免费邮编 API,可访问全球邮政编码数据。每月 5,000 次免费请求。
  * [Zuplo](https://zuplo.com/) - 免费 API 管理平台,用于设计、构建并将 API 部署到边缘。几分钟内即可为任意 API 添加 API 密钥认证、速率限制、开发者文档和变现能力。原生支持 OpenAPI,基于 Web 标准 API 和 TypeScript 实现全编程化。免费方案提供最多 10 个项目、无限生产边缘环境、每月 100 万次请求和 10GB 出口流量。
  * [Metashot](https://metashot.io) — Open Graph (OG) 社交预览图片生成 API。通过 URL 参数为 Twitter、LinkedIn 和 Facebook 生成动态 1200×630 图片,在 Cloudflare Workers 上边缘缓存。免费层:每月 1,000 次渲染。付费方案每月 12 美元起。
  * [Tinyfish](https://www.tinyfish.ai) - 带速率限制的免费网页搜索与抓取 API。

**[⬆️ Back to Top](#table-of-contents)**

## 软件制品仓库

  * [Gemfury](https://gemfury.com) - 面向 Maven、PyPi、NPM、Go Module、Nuget、APT 和 RPM 仓库的私有与公开制品仓库。公开项目免费。
  * [jitpack.io](https://jitpack.io/) - 面向 GitHub 上 JVM 和 Android 项目的 Maven 仓库,公开项目免费。
  * [paperspace](https://www.paperspace.com/) - 构建与扩展 AI 模型,开发、训练和部署 AI 应用。免费方案:公开项目、5GB 存储、基础实例。
  * [Ravenstash](https://ravenstash.com) - 面向 PyPI、npm、Maven、Docker 镜像和 Helm charts 的私有仓库,其受保护镜像可拦截已知恶意软件并暂缓全新公开发布。免费方案:1 个仓库、1GB 存储、每月 5,000 次制品读取,个人开发者带宽无限。
  * [RepoFlow](https://repoflow.io) - RepoFlow 简化包管理,支持 npm、PyPI、Docker、Go、Helm 等。云端免费试用含 10GB 存储、10GB 带宽、100 个包和无限用户,或仅限个人使用的自托管。
  * [RepoForge](https://repoforge.io) - 面向 Python、Debian、NPM 包和 Docker 仓库的私有云托管仓库。开源/公开项目免费方案。
  * [repsy.io](https://repsy.io) - 1GB 免费的私有/公开 Maven 仓库。

**[⬆️ Back to Top](#table-of-contents)**

## 团队与协作工具

  * [3Cols](https://3cols.com/) - 一款免费的云端代码片段管理器,适用于个人与协作代码。
  * [BookmarkOS.com](https://bookmarkos.com) - 免费的集书签管理、标签页管理和任务管理于一体的可定制在线桌面,支持文件夹协作。
  * [Braid](https://www.braidchat.com/) - 为团队设计的聊天应用。公开访问群组免费,用户数、历史记录和集成不限。同时提供可自托管的开源版本。
  * [Calendly](https://calendly.com) - Calendly 是连接与安排会议的工具。免费版为每位用户提供 1 个日历连接和无限次会议。同时提供桌面和移动应用。
  * [cally.com](https://cally.com/) - 为会议找到最佳时间和日期。简单易用,非常适合小型和大型团体。
  * [cDox](https://cdox.ca) - 托管在加拿大的私有文档编辑器。撰写、排版、协作并通过干净的公开链接发布文档。数据绝不用于 AI 训练。免费版包含 50 MB 存储、最多 3 个公开链接,并可导出为 PDF、Word 和 Markdown。
  * [Chanty.com](https://chanty.com/) - Chanty 是 Slack 的又一替代方案。它为小团队(最多 10 人)提供永久免费方案,包含无限公开与私有对话、可搜索历史、无限 1:1 语音通话、无限语音消息、十个集成,以及每团队 20 GB 存储。
  * [DevToolLab](https://devtoollab.com) - 在线开发者工具,免费使用所有基础工具,可为每个工具自动保存一条记录,标准处理速度,并提供社区支持。
  * [Dexio](https://dexio.wiki) - 共享 wiki,你的所有 AI 代理都能读写,每个代理都以相同的上下文开始工作,你也能看到它们知道什么。页数与代理数不限,单用户免费。
  * [Discord](https://discord.com/) - 支持公开/私有房间的聊天。具备 Markdown 文本、语音、视频和屏幕共享功能。无限用户免费。
  * [Dubble](https://dubble.so/) - 免费的分步指南创建器。截取屏幕截图、记录流程并与团队协作。还支持异步屏幕录制。
  * [Duckly](https://duckly.com/) - 与团队实时交流与协作。支持 IDE 结对编程、终端共享、语音、视频和屏幕共享。小团队免费。
  * [element.io](https://element.io/) - 基于 Matrix 构建的去中心化开源通信工具。群聊、私信、加密文件传输、语音与视频聊天,并可轻松与其他服务集成。
  * [Enchant](https://www.enchant.com) - 全渠道客户沟通平台。免费层包含聊天小组件、邮件通讯、link-in-bio 主页等。
  * [evernote.com](https://evernote.com/) - 组织信息的工具。分享你的笔记,与他人协作
  * [Fibery](https://fibery.com/) - 互联工作区平台。单用户免费,最多 2 GB 磁盘空间。
  * [Fibo](https://fibo.dev) - 一款免费的在线实时 Scrum 扑克工具,面向敏捷团队,允许无限成员估算故事点,加快计划。
  * [Fizzy](https://www.fizzy.do/) - 基于看板的项目管理与问题跟踪平台。创建公开看板、设置 Webhook、使用卡片戳记并跟踪无限用户 - 最多 1000 个条目免费。
  * [flat.social](https://flat.social) - 为团队会议与欢乐时光社交打造的交互式可定制空间。会议次数不限,最多 8 个并发用户免费。
  * [flock.com](https://flock.com) - 团队沟通的更快方式。免费无限消息、频道、用户、应用与集成
  * [GhostChat](https://ghostchat.dev) - 注重隐私的网站实时聊天小组件(约 15KB,无 Cookie,无跟踪)。免费版包含 1 个站点、无限消息、内置 AI 聊天机器人(每月 25 条回复)、30 天历史记录、Gmail 线程、预设回复和推送通知。无需信用卡。
  * [GitBook](https://www.gitbook.com/) - 用于捕获和记录技术知识的平台 - 从产品文档到内部知识库和 API。面向个人开发者的免费方案。
  * [GitDailies](https://gitdailies.com) - 团队在 GitHub 上的 Commit 和 Pull Request 活动的每日报告。包含 Push 可视化器、同行认可系统和自定义警报构建器。免费层支持无限用户、三个仓库和 3 个警报配置。
  * [gitter.im](https://gitter.im/) - 面向 GitHub 的聊天。无限公开与私有房间,25 人以下的团队免费
  * [gokanban.io](https://gokanban.io) - 基于语法、无需注册的快速看板。免费且无限制。
  * [Hackmd.io](https://hackmd.io/) - 面向 markdown 格式文档/文件的实时协作与写作工具。类似 Google Docs 但用于 markdown 文件。"笔记"数量无限免费,但私有笔记与模板的协作者(被邀请者)数量[将受限](https://hackmd.io/pricing)。
  * [Huly](https://huly.io/) - 一体化项目管理平台(Linear、Jira、Slack、Notion、Motion 的替代品)- 无限用户,每工作区 10GB 存储,10GB 视频(音频)流量。
  * [Keybase](https://keybase.io/) - Keybase 是 Slack 的 FOSS 替代方案;它保护从家庭到社区再到公司的每个人的聊天和文件安全。
  * [Knocket](https://trtc.io/solutions/knocket) - 面向独立开发者和小团队的永久免费联系层:网站和移动应用的实时聊天小组件(iOS/Android/Flutter/React Native 通过 WebView)、可分享的联系页(Linktree 风格,含社交链接、预约链接和博客),以及统一的 Telegram/电子邮件收件箱。直接在 Telegram 回复(无需仪表盘)。会议调度器、多语言、浅色/深色主题。配套的开源 AI 自动回复代理。无广告,无席位限制。
  * [Linkinize](https://linkinize.com) - 面向团队的书签管理器,支持标签、多工作区和协作。免费版包含 4 个工作区和 10 名团队成员。
  * [Lockitbot](https://www.lockitbot.com/) - 在 Slack 内预订并锁定共享资源,如房间、开发环境、服务器等。最多 2 个资源免费
  * [meet.jit.si](https://meet.jit.si/) - 免费一键视频会议和屏幕共享
  * [MergeMe](https://mergeme.dev/) - MergeMe 将 GitHub/GitLab 的 PR/MR 以一张持续更新的卡片直接带入 Slack。它添加 CI 状态、镜像评论、@提及、提醒等。最多 5 名开发者与 1 个频道映射的团队免费。
  * [Miro](https://miro.com/) - 面向分布式团队的可扩展、安全、跨设备、企业级协作白板。提供免费增值方案。
  * [Notion](https://www.notion.com/) - Notion 是一款支持 markdown、集任务、维基和数据库于一体的笔记与协作应用。官方将其描述为用于笔记、项目管理和任务管理的一体化工作区。除跨平台应用外,还可通过大多数网页浏览器访问。
  * [Nuclino](https://www.nuclino.com) - 面向团队全部知识、文档和笔记的轻量级协作 wiki。免费版包含所有核心功能,最多 50 个条目和 5GB 存储。
  * [OnlineInterview.io](https://onlineinterview.io/) - 免费代码面试平台,内嵌视频聊天、画板,以及在浏览器中编译运行代码的在线代码编辑器。只需一键即可创建远程面试房间。
  * [paste.sh](https://paste.sh/) - 这是一个基于 JavaScript 和 Crypto 的简单粘贴网站。
  * [Pastefy](https://pastefy.app/) - 美观简单的 Pastebin,支持可选客户端加密、多标签粘贴、API、带语法高亮的编辑器等。
  * [Pendulums](https://pendulums.io/) - Pendulums 是一款免费的时间跟踪工具,以易用的界面和有价值的统计帮助你更好地管理时间。
  * [Pin Feed](https://pinfeed.io/) - Pin Feed 是一款网站反馈工具,可直接在客户的线上网站上评论。最多 3 个项目免费,含 500 MB 存储。客户无需注册即可留下反馈。
  * [Proton Pass](https://proton.me/pass) - 内置电子邮件别名、2FA 身份验证器、共享和通行密钥(passkeys)的密码管理器。可在网页、浏览器扩展、移动应用和桌面端使用。
  * [Pullflow](https://pullflow.com) - Pullflow 提供 AI 增强的平台,用于跨 GitHub、Slack 和 VS Code 的代码审查协作。
  * [Pumble](https://pumble.com) - 免费团队聊天应用。无限用户和消息历史,永久免费。
  * [Raindrop.io](https://raindrop.io) - 适用于 macOS、Windows、Android、iOS 和 Web 的私有安全书签应用。无限书签和协作免费。
  * [Reezn.io](https://reezn.io/) - 面向团队的规格驱动开发工作流:将审查左移,在代码编写前就发现问题,而不是堆积在代码评审中。随使用逐步构建你的业务知识图谱,供 AI 代理在后续功能中使用。免费版:3 个席位、1 个项目、每月 5 个功能。
  * [Stoat](https://stoat.chat/) - [Discord](https://discord.com/) 的开源替代方案,尊重你的隐私。它还免费提供了 discord 的大部分专有功能。Stoat 是一款安全快速、100% 免费的一体化应用,所有功能均免费。与大多数主流聊天应用不同,它还支持(官方和非官方)插件。
  * [Rocket.Chat](https://rocket.chat/) - 开源通信平台,具备全渠道功能、Matrix 联邦、与其他应用桥接、无限消息传递和完整消息历史记录。
  * [ruttl.com](https://ruttl.com/) - 最佳的一体化反馈工具,用于收集数字反馈并评审网站、PDF 和图像。
  * [Screen Sharing via Browser](https://screensharing.net) - 免费屏幕共享工具,直接从浏览器与协作者共享屏幕,无需下载或注册。完全免费。
  * [seafile.com](https://www.seafile.com/) - 私有或云存储、文件共享、同步、讨论。云版仅有 1 GB
  * [Sharry](https://sharry.live/) - 通过浏览器屏幕共享,无需下载,无需安装。适用于结对编程、演示或远程支持。免费层:无需账户,5 分钟会话,1 位观看者。
  * [SiteDots](https://sitedots.com/) - 直接在网站上分享网站项目的反馈,无需模拟、画布或变通方法。功能完全可用的免费层。
  * [Slab](https://slab.com/) - 面向团队的现代知识管理服务。最多 10 名用户免费。
  * [slack.com](https://slack.com/) - 无限用户免费,但部分功能受限
  * [specgit](https://specgit.com/) - 可视化编辑器,带实时协作房间,让整个团队及其代理可以紧挨 GitHub 中的代码编写文档、规格和看板,跨浏览器、Obsidian 和 MCP。通过 commits、审查线程和合并,将编辑、行内评论、审批和发布与 GitHub 的原生工作方式连接,只保存你更改的内容。1 个仓库免费,协作者不限、支持实时编辑和草稿提交,外加每周 5 次发布到 main。
  * [StatusPile](https://www.statuspile.com/) - 状态页的状态页。你可以跟踪上游供应商的状态页吗?
  * [Stickies](https://stickies.app/) - 用于头脑风暴、内容整理和笔记的视觉协作应用。最多 3 个 Walls 免费,用户无限,存储 1 GB。
  * [MeetBackdrops](https://meetbackdrops.com) - 为 Zoom、Microsoft Teams 和 Google Meet 视频通话提供免费 HD 虚拟背景。1,000 多个工作室设计的环境,无需注册。
  * [talky.io](https://talky.io/) - 免费群组视频聊天。匿名。点对点。无需插件、注册或付费
  * [Teamcamp](https://www.teamcamp.app) - 面向软件开发公司的一体化项目管理应用。
  * [Teamhood](https://teamhood.com/) - 免费的项目、任务和 Issue 跟踪软件。支持带泳道的看板和完整的 Scrum 实现。内置时间跟踪。5 名用户和 3 个项目组合免费。
  * [Teamplify](https://teamplify.com) - 通过 Team Analytics 和智能每日站会改进团队开发流程。为远程优先团队提供功能完整的休假管理。最多 5 名用户的小团体免费。
  * [TeamSort](https://teamsort.world) - 免费工具,在共享列表上投票并共同排序条目。几秒钟创建排序选择投票 - 无需注册。
  * [Telegram](https://telegram.org/) - Telegram 面向希望获得快速可靠的消息和通话的每个人。企业用户和小团队会喜欢其大群组、用户名、桌面应用和强大的文件共享选项。
  * [Tencent RTC](https://trtc.io/) - 腾讯实时通信 (TRTC) 提供群组音视频通话解决方案。第一年每月 10,000 分钟免费。
  * [TimeCamp](https://www.timecamp.com/) - 无限用户免费的工时跟踪软件。可轻松与 Jira、Trello、Asana 等项目管理工具集成。
  * [tldraw.com](https://tldraw.com) - 免费开源的白板和绘图工具,具有智能箭头、吸附、便签和 SVG 导出功能。多人模式支持协作编辑。还有免费的官方 VS Code 扩展。
  * [transfernow](https://www.transfernow.net/) - 最简单、快速、安全的文件传输与共享界面。发送照片、视频和其他大文件,无需强制订阅。
  * [twist.com](https://twist.com) - 一款异步友好的团队沟通应用,对话保持有序并聚焦主题。提供免费方案和无限方案。为符合条件的团队提供折扣。
  * [userforge.com](https://userforge.com/) - 互联的在线用户画像、用户故事和情境映射。帮助设计与开发保持同步,最多 3 个画像和两名协作者免费。
  * [UserNote](https://getusernote.com/) - 一款用户反馈工具,捕捉最想要的功能,免费支持最多 50 个功能想法和无限投票。
  * [Visual Debug](https://visualdebug.com) - 用于改善客户与开发者沟通的可视化反馈工具
  * [Webex](https://www.webex.com/) - 视频会议,免费方案提供每次会议 40 分钟,100 位与会者。
  * [Webvizio](https://webvizio.com) - 网站反馈工具、网站评审软件和缺陷报告工具,用于直接在线上网站和 Web 应用、图像、PDF 和设计文件上简化 Web 开发协作任务。
  * [whereby.com](https://whereby.com/) - 免费一键视频会议(前身为 appear.in)
  * [windmill.dev](https://windmill.dev/) - Windmill 是一个开源开发者平台,可用最少的 Python 和 Typescript 脚本快速构建生产级的多步骤自动化和内部应用。作为免费用户,你最多可以创建并成为三个非高级工作区的成员。
  * [wistia.com](https://wistia.com/) - 视频托管,附带观看者分析、HD 视频分发和营销工具,帮助了解你的访客,25 个视频,以及 Wistia 品牌播放器
  * [wormhol.org](https://www.wormhol.org/) - 简单的文件共享服务。最多 5GB 的无限文件可分享给任意多的对等方。
  * [Wormhole](https://wormhole.app/) - 分享最多 5GB 的文件,端到端加密,持续最多 24 小时。对于大于 5 GB 的文件,使用点对点传输直接发送文件。
  * [zoom](https://zoom.com/) - 安全的视频和网络会议,提供附加组件。免费方案限制为 40 分钟。
  * [Zulip](https://zulip.com/) - 采用独特类邮件线程模型的实时聊天。免费方案包含 10,000 条消息的搜索历史和最多 5 GB 的文件存储。同时提供可自托管的开源版本。
  * [RightFeature](https://rightfeature.com/) - 轻松收集客户反馈,将客户反馈转化为产品路线图。收集、确定优先级并交付真正对你的用户重要的功能。

**[⬆️ Back to Top](#table-of-contents)**

## 内容管理系统 CMS

  * [Contentful](https://www.contentful.com/) - Headless CMS。云端的内容管理和交付 API。附带一个免费 Community space,包含五个用户、25K 记录、48 个 Content Types、2 个语言环境。
  * [Cosmic](https://www.cosmicjs.com/) - Headless CMS 和 API 工具包。为开发者提供免费个人方案。
  * [Crystallize](https://crystallize.com) - 支持电子商务的 Headless PIM。内置 GraphQL API。免费版包含无限用户、1000 个目录项、每月 5 GB 带宽,以及每月 25k 次 API 调用。
  * [DatoCMS](https://www.datocms.com/) - 为小型项目提供免费层。DatoCMS 是一个基于 GraphQL 的 CMS。在较低层,每月有 100k 次调用。
  * [Hygraph](https://hygraph.com/) - 为小型项目提供免费层。GraphQL 优先 API。从遗留解决方案转向 GraphQL 原生的 Headless CMS - 以 API 优先交付全渠道内容。
  * [Prismic](https://www.prismic.io/) - Headless CMS。具有完全托管和可扩展 API 的内容管理界面。Community Plan 为单个用户提供无限的 API 调用、文档、自定义类型、资产和语言环境。你的下一个项目所需的一切。更大的免费方案适用于 Open Content/开源项目。
  * [Sanity.io](https://www.sanity.io/) - 结构化内容平台,配备开源编辑环境和实时托管数据存储。无限项目。每个项目免费包含无限管理员用户、三个非管理员用户、两个数据集、500K 次 API CDN 请求、10GB 带宽和 5GB 资产。
  * [Squidex](https://squidex.io/) - 为小型项目提供免费层。API / GraphQL 优先。开源,基于事件溯源(自动为每次更改建立版本)。
  * [Storyblok](https://www.storyblok.com) - 适用于开发者和营销人员的 Headless CMS,可与所有现代框架配合使用。Community(免费)层提供管理 API、可视化编辑器、十个来源、自定义字段类型、国际化(无限语言/语言环境)、资产管理器(最多 2500 个资产)、图像优化服务、搜索查询、Webhook + 每月 250GB 流量。
  * [TinaCMS](https://tina.io/) - 取代 Forestry.io。开源、Git 支持的 headless CMS,支持 Markdown、MDX 和 JSON。基本产品免费,可用两个用户。
  * [WPJack](https://wpjack.com) - 在任意云上不到 5 分钟设置 WordPress!免费层包括 1 个服务器、2 个站点、免费 SSL 证书和无限 cron 任务。没有时间限制或到期 - 你的网站,由你做主。

**[⬆️ Back to Top](#table-of-contents)**

## 代码生成

* [Appinvento](https://appinvento.io/) - 一款免费的无代码应用构建器。提供对自动生成后端源代码的完全访问,允许无限 API 和路由。免费版包括三个项目和五个数据表。
* [DhiWise](https://www.dhiwise.com/) - 将 Figma 设计转换为动态 Flutter 和 React 应用。其代码生成技术旨在优化构建生产就绪的移动端和 Web 体验的工作流程。
* [Metalama](https://www.postsharp.net/metalama) - 一款 C# 专用工具,在编译期间即时生成样板代码,保持源代码整洁。开源项目免费;面向商业用户的免费层包括最多三个切面。
* [Supermaven](https://www.supermaven.com/) - 适用于 VS Code、JetBrains 和 Neovim 的高速 AI 代码补全插件。免费层提供无限内联补全,专注于超低延迟。
* [v0](https://v0.app/) - 由 Vercel 创建,v0 使用 shadcn/ui 和 Tailwind CSS 生成可直接复制粘贴的 React 代码。免费版包括每天 7 条消息、Design Mode 和 GitHub 同步。

**[⬆️ Back to Top](#table-of-contents)**

## 代码质量

  * [beanstalkapp.com](https://beanstalkapp.com/) - 编写、审查和部署代码的完整工作流),一个用户的免费账户,以及一个具有 100 MB 存储的仓库
  * [codacy.com](https://www.codacy.com/) - 针对 PHP、Python、Ruby、Java、JavaScript、Scala、CSS 和 CoffeeScript 的自动化代码审查,无限公开和私有仓库免费
  * [Codeac.io](https://www.codeac.io/infrastructure-as-code.html?ref=free-for-dev) - 面向 DevOps 的自动化 Infrastructure as Code 审查工具,与 GitHub、Bitbucket 和 GitLab(包括自托管)集成。除标准语言外,还分析 Ansible、Terraform、CloudFormation、Kubernetes 等。(开源免费)
  * [codecov.io](https://codecov.io/) - 代码覆盖率工具 (SaaS),开源免费,另有一个免费私有仓库
  * [CodeFactor](https://www.codefactor.io) - 针对 Git 的自动化代码审查。免费版包括无限用户、公开仓库和一个私有仓库。
  * [CodePeel](https://www.codepeel.com) - 针对 GitHub pull request 的自动化代码审查,捕获缺陷并开启修复 PR。无限公开和私有仓库永久免费(每月 30 次审查)。
  * [coderabbit.ai](https://coderabbit.ai) - 与 GitHub/GitLab 集成的 AI 驱动代码审查工具。免费层包括每小时 200 个文件、每小时 3 次审查和每小时 50 次对话。开源项目永久免费。
  * [CodSpeed](https://codspeed.io) - 在 CI 流水线中自动化性能跟踪。凭借精确且一致的指标,在部署前捕获性能回退。开源项目永久免费。
  * [coveralls.io](https://coveralls.io/) - 显示测试覆盖率报告,开源免费
  * [deepscan.io](https://deepscan.io) - 先进的静态分析,自动发现 JavaScript 代码中的运行时错误,开源免费
  * [DeepSource](https://deepsource.com/) - DeepSource 持续分析源代码变更,发现并修复归类于安全、性能、反模式、缺陷风险、文档和风格的问题。与 GitHub、GitLab 和 Bitbucket 原生集成。
  * [DiffText](https://difftext.com) - 即时查找两段代码之间的差异。完全免费使用。
  * [eversql.com](https://www.eversql.com/) - EverSQL - 首屈一指的数据库优化平台。自动获取对数据库和 SQL 查询的关键洞察。
  * [gerrithub.io](https://review.gerrithub.io/) - 免费为 GitHub 仓库提供 Gerrit 代码审查
  * [goreportcard.com](https://goreportcard.com/) - Go 项目的代码质量,开源免费
  * [gtmetrix.com](https://gtmetrix.com/) - 提供报告和优化网站的详尽建议
  * [HeyDeer](https://heydeer.ai/) - 针对 GitHub pull request 的 AI 代码审查。免费方案首月包括 1,000 积分,之后每月 300 积分,包含私有仓库。公开仓库审查在公平使用限制内免费。无需信用卡。
  * [holistic.dev](https://holistic.dev/) - 首屈一指的 Postgresql 优化静态代码分析器。性能、安全和架构数据库问题自动检测服务
  * [houndci.com](https://houndci.com/) - 就代码质量评论 GitHub commits,开源免费
  * [proofline.sh](https://proofline.sh/) - 针对 GitHub pull request 的 AI 代码审查,在连接部署环境时提供感知基础设施的检查。公开仓库永久免费,任何私有仓库自带密钥 (BYOK) 即无需订阅。
  * [prquorum.com](https://prquorum.com) - ai 代码审查 github 应用,2 个仓库每月 50 次审查免费
  * [reviewable.io](https://reviewable.io/) - GitHub 仓库的代码审查,公开或个人仓库免费。
  * [scan.coverity.com](https://scan.coverity.com/) - 针对 Java、C/C++、C# 和 JavaScript 的静态代码分析,开源免费
  * [scrutinizer-ci.com](https://scrutinizer-ci.com/) - 持续检查平台,开源免费
  * [semanticdiff.com](https://app.semanticdiff.com/) - 感知编程语言的 GitHub pull request 和 commits diff,公开仓库免费
  * [shields.io](https://shields.io) - 开源项目的质量元数据徽章
  * [SonarQube Cloud](https://sonarsource.com) - 针对 Java、JavaScript、C/C++、C#、VB.NET、PHP、Objective-C、Swift、Python、Groovy 甚至更多语言的自动化源代码分析,开源免费
* [tomosu.ai](https://tomosu.ai/) - 以 0-100 的生产可靠性指数为仓库或 pull request 评分,并附修复建议和合并结论。通过 VS Code/Cursor 插件、Web 扫描和 GitHub App PR 评论,一个仓库(公开或私有)免费。

**[⬆️ Back to Top](#table-of-contents)**

## 代码搜索与浏览

  * [CodeKeep](https://codekeep.io) - 代码片段的 Google Keep。组织、发现并分享代码片段,带有预设模板和链接功能的强大代码截图工具。
  * [libraries.io](https://libraries.io/) - 针对 32 个不同包管理器的搜索和依赖更新通知,开源免费
  * [Namae](https://namae.dev/) - 在 GitHub、Gitlab、Heroku、Netlify 等多个网站搜索你的项目名称是否可用。
  * [tickgit.com](https://www.tickgit.com/) - 显示 `TODO` 注释(和其他标记),以识别值得返回改进的代码区域。

**[⬆️ Back to Top](#table-of-contents)**

## CI 和 CD

  * [appcircle.io](https://appcircle.io) - 企业级移动 DevOps 平台,自动化移动应用的构建、测试和商店发布,实现更快、高效的发布周期。最多每次构建 30 分钟构建时间、每月 20 次构建和 1 个并发构建免费。
  * [appveyor.com](https://www.appveyor.com/) - 面向 Windows 的 CD 服务,开源免费
  * [bitrise.io](https://www.bitrise.io/) - 面向移动应用(原生或混合)的 CI/CD。每月 200 次免费构建、10 分钟构建时间和两名团队成员。OSS 项目获得 45 分钟构建时间、+1 并发和无限团队规模。
  * [Buildkite](https://buildkite.com) - 3 个用户和每月 5k 作业分钟免费的 CI Pipelines。Test Analytics 免费
    开发者层每月包括 100k 次测试执行,开源项目有更多免费内容。
  * [BuildPulse](https://buildpulse.io/products/runners) - 更快的 GitHub Actions、CircleCI 和 Semaphore 运行器。每月 3,000 分钟免费,无需信用卡。
  * [bytebase.com](https://www.bytebase.com/) - 数据库 CI/CD 和 DevOps。20 个用户和十个数据库实例以下免费
  * [CircleCI](https://circleci.com/) - 包含全部功能的托管 CI/CD 服务的全面免费方案,支持 GitHub、GitLab 和 BitBucket 仓库。多种资源类、Docker、Windows、Mac OS、ARM 执行器、本地运行器、测试拆分、Docker Layer Caching 和其他高级 CI/CD 功能。最多每月 6000 分钟执行时间、无限协作者、私有项目 30 个并行作业免费,开源项目最多 80,000 次免费构建分钟。
  * [cirun.io](https://cirun.io) - 公开 GitHub 仓库免费
  * [codemagic.io](https://codemagic.io/) - 每月 500 构建分钟免费
  * [deployhq.com](https://www.deployhq.com/) - 1 个项目,每天十次部署(每月 30 构建分钟)
  * [LocalOps](https://localops.co/) - 在 30 分钟内在 AWS/GCP/Azure 部署你的应用。在任意云上设置标准化的应用环境,内置持续部署自动化和高级可观测性。免费方案允许 1 个用户和 1 个应用环境。
  * [Make](https://www.make.com/en) - 工作流自动化工具,让你通过 UI 连接应用并自动化工作流。支持许多应用和最流行的 API。公开 GitHub 仓库免费,免费层包括 100 Mb、1000 次操作和最小间隔 15 分钟。
  * [Mergify](https://mergify.com) - GitHub 的工作流自动化和合并队列 - 公开 GitHub 仓库免费
  * [Nx Cloud](https://nx.dev/ci) - Nx Cloud 通过远程缓存、跨机器任务分配甚至自动拆分 e2e 测试运行等功能,加速你在 CI 上的 monorepos。免费方案支持最多 30 位贡献者,包含慷慨的 150k 积分。
  * [RunMyJob](https://runmyjob.io) - 通过实时扩容的 Spike Instances 更智能地运行 GitHub Actions 和 GitLab CI 流水线。免费层包括 400 vCPU 分钟、800 GB 分钟,以及 10 个使用高性能运行器(每个作业 12 vCPU 和 32 GB RAM)的并发作业。
  * [Shipfox](https://www.shipfox.io/) - 以 2 倍速度运行你的 GitHub actions,每月 3,000 构建分钟免费。
  * [Spacelift](https://spacelift.io/) - Infrastructure as Code 的管理平台。免费方案功能:IaC 协作、Terraform 模块注册表、ChatOps 集成、使用 Open Policy Agent 的持续资源合规、SAML 2.0 的 SSO,以及访问公共 worker 池:最多每月 200 分钟
  * [Terramate](https://terramate.io/) - Terramate 是面向 Terraform、OpenTofu 和 Terragrunt 等 Infrastructure as Code (IaC) 工具的编排和管理平台。最多 2 个用户免费,包括所有功能。
  * [Stategraph](https://stategraph.com) - GitOps 优先的 Terraform 自动化,具有 pull request 驱动的工作流、通过自托管运行器实现的项目隔离,以及用于有序操作的分层运行。最多 3 个用户免费。
  * [Trigger.dev](https://trigger.dev) - 开源后台作业和 AI 代理平台,具备持久任务、无超时和实时功能。免费方案包括每月 5 美元计算积分、20 个并发运行、无限任务、5 名团队成员、10 个调度和 1 天日志保留。

**[⬆️ Back to Top](#table-of-contents)**

## 测试

  * [Appetize](https://appetize.io) - 在这个云端 Android 手机/平板模拟器和 iPhone/iPad 模拟器上,直接通过浏览器测试你的 Android 与 iOS 应用。免费层包含两个并发会话,每月 30 分钟使用时长。应用大小不限。
  * [Argos](https://argos-ci.com) - 面向开发者的开源视觉测试。项目数不限,每月 5,000 张截图。开源项目免费。
  * [Bencher](https://bencher.dev/) - 一套持续基准测试工具,用于发现 CI 中的性能回退。所有公开项目免费。
  * [BugBug](https://bugbug.io/) - 轻量的 Web 应用测试自动化工具。易于上手且无需编写代码。你可以免费在自己的电脑上运行无限次测试。支付额外的月度费用还可获得云端监控与 CI/CD 集成。
  * [checkbot.io](https://www.checkbot.io/) - 浏览器扩展,检测你的网站是否遵循 50 多项 SEO、速度与安全性最佳实践。为小型网站提供免费层。
  * [Checkly](https://checklyhq.com) - 面向现代 DevOps 的代码优先合成监控。以远低于传统服务商的价格监控你的 API 和应用。由 Monitoring as Code 工作流和 Playwright 驱动。为开发者提供免费慷慨的免费层。
  * [CORS-Tester](https://cors-error.dev/cors-tester/) - 面向开发者和 API 测试人员的免费工具,检查某个 API 对给定域名是否启用了 CORS 并找出差距。获得可执行的洞察。
  * [cypress.io](https://www.cypress.io/) - 为任何在浏览器中运行的内容提供快速、简单且可靠的测试。Cypress Test Runner 始终免费开源,没有任何限制约束。Cypress Dashboard 对开源项目最多 5 名用户免费。
  * [defectly.ai](https://defectly.ai) - 面向 staging 或任意低级环境、由你自己掌控的 AI 浏览器测试器,支持 pull request 预览部署,在提交上给出通过/失败检查,并为每个缺陷创建一条 GitHub issue。公开仓库扫描免费;私有仓库以免费欢迎额度起步。
  * [Emuly](https://emuly.xyz) - 在云端免费运行 Android 模拟器。使用你的 GitHub Codespaces 免费额度。
  * [everystep-automation.com](https://www.everystep-automation.com/) - 记录并回放浏览器中的所有操作步骤并生成脚本,免费但选项较少
  * [gridlastic.com](https://www.gridlastic.com/) - Selenium Grid 测试,免费方案最多 4 个并发 selenium 节点/10 次 grid 启动/每月 4,000 测试分钟
  * [katalon.com](https://katalon.com) - 提供测试平台,可帮助各种规模、处于不同测试成熟度阶段的团队,包括 Katalon Studio、TestOps(+视觉测试免费)、TestCloud 和 Katalon Recorder。
  * [Keploy](https://keploy.io/) - Keploy 是面向开发者的功能测试工具包。录制 API 调用可生成 API 的端到端测试(KTests)以及 mock 或桩(KMocks)。开源项目免费。
  * [Lastest](https://lastest.cloud) - 快速发布,不要搞坏东西。AI 支持的视觉校验,以及真正值得信任的测试。永久免费方案:1 个项目、每月 500 运行分钟、1 个并发运行,无需信用卡。
  * [loadmill.com](https://www.loadmill.com/) - 通过分析网络流量自动创建 API 与负载测试。每月可免费模拟最多 50 个并发用户、最长 60 分钟。
  * [lost-pixel.com](https://lost-pixel.com) - 为你的 Storybook、Ladle、Histoire 故事和 Web 应用提供整体式视觉回归测试。团队成员不限,开源项目完全免费,每月 7,000 个快照。
  * [OpenWebhook](https://openwebhook.co) - 临时 webhook URL 与实时检查器。无需注册。事件历史保存在浏览器中。自定义 slug 和远程转发需付费。
  * [pagegym.com](https://pagegym.com) - 加载行为与页面速度分析及优化工具。免费方案提供每天 10 次测试、每周 5 次实验,以及每月最多 15 GB 的数据摄入量。
  * [percy.io](https://percy.io) - 为任何 Web 应用、静态站点、样式指南或组件库加入视觉测试。 团队成员不限、演示应用以及项目数不限,每月 5,000 个快照。
  * [qase.io](https://qase.io) - 面向开发和 QA 团队的测试管理系统。管理测试用例、编排测试运行、执行测试、跟踪缺陷并衡量影响。免费层包含所有核心功能,附件可用空间 500MB,最多 3 个用户。
  * [Repeato](https://repeato.app/) - 基于计算机视觉与 AI 构建的无代码移动应用测试自动化工具。
    适用于原生应用、flutter、react-native、web、ionic 以及众多其他应用框架。免费方案限制为 iOS 10 个测试、Android 10 个测试,但包含付费方案的多数功能,包括无限测试运行。
  * [Requestly](https://requestly.com/) - 用于拦截、重定向和 mock HTTP 请求的开源 Chrome 扩展。
    包含 [Debugger](https://requestly.com/products/web-debugger/)、[Mock Server](https://requestly.com/products/mock-server/)、[API Client](https://requestly.com/products/api-client/) 和 [Session Recording](https://requestly.com/products/session-book/)。重定向 URL、修改 HTTP 头、mock API、注入自定义 JS、修改 GraphQL 请求、生成 Mock API 端点、通过网络与控制台日志记录会话。免费层可创建最多 10 条规则。开源项目免费。
  * [Sample Files](https://mzeeshan.me/tools/sample-files) - 覆盖视频、音频、文档和归档格式的免费测试文件集合,适用于测试与 QA。
  * [seotest.me](https://seotest.me/) - 免费的站内 SEO 网站检测器。 每天 10 次免费网站抓取。提供有用的 SEO 学习资源,以及无论使用何种技术都可改善任意网站站内 SEO 效果的建议。
  * [Sherlo](https://sherlo.io) - 面向 React Native 应用的视觉回归测试。免费方案:每月 1,000 个快照,iOS 与 Android 模拟器。
  * [snippets.uilicious.com](https://snippets.uilicious.com) - 就像用于跨浏览器测试的 CodePen。UI-licious 让你像写用户故事一样编写测试,并提供一个免费平台 UI-licious Snippets,可在 Chrome 上运行无限测试,每次测试运行最多 3 分钟且无需注册。发现 bug 了?你可以复制测试的唯一 URL,向开发人员准确展示如何复现该 bug。
  * [SSR (Server-side Rendering) Checker](https://www.crawlably.com/ssr-checker/) - 通过将页面的服务端渲染版本与普通版本进行可视化比对,检查任意 URL 的 SSR(服务端渲染)。
  * [stateofpixel](https://stateofpixel.com) - 在合并之前捕获 UI 回退。你的 CI 使用 Playwright、Storybook 或任何能输出 PNG 的工具来截图,并由人工在 pull request 上逐项批准变更。开源且可自托管。最多 10 GB 免费。
  * [testingbot.com](https://testingbot.com/) - Selenium 浏览器与设备测试,[开源项目免费](https://testingbot.com/open-source)
  * [Testspace.com](https://testspace.com/) - 用于发布自动化测试结果的控制台,以及借助 GitHub 将手工测试以代码方式实现的框架。该服务[对开源项目免费](https://github.com/marketplace/testspace-com),包含每月 450 条结果。
  * [tesults.com](https://www.tesults.com) - 测试结果报告、发布记录与测试用例管理,并提供供 AI agent 使用的 MCP 服务器。免费方案包含用户不限、5 个 target、每次运行最多 100 个测试用例以及 30 天的结果历史。开源项目可免费使用 Standard 方案。
  * [UI Verify](https://uiverify.ai) - 面向 Storybook、Playwright 和 Vitest 的视觉回归测试,为编码 agent 而生。每月 10,000 个快照免费,无需信用卡。开源项目每月 50,000 个。
  * [UseWebhook.com](https://usewebhook.com) - 在浏览器中捕获并检查 webhook。可转发到 localhost,或从历史中重放。免费使用。
  * [Vaadin](https://vaadin.com) - 使用 Java 或 TypeScript 构建可扩展 UI,并利用集成的工具、组件与设计系统来更快迭代、更好地设计、简化开发流程。项目数不限,并提供五年的免费维护。
  * [VibeView](https://vibeview.io) - 基于浏览器的 iOS、Android、Apple TV 和 Android TV 模拟器,可通过录制的流程或自然语言指令进行 AI 驱动的测试自动化。免费层包含两个并发会话和每月 30 分钟流式时长。自带 API 密钥可绕过内含的 AI 使用额度。
  * [VisualCI](https://visualci.com) - 面向 PDF、截图、JSON、HTML 和文本的视觉回归与快照测试;你的编码 agent 通过 MCP 审查每项变更。免费方案:每月 25,000 额度(每检查一个快照计 1,每图像对比计 10)。公开开源项目每月 1,000,000 额度免费。
  * [webhook.site](https://webhook.site) - 使用自定义 URL 验证 webhook、出站 HTTP 请求或邮件。临时 URL 和邮件地址始终免费。
  * [websitepulse.com](https://www.websitepulse.com/tools/) - 多种免费的网络与服务器工具。
  * [kogiQA](https://kogiqa.com) - 无需选择器即可工作的 Web UI 自动化工具。每位开发者每月可免费获得 500 次操作。

**[⬆️ 返回顶部](#table-of-contents)**

## 安全与 PKI

  * [aikido.dev](https://www.aikido.dev) - 覆盖 SCA、SAST、CSPM、DAST、密钥、IaC、恶意软件、容器扫描、EOL 等的一站式应用安全平台。免费方案包含两名用户,扫描 10 个仓库、1 个云、2 个容器和 1 个域名。
  * [CertAvert](https://certavert.com/monitoring) - 监控任意端口上的 SSL/TLS 证书,检查到期、证书链问题、吊销、主机不匹配。25 个域名可使用全部功能免费监控,并获得到期通知,支持邮件、Slack、Teams 或 Discord。注册无需信用卡。
  * [CertKit](https://www.certkit.io/certificate-management) - 管理 SSL 证书的签发、续期与监控。搜索 Certificate Transparency 日志。测试期结束后 3 张证书和 1 个用户免费。
  * [CertObserver CT Search](https://certobserver.com/ct-search) - 查找记录在 Certificate Transparency 日志中的公开 SSL/TLS 证书。CT 搜索免费,但 CT 监控不免费。
  * [CertPost](https://www.certpost.ai) - 对 443 端口或自定义端口(SMTP/IMAP)进行实时 SSL/TLS 证书监控。读取链路上实际下发的证书,进行完整证书链验证,并在到期前通过邮件或 webhook 告警。免费层包含 3 张证书永久监控。
  * [Chainguard](https://www.chainguard.dev/) - 加固的最小化容器镜像与软件供应链安全平台。Starter 方案免费且无需信用卡:5 个用户、5 个容器镜像,每月 50,000 次依赖拉取和 100 GB 制品存储。
  * [Corgea](https://corgea.com/) - 免费的自主安全平台,在 20 多种语言和框架中查找、验证并修复不安全的代码与包。免费方案包含 1 名用户和 2 个仓库。
  * [crypteron.com](https://www.crypteron.com/) - 云优先、开发者友好的安全平台,防止 .NET 和 Java 应用中的数据泄露
  * [ctlogs.dev](https://ctlogs.dev/) - 按域名、子域名、组织、IP 地址、序列号或指纹,在网站或通过 JSON API 搜索公开的 Certificate Transparency 中记录的 TLS 证书。非商业用途的免费 API 密钥:每月 10,000 额度、每小时 100 次请求。一次只处理一个请求,覆盖当前有效或最近 90 天内过期的证书。
  * [CyberChef](https://gchq.github.io/CyberChef/) - 一个简洁直观的 Web 应用,用于分析和解码/编码数据,无需应对复杂的工具或编程语言。就像密码学与加密领域的瑞士军刀。所有功能均可免费使用,没有限制。如果你希望自托管,它是开源的。
  * [CyberShield Studio](https://cybershieldstudio.com/) - 面向电商店主与开发者的安全监控。每周扫描 JavaScript 变更或注入、同意前的跟踪、安全头设置,以及存在漏洞的客户端库和 WordPress 插件。免费方案监控 1 个店铺(首页 + 结账路径),保留 30 天历史。无需信用卡。
  * [DJ Checkup](https://djcheckup.com) - 用这个免费的自动化检查工具扫描你的 Django 站点中的安全缺陷。派生自 Pony Checkup 站点。
  * [Doppler](https://doppler.com/) - 面向应用密钥与配置的通用 Secrets 管理器,支持同步到多个云服务商。5 名用户以内免费,含基础访问控制。
  * [Dotenv](https://dotenv.org/) - 快速且安全地同步你的 .env 文件。停止通过 Slack 和邮件等不安全渠道分享 .env 文件,并再也不丢失重要的 .env 文件。最多 3 名队友免费。
  * [GitGuardian](https://www.gitguardian.com) - 通过自动化的密钥检测与修复,让密钥远离你的源代码。扫描你的 git 仓库中的 350 多种密钥与敏感文件 - 25 名开发者及以下的个人和团队免费。
  * [HasMySecretLeaked](https://gitguardian.com/hasmysecretleaked) - 免费搜索公开 GitHub 仓库、gist、issue 和评论中泄露的 2000 万个密钥
  * [Have I been pwned?](https://haveibeenpwned.com) - 用于获取泄露事件信息的 REST API。
  * [HimitsuShell](https://himitsushell.com) - 一种 shell 脚本 DRM 编译器,使用内置的 shell 解释器和反调试技术把 shell 脚本转换为混淆后的二进制文件(shc 的替代品)。Web 版无限免费。
  * [hostedscan.com](https://hostedscan.com) - 面向 Web 应用、服务器和网络的正在线漏洞扫描器。每月十次免费扫描。
  * [Infisical](https://infisical.com/) - 开源平台,让你在团队与基础设施之间管理开发者密钥:从本地开发到 staging/生产以及第三方服务,无处不在。最多 5 名开发者免费。
  * [inspect.software](https://inspect.software/) - 自动化开源仓库审计的公开记录:安全态势、可维护性、依赖健康度与恶意包检查,采用版本化的方法论与等级徽章。免费层:完整访问所有已发布报告、自动覆盖达到公共利益阈值的仓库(≥500 star、≥50 fork,或组织拥有且 ≥250 star)、可嵌入的徽章,以及 100 个起始额度(5 次检测)用于低于阈值的仓库。
  * [Internet.nl](https://internet.nl) - 检测 IPv6、DNSSEC、HTTPS、DMARC、STARTTLS 和 DANE 等现代互联网标准
  * [IntoDNS.ai](https://intodns.ai) - DNS 与邮件安全分析器,检查 SPF、DKIM、DMARC、DNSSEC、BIMI、MTA-STS 以及 40 多个黑名单,并提供 AI 生成的解释与修复建议。100% 免费,无需注册。
  * [letsencrypt.org](https://letsencrypt.org/) - 免费的 SSL 证书颁发机构,其证书受所有主流浏览器信任
  * [meterian.io](https://www.meterian.io/) - 监控 Java、Javascript、.NET、Scala、Ruby 和 NodeJS 项目依赖中的安全漏洞。1 个私有项目免费,开源项目不限数量。
  * [Mozilla Observatory](https://observatory.mozilla.org/) - 发现并修复你站点中的安全漏洞。
  * [Otterwatch](https://otterwatch.dev/) - 每日 SSL/TLS 证书监控:到期提醒(30/7/1 天)、证书链与 OCSP 吊销检查,以及证书透明度签发历史。5 个域名永久免费,无需信用卡。
  * [pkgscan.dev](https://pkgscan.dev) - 面向 npm、PyPI、VS Code 扩展、Cargo、Maven、NuGet、RubyGems、Go 和 AI agent skills 的多引擎供应链扫描器。检查恶意软件与已知漏洞,并支持无需上传的哈希查询。免费层:每月 5 次扫描并给出完整结果。
  * [Protectumus](https://protectumus.com) - 免费的网站安全检查、站点杀毒与 PHP 服务器防火墙(WAF)。免费层为注册用户提供商件通知。
  * [Public Cloud Threat Intelligence](https://cloudintel.himanshuanand.com/) - 针对公共云基础设施的高置信度失陷指标(IOC),部分内容已在 github 上提供(https://github.com/unknownhad/AWSAttacks)。完整列表通过 API 获取
  * [Safety](https://www.getsafety.com/) - 面向 Python、JavaScript 和 Docker 依赖的软件供应链安全。免费方案为单个用户覆盖 1 个代码库和每月 100 次扫描,限于非商业用途。
  * [qualys.com](https://www.qualys.com/community-edition) - 发现 Web 应用漏洞,按 OWASP 风险进行审计
  * [SikkerKey](https://sikkerkey.com) - 机器身份认证的 secrets 管理器,免费包含 2 个项目、2 台引导过的机器、20 个密钥和 7 天审计日志保留。
  * [Smart Grow Vault](https://vault.smart-grow.app/) - 管理环境变量与密钥的安全企业级平台。免费层包含最多 3 个应用以及每个项目 150 个密钥。
  * [Socket](https://socket.dev) - 面向个人开发者、小团队和开源项目的免费供应链安全。包含免费应用和 firewall CLI 工具,保护你的代码免受存在漏洞和恶意的依赖影响。可检测 70 多种供应链风险指标。
  * [ssllabs.com](https://www.ssllabs.com/ssltest/) - 对任意 SSL Web 服务器的配置进行深入分析
  * [SubdomainWatch](https://www.subdomainwatch.com/) - 攻击面监控与 CI/CD 接管防护。提供免费独立的 DNS 扫描器、支持 SARIF 导出的 GitHub Action,以及持续资产监控层。
  * [Sucuri SiteCheck](https://sitecheck.sucuri.net) - 免费的网站安全检查与恶意软件扫描器
  * [TestTLS.com](https://testtls.com) - 测试 SSL/TLS 服务的服务器安全配置、证书、证书链等。不限于 HTTPS。
  * [Topscan.me](https://topscan.me/free-plan) - SaaS 漏洞扫描平台。免费版:每周对一台主机进行完整基础设施扫描、覆盖其周边的资产发现与攻击面、1 个仓库、1 个用户、附带修复建议的发现项以及安全评分。
  * [tridentstack.com](https://tridentstack.com) - 面向 Windows、macOS 和 Linux 终端的补丁、漏洞与合规管理。最多 200 个终端永久免费且包含所有功能,无需信用卡。
  * [Virgil Security](https://virgilsecurity.com/) - 在你的数字方案中实现端到端加密、数据库保护、物联网安全等的工具与服务。最多 250 名用户的应用免费。
  * [semgrep](https://semgrep.dev) - 使用 SAST 与 SCA 扫描代码中的安全问题与存在漏洞的依赖。免费层包含最多 10 名贡献者和 10 个私有仓库(公开仓库不限)。
  * [SnapEnv](https://snapenv.io/) - 面向开发团队的安全环境变量管理器。静态数据采用 AES-256-GCM 加密,提供 CLI、Kubernetes 运算符和审计日志。免费方案永久包含 3 个项目、3 名成员以及每个项目 3 个环境。

**[⬆️ 返回顶部](#table-of-contents)**

## 认证授权与用户管理

  * [360username](https://360username.com/) - 一款免费工具,可在 90 多个社交平台中搜索某个用户名以查找匹配的账号资料。
  * [Aserto](https://www.aserto.com) - 面向应用和 API 的细粒度授权即服务。最多 1000 月活用户和 100 个 authorizer 实例免费。
  * [asgardeo.io](https://wso2.com/asgardeo) - 无缝集成 SSO、MFA、无密码认证等。为前端和后端应用提供 SDK。最多 1000 月活用户和五个身份提供方免费。
  * [Auth0](https://auth0.com/) - 托管 SSO。免费版包含 25,000 月活用户、无限社交登录连接、自定义域名等。
  * [Authgear](https://www.authgear.com) - 几分钟内为你的应用加入无密码、OTP、2FA 和 SSO。前端全部包含。最多 5000 月活用户免费。
  * [Authress](https://authress.io/) - 身份认证登录与访问控制,任何项目都可使用无限身份提供方,支持 Facebook、Google、Twitter 等。前 1000 次 API 调用免费。
  * [Authy](https://authy.com) - 在多台设备上进行双因素认证(2FA)并支持备份。可作为 Google Authenticator 的直接替代品。最多 100 次成功认证免费。
  * [Cerbos Hub](https://www.cerbos.dev/product-cerbos-hub) - 用于编写、测试和部署访问策略的完整授权管理系统。细粒度授权与访问控制,每月最多 100 个活跃主体免费。
  * [Clerk](https://clerk.com) - 用户管理、身份认证、2FA/MFA,以及登录、注册、用户资料等预制 UI 组件。免费版包含无限应用、每个应用 50,000 MRU 上限、3 个控制台席位等。
  * [Cloud-IAM](https://www.cloud-iam.com/) - Keycloak 身份与访问管理即服务。最多 100 个用户和一个 realm 免费。
  * [Descope](https://www.descope.com/) - 高度可定制的 AuthN 流程,同时提供无代码与 API/SDK 方式,免费 7,500 月活跃用户、50 个租户(最多 5 个 SAML/SSO 租户)。
  * [duo.com](https://duo.com/) - 为网站或应用提供双因素认证(2FA)。10 个用户免费,所有认证方式、无限集成、硬件令牌。
  * [Frontegg](https://frontegg.com) - 面向 B2B SaaS 的客户身份:身份认证、SSO/SCIM、MFA、RBAC 与多租户用户管理。免费版包含 7,500 月活用户
  * [Kinde](https://kinde.com/) - 简单而可靠的身份认证,几分钟即可集成到你的产品中。 包含起步所需的一切,7,500 月活用户免费。
  * [logintc.com](https://www.logintc.com/) - 通过推送通知实现双因素认证(2FA),10 个用户免费,适用于 VPN、网站和 SSH
  * [Logto](https://logto.io/) - 开发、保护并管理你产品的用户身份 - 涵盖认证与授权。最多 5,000 月活用户免费,并提供开源自托管选项。
  * [MojoAuth](https://mojoauth.com/) - MojoAuth 让你几分钟内在 Web、移动或任意应用中轻松实现无密码认证。
  * [Okta](https://developer.okta.com/signup/) - 用户管理、身份认证与授权。每月最多 100 个活跃用户免费。
  * [Ory](https://ory.sh/) - AuthN/AuthZ/OAuth2.0/零信任托管安全平台。永久免费的开发者账号,包含全部安全功能、无限团队成员、200 日活跃用户,以及每月 25k 次权限检查。
  * [Permit.io](https://permit.io) - 授权即服务平台,为可扩展微服务提供 RBAC、ABAC 和 ReBAC,支持实时更新与无代码策略界面。免费层为 1000 月活用户。
  * [Phase Two](https://phasetwo.io) - Keycloak 开源身份与访问管理。最多 1000 用户的 realm、最多 10 个 SSO 连接免费,基于 Phase Two 的 Keycloak 增强容器,内含 [Organization](https://phasetwo.io/product/organizations/) 扩展。
  * [PropelAuth](https://propelauth.com) - 几行代码即可立刻向任何规模的公司销售,最多 200 用户和 10k 封事务邮件免费(带有 "Powered by PropelAuth" 水印品牌标识)。
  * [Scalekit](https://scalekit.com) - 面向 B2B SaaS 的企业级 SSO(SAML、OIDC)、SCIM 用户开通与社交登录。免费层包含 100 万月活用户、100 个组织、1 个 SSO 连接和 1 个 SCIM 连接。
  * [Hexclave](https://stack-auth.com) - 不难用的开源身份认证。开发者最友好的方案,五分钟即可上手。可免费自托管,也提供托管 SaaS 版本,含 10k 月活用户免费额度。
  * [Stytch](https://www.stytch.com/) - 为身份认证与欺诈防护提供 API 和 SDK 的一体化平台。免费版包含 10,000 月活用户、无限组织、5 个 SSO 或 SCIM 连接和 1,000 个 M2M 令牌。
  * [SuperTokens](https://supertokens.com/) - 原生集成进你应用的开源用户认证 - 让你在快速上手的同时掌控用户与开发者体验。最多 5000 月活用户免费。
  * [Unkey](https://www.unkey.com/) - 开源的 API 密钥管理与限流平台。每月最多 100,000 次请求和 100 个活跃 API 密钥免费,可完整使用密钥创建、吊销与限流能力。
  * [WorkOS](https://workos.com/) - 最多 100 万月活用户的免费用户管理与身份认证。支持邮箱 + 密码、社交登录、Magic Auth、MFA 等。
  * [ZITADEL Cloud](https://zitadel.com) - 为你工作的开箱即用用户与访问管理,并支持多租户(B2B)场景。每月最多 25,000 次认证请求免费,且包含所有安全功能(OTP、无密码、策略等无需付费)。


**[⬆️ 返回顶部](#table-of-contents)**

## 移动应用分发与反馈

  * [Appho.st](https://appho.st) - 移动应用托管平台。免费方案包含五个应用、每月 50 次下载,以及最大 100 MB 的文件。
  * [BetaLobby](https://betalobby.com) - 面向 Android 开发者的封闭测试平台,把 Google Play 预发布版本分发给 16 名开发者的团队、验证安装情况,并跟踪 14 天每日签到,以满足生产上线所需的 12 名测试者要求。免费,无付费方案。
  * [Diawi](https://www.diawi.com) - 将 iOS 与 Android 应用直接部署到设备。免费方案:应用上传、密码保护链接、1 天有效期、十次安装。
  * [GetUpdraft](https://www.getupdraft.com) - 分发移动应用用于测试。免费方案包含一个应用项目、三个应用版本、500 MB 存储,以及每月 100 次应用安装。
  * [InstallOnAir](https://www.installonair.com) - 通过空中下发方式分发 iOS 与 Android 应用。免费方案:无限上传、私有链接、游客 2 天有效期、注册用户 60 天。
  * [Loadly](https://loadly.io) - iOS 与 Android Beta 应用分发服务,提供完全免费的服务,包含无限下载、高速下载和无限上传。
  * [DistApp](https://distapp.app) - 管理并分发 Android、iOS 与桌面应用。适合测试人员或自行分发。可免费试用 2 个应用、1 个组织、100 MB 存储且下载不限,或者自行自托管。
  * [WishKit](https://www.wishkit.io) - 面向 iOS 和 Web 应用的应用内功能需求与反馈看板,用户可提交功能建议并投票。永久免费方案无需绑卡:1 个项目、iOS 与 Web SDK、无限用户,展示前 5 条功能需求。

**[⬆️ 返回顶部](#table-of-contents)**

## 管理系统

  * [bitnami.com](https://bitnami.com/) - 在 IaaS 上部署预置应用。1 个 AWS 微型实例的免费管理
  * [Esper](https://esper.io) - 面向 Android 设备的 MDM 与 MAM,并带 DevOps。100 台设备免费,含一个用户许可证和 25 MB 应用存储。
  * [jamf.com](https://www.jamf.com/) -  面向 iPad、iPhone 和 Mac 的设备管理,三台设备免费
  * [Miradore](https://miradore.com) - 设备管理服务。随时掌握你的设备集群状态并免费保护不限数量的设备。免费方案提供基础功能。
  * [ploi.io](https://ploi.io/) - 服务器管理工具,轻松管理与部署你的服务器和站点。一台服务器免费。
  * [runcloud.io](https://runcloud.io/) - 主要面向 PHP 项目的服务器管理。最多一台服务器免费。
  * [serveravatar.com](https://serveravatar.com) - 管理与监控基于 PHP 的 Web 服务器,配置自动化。一台服务器免费。
  * [xcloud.host](https://xcloud.host) - 界面友好的服务器管理与部署平台。提供免费层,支持一台服务器。

**[⬆️ 返回顶部](#table-of-contents)**

## 消息与流处理

  * [Ably](https://www.ably.com/) - 具备在线状态、持久化与可靠送达保障的实时消息服务。免费方案包含每月 3m 条消息、100 个峰值连接和 100 个峰值频道。
  * [cloudamqp.com](https://www.cloudamqp.com/) - RabbitMQ 即服务。Little Lemur 方案:每月最多 100 万条消息、最多 20 个并发连接、最多 100 个队列、最多 10,000 条排队消息、多个节点分布于不同可用区
  * [courier.com](https://www.courier.com/) - 统一的推送、应用内、邮件、聊天、SMS 及其他消息渠道 API,支持模板管理等其他特性。免费方案包含每月 10,000 条消息。
  * [EMQX Serverless](https://www.emqx.com/en/cloud/serverless-mqtt) - 数秒即可获得的可扩展且安全的 serverless MQTT 代理。永久免费每月 100 万会话分钟(无需信用卡)。
  * [Engage](https://engage.so/) - 面向 SaaS 的一体化客户互动与自动化工具(邮件、推送、SMS、产品引导、横幅等)。每月最多 1,000 活跃用户免费。
  * [GravEx Chat](https://chat.gravex.app/en/) - 适用于 Web、Android、iOS 等任意客户端的免费聊天 sdk。创建 API 密钥并连同 [llms.txt](https://chat.gravex.app/en/llms.txt) 交给你自己的 Agent(Claude、Codex...),即可获得服务于你产品的即时通讯能力。就是这么简单。
  * [HiveMQ](https://www.hivemq.com/mqtt-cloud-broker/) - 将你的 MQTT 设备连接到云原生 IoT 消息代理。最多 100 台设备永久免费连接(无需信用卡)。
  * [httpSMS](https://httpsms.com) - 把你的 Android 手机当作 SMS 网关来收发短信。每月最多 200 条消息免费收发。
  * [knock.app](https://knock.app) - 面向开发者的通知基础设施。一次 API 调用即可发送到应用内、邮件、SMS、Slack 和推送等多个渠道。免费方案包含每月 10,000 条消息。
  * [notifysphere.net](https://notifysphere.net/) - 面向 SaaS 的一体化客户互动与自动化工具(推送通知、whatsapp 消息、helpdesk、追踪链接与事件跟踪)。每月最多 1,000 活跃用户免费。
  * [Novu.co](https://novu.co) - 面向开发者的开源通知基础设施。用简单的组件和 API 在一处管理所有通信渠道:邮件、SMS、Direct、应用内和推送。免费方案包含每月 30,000 条通知,保留 90 天。
  * [ntail.io](https://ntail.io/) - Serverless 的 Apache Kafka 流处理服务。免费方案包含入口 200 KiB/s、出口 400 KiB/s、1 天保留期以及最多 10 个 topic。无需绑卡且没有时间限制。
  * [Pingram.io](https://www.pingram.io/) - 5 分钟搭好通信基础设施。免费层包含:100 条 SMS 与通话、3000 封邮件、推送、Slack、MS Teams、WhatsApp 等。
  * [Pocket Alert](https://pocketalert.app) - 向你的 iOS 和 Android 设备发送推送通知。通过 API 或 Webhook 轻松集成,并对告警保持完全掌控。免费方案:每天向 1 台设备、1 个应用发送 50 条消息。
  * [pubnub.com](https://www.pubnub.com/) - 每月 100 万笔事务的 Swift、Kotlin 和 React 消息服务。一笔事务可包含多条消息。
  * [pusher.com](https://pusher.com/) - 实时消息服务。最多 100 个并发连接和每天 200,000 条消息免费
  * [scaledrone.com](https://www.scaledrone.com/) - 实时消息服务。最多 20 个并发连接和每天 100,000 个事件免费
  * [SMSGate](https://sms-gate.app) - Android™ 短信网关,通过云端路由让你的设备收发 SMS 消息。云服务完全免费(当日消息量超过 10,000 条时建议开启通知,以便为所有用户保持服务质量)。
  * [SuprSend](https://www.suprsend.com/) - SuprSend 是通知基础设施,以 API 优先的方式简化你的产品通知。通过单一通知 API 在多渠道创建并投递事务、定时与互动通知。免费方案每月可获得 10,000 条通知,其中包含摘要、批处理、多渠道、偏好设置、租户、广播等不同的工作流节点。
  * [synadia.com](https://synadia.com/ngs) - [NATS.io](https://nats.io) 即服务。覆盖全球,支持 AWS、GCP 和 Azure。永久免费,消息大小 4k、50 个活跃连接,以及每月 5GB 数据。
  * [textbee.dev](https://textbee.dev) - 开源 Android SMS 网关。通过 REST API 和 webhook,使用你自己的 Android 设备收发短信。每月最多 300 条消息免费收发。
  * [webpushr](https://www.webpushr.com/) - Web 推送通知 - 最多 10k 订阅者免费,推送通知不限,浏览器内消息
  * [vask](https://vask.dev) - 实时消息服务,与 Pusher 兼容。Dev 层仅限本地开发并且免费,包含 100 个并发连接、每月 1,000,000 次广播、无限的客户端事件、32kb 消息大小。

**[⬆️ 返回顶部](#table-of-contents)**

## 日志管理

  * [bugfender.com](https://bugfender.com/) - 每天最多 100k 行日志免费,保留 24 小时
  * [log.dog](https://log.dog/) - LogDog 是一个带有 Web 界面的远程调试/日志 SDK(iOS 和 Android)。实时捕获全部日志、请求与事件并支持拦截。每月最多 100MB 日志免费
  * [logflare.app](https://logflare.app/) - 每个应用每月最多 12,960,000 条记录免费,保留 3 天
  * [Better Stack Logs](https://betterstack.com/log-management) - 基于 ClickHouse、兼容 SQL 的日志管理。免费方案包含 3 GB 日志,保留三天。
  * [logzab.com](https://logzab.com/) - 审计跟踪管理系统。每月 1,000 条用户活动日志免费、1 个月保留期,最多 5 个项目。
  * [ManageEngine Log360 Cloud](https://www.manageengine.com/cloud-siem/) - 由 Manage Engine 驱动的日志管理服务。免费方案提供 50 GB 存储,15 天存储保留期和 7 天检索。
  * [openobserve.ai](https://openobserve.ai/) - 每月 200 GB 数据摄入免费,保留 15 天
  * [Smart Grow Logs](https://logs.smart-grow.app/) - 集中式日志管理平台,支持端到端加密、实时告警和多平台 SDK。免费层包含每天最多 3.000 条日志。

**[⬆️ 返回顶部](#table-of-contents)**

## 翻译管理

  * [AutoLocalise.com](https://www.autolocalise.com/) - 无需管理翻译文件即可即时本地化。每月最多 10,000 字符免费,语言不限。
  * [crowdin.com](https://crowdin.com/) - 为开源项目提供无限项目、无限字符串和协作者
  * [Free PO editor](https://pofile.net/free-po-editor) - 面向所有人免费
  * [Lingo.dev](https://lingo.dev) - 面向 Web 与移动本地化的开源 AI 命令行工具。自带 LLM,或每月通过 Lingo.dev 托管的本地化引擎使用 10,000 个免费词。
  * [lingohub.com](https://lingohub.com/) - 最多 3 个用户免费,开源项目永久免费
  * [Localhero.ai](https://localhero.ai) - 在每个 pull request 上自动进行符合品牌的翻译,支持术语表和翻译记忆。1 个项目免费,每月 250 个翻译额度(约 4,000 词)。
  * [localazy.com](https://localazy.com) - 1000 条源语言字符串免费,语言不限、贡献者不限,另有初创与开源优惠
  * [Localit](https://localit.io) - 快速、开发者友好的本地化平台,提供无缝且免费的 GitHub/GitLab 集成、AI 辅助与人工翻译,以及慷慨的免费方案(包含 2 个用户、500 个 key 和无限项目)。
  * [localizely.com](https://localizely.com/) - 开源项目免费
  * [Loco](https://localise.biz/) - 最多 2000 条翻译免费,翻译者不限,每个项目十种语言,每个项目 1000 个可翻译资源
  * [POEditor](https://poeditor.com/) - 最多 1000 条字符串免费
  * [SimpleLocalize](https://simplelocalize.io/) - 最多 100 个翻译 key 免费,字符串不限、语言不限,另有初创优惠
  * [Texterify](https://texterify.com/) - 单个用户免费
  * [Tolgee](https://tolgee.io) - SaaS 免费版翻译量有限,自托管版本永久免费
  * [transifex.com](https://www.transifex.com/) - 开源项目免费

**[⬆️ 返回顶部](#table-of-contents)**

## 监控

  * [12happy](https://www.12hpy.com/) - 免费的产品运行时间服务监控,附带状态页。提供 iOS 和 Android 双平台应用,支持通过 Slack、Telegram 和电子邮件发送通知。监控节点遍布多地。免费方案包含 50 个监控项,每 5 分钟检查一次。
  * [Uptimeify](https://uptimeify.io/status-pages) - 永久免费的状态页,支持自定义域名、订阅者(邮件、Slack、Teams、Webhook 和 RSS)以及附带事后复盘的维护公告。完全托管于欧盟境内。 
  * [Pingzen](https://pingzen.dev) - 免费运行时间与 API 监控,最多 55 个监控项,1 分钟检查间隔,即时告警。
  * [Pingzo](https://www.pingzoapp.com) - 免费层提供 1 个运行时间/API 监控项,15 分钟检查间隔,即时邮件告警。
  * [Accesserty Pulse](https://accesserty.com/en/pulse) - Accesserty Pulse 监控线上网站的交互信号和可检测的无障碍风险。所有人可用免费方案,并提供 14 天 Pro 试用。
  * [AlertKick](https://www.alertkick.com) - 服务器安全(Linux 的 eBPF 代理)、运行时间监控、值班告警/状态页合为一体。免费层包含 10 个运行时间监控项和心跳检测,5 分钟检查间隔,7 天数据保留。
  * [assertible.com](https://assertible.com) - 自动化 API 测试与监控。为团队和个人提供免费方案。
  * [Better Stack](https://betterstack.com/better-uptime) - 运行时间监控、事件管理、值班排班/告警和状态页集于一体。免费方案包含 10 个监控项,3 分钟检查频率,并提供状态页。
  * [bleemeo.com](https://bleemeo.com) - 3 台服务器免费,5 个运行时间监控,无限用户,无限仪表盘,无限告警规则。
  * [checklyhq.com](https://checklyhq.com) - 面向开发者的开源端到端/合成监控与深度 API 监控。免费方案含 1 个用户和 1 万次 API 与网络/1500 次浏览器检查运行。
  * [Checkmeup](https://checkmeup.net)  - Cron、运行时间、SSL、域名、端口和 DNS 监控,附带状态页。10 个监控项免费,5 分钟检查,无需银行卡。
  * [Core Web Vitals History](https://punits.dev/core-web-vitals-historical/) - 查询某个 URL 或网站的核心网页指标(Core Web Vitals)历史记录。
  * [cronalive.com](https://cronalive.com) - 面向 cron 任务的心跳监控,外加 HTTP 运行时间和 TLS 到期检查,并提供一个可从调度器自动生成检查项的 Laravel 包。免费层包含 10 个检查项,HTTP 间隔最短 5 分钟,30 天历史,每月 5 万次 ping。
  * [cronitor.io](https://cronitor.io/) - 面向 cron 任务、网站、API 等的性能洞察与运行时间监控。免费层含 5 个监控项。
  * [watchcron.com](https://watchcron.com) - Cron 任务监控,支持心跳 ping 与告警。免费层最多 5 个监控项并提供邮件通知。
  * [datadoghq.com](https://www.datadoghq.com/) - 最多 5 个节点免费
  * [DeadBro](https://www.deadbro.com) - 按请求计费的 Rails APM:实时追踪、慢 SQL、N+1 检测和错误追踪。每月 5 万次请求永久免费,7 天数据保留,1 个应用,1 个运行时间检查,并提供邮件告警。无需信用卡。
  * [deadmanssnitch.com](https://deadmanssnitch.com/) - 面向 cron 任务的监控。1 个免费 snitch(监控项),推荐他人注册可获得更多
  * [downtimemonkey.com](https://downtimemonkey.com/) - 60 个运行时间监控,5 分钟间隔。支持电子邮件、Slack 告警。
  * [drumbeats.io](https://drumbeats.io/) - Cron、心跳和运行时间监控,附带事件管理和状态页。最多 50 个监控项免费,1 分钟间隔,团队成员席位无限。
  * [economize.cloud](https://economize.cloud) - Economize 通过整理云资源来优化并报告成本,帮助你弄清云基础设施开销。每月在 Google Cloud Platform 上消费最多 5,000 美元免费。
  * [fivenines.io](https://fivenines.io/) - Linux 服务器监控,带实时仪表盘和告警 - 最多 5 台被监控服务器以 60 秒间隔采集,永久免费。无需信用卡。
  * [FlareWarden](https://flarewarden.com) - 运行时间、内容、依赖和 SSL 监控,支持多区域验证和状态页。免费方案包含 15 个监控项、5 分钟检查和 90 天历史。
  * [Gairė](https://gaire.lt/en) - 面向研究的网页变更监控、价格变动、缺货/有货监控。免费方案最多 10 个页面,每小时检查一次,支持短信、邮件、Webhook 告警以及 Slack/Discord/Telegram 集成。无需银行卡。
  * [Grafana Cloud](https://grafana.com/products/cloud/) - Grafana Cloud 是一个可组合的可观测性平台,将指标和日志与 Grafana 集成。免费:3 个用户,10 个仪表盘,100 个告警,Prometheus 和 Graphite 指标存储(10,000 个序列,14 天保留),Loki 日志存储(50 GB 日志,14 天保留)
  * [healthchecks.io](https://healthchecks.io) - 监控你的 cron 任务和后台任务。最多 20 个检查项免费。
  * [hypermonitors.com](https://hypermonitors.com) - 从三个不同位置(ZH - NYC - SG)监控你的基础设施,每次宕机都会由第 2 个位置复核后才发出告警。5 个监控项和 5 分钟检查,永久免费。
  * [incidenthub.cloud](https://incidenthub.cloud/) - 云和 SaaS 状态页聚合器 - 20 个监控项和 2 个通知渠道(Slack 和 Discord)永久免费。
  * [inspector.dev](https://www.inspector.dev) - 一分钟内即可获得完整的实时监控仪表盘,并提供永久免费层。
  * [instatus.com](https://instatus.com) - 10 秒内创建一个美观的状态页。永久免费,订阅者和团队数量不限。
  * [isitdownstatus.com](https://isitdownstatus.com) – 免费公开 JSON API,返回 500 多个热门服务(GitHub、Stripe、AWS 等)的实时状态。无需认证,启用 CORS。
  * [LastPing](https://lastping.dev) - 面向 AI 智能体、cron 任务和 CI 的死人开关(dead man's switch)。个人用户免费,监控项和通知目标不限。让 AI 智能体为一切(包括其自身)构建监控。
  * [linkok.com](https://linkok.com) - 在线失效链接检查器,100 页以内的小型网站免费,开源项目完全免费。
  * [loader.io](https://loader.io/) - 免费负载测试工具,存在使用限制
  * [LogFunnel](https://logfunnel.com) - 面向应用和后台任务的事件追踪与告警。免费方案:每月 3,000 个事件,7 天历史,1 个告警渠道(Slack、Discord、Telegram 或 webhook),7 天漏斗分析。
  * [MarionetteOps.com](https://www.marionetteops.com/) - 服务器监控、公开状态页和服务运行时间监控。
  * [Middleware.io](https://middleware.io/) -  Middleware 可观测性平台为你的应用和技术栈提供完整可见性,助你大规模监控与诊断问题。为开发者社区提供永久免费方案,允许监控最多 100 万条日志事件,基础设施监控与 APM 最多 2 台主机。
  * [Monitorable](https://monitorable.io) - 面向 Linux(裸机、虚拟机、LXC)的服务器健康监控:主机与 Docker 指标、systemd 服务和 SMART 磁盘健康,带告警和 OpenTelemetry Collector 代理。3 台服务器免费,无需银行卡。
  * [MonitorMonk](https://monitormonk.com) - 极简运行时间监控,搭配美观的状态页。永久免费方案为 10 个网站或 API 端点提供 HTTPS、关键词、SSL 和响应时间监控,并提供 2 个仪表盘/状态页。
  * [netdata.cloud](https://www.netdata.cloud/) - Netdata 是一个采集实时指标的开源工具。它是一款不断成长的产品,也可以在 GitHub 上找到!
  * [newrelic.com](https://www.newrelic.com) - New Relic 可观测性平台旨在帮助工程师打造更完美的软件。从单体应用到无服务器,你可以对一切进行插桩,然后分析、排障并优化整个软件栈。免费层提供每月 100GB 的免费数据摄取,1 个拥有完全访问权限的免费用户,以及数量不限的免费初级用户。
  * [OnlineOrNot.com](https://onlineornot.com/) - OnlineOrNot 提供网站和 API 的运行时间监控,以及 cron 任务和定时任务的监控。还提供状态页。前 5 个 3 分钟间隔的检查免费。免费层通过 Slack、Discord 和电子邮件发送告警。
  * [OntarioNet.ca CN Test](https://cntest.ontarionet.ca) - 检查网站是否被中国防火长城(Great Firewall)屏蔽。通过比较中国境内服务器与美国服务器检测到的 DNS 解析结果和 ASN 信息来识别 DNS 污染。
  * [OpenUptime](https://openuptime.app) - 托管的运行时间监控与状态页。免费层包含 3 个活动监控项、5 分钟检查间隔、每月 26,000 次检查和 100 封邮件,以及 30 天检查历史。
  * [pagecrawl.io](https://pagecrawl.io/) -  监控网站变更,最多 6 个监控项每日检查,免费。
  * [pagertree.com](https://pagertree.com/) - 简洁的告警与值班管理界面。最多 5 个用户免费。
  * [phare.io](https://phare.io/) - 运行时间监控免费,项目数量不限、状态页数量不限,每月最多 100,000 个事件。
  * [pingbreak.com](https://pingbreak.com/) - 现代化运行时间监控服务。检查无限数量的 URL,并通过 Discord、Slack 或电子邮件接收宕机通知。
  * [Pingmeter.com](https://pingmeter.com/) - 5 个运行时间监控,10 分钟间隔。可监控 SSH、HTTP、HTTPS 及任意自定义 TCP 端口。
  * [pingpong.one](https://pingpong.one/) - 带监控的高级状态页平台。免费层包含一个带 SSL 子域名的公开可定制状态页。开源项目和非营利组织可免费使用 Pro 方案。
  * [PingWise](https://pingwise.com/) - 基于多数仲裁(quorum)的运行时间监控,使用分布在 6 大洲的 15 个探测节点。按积分计费,每月提供 650,000 次免费检查(相当于 75 个监控项以 5 分钟间隔检查)。无需信用卡,用户数不限。
  * [Prismix](https://prismix.dev) - 免费 REST API(GET /api/v1/statuses),返回 75 多个 AI 服务(包括 OpenAI、Anthropic、Gemini、Mistral 等)的实时运行状态。无需认证。[提供免费层,Pro 版每月 10 美元]
  * [Pulsetic](https://pulsetic.com) - 包含 10 个监控项、6 个月运行时间/日志历史、无限状态页和自定义域名!永久免费且邮件告警不限数量。无需信用卡。
  * [RealUptime](https://realuptime.io) - 来自 4 个区域、每 3 分钟一次的运行时间检查,附带可容纳 100 个订阅者的公开状态页,并提供 API、CLI、Terraform 和 MCP 访问。10 个监控项免费,允许商用,无需银行卡。
  * [Relvato](https://www.relvato.com) - 持续网站监控 - Relvato 在每次代码更新后重新检查你网站的所有关键指标(性能、关键用户旅程、视觉设计、安全、SEO、法律合规、无障碍等)。单站点免费,无需银行卡。同时提供 MCP。
  * [robusta.dev](https://home.robusta.dev/) - 基于 Prometheus 的强大 Kubernetes 监控。自带 Prometheus 或安装一体化套件。免费层最多包含 20 个 Kubernetes 节点。通过 Slack、Microsoft Teams、Discord 等发送告警。与 PagerDuty、OpsGenie、VictorOps、DataDog 及众多其他工具集成。
  * [Runframe](https://runframe.io/) - 值班告警、事件管理和公开/私有状态页。免费方案最多包含 5 个用户、1 个团队、1 个值班排班、基础状态页、事件生命周期以及 Slack 原生事件响应。
  * [SearchVitals](https://searchvitals.com) - 实时核心网页指标(INP/LCP/CLS)诊断、运行时间监控和爬虫访问测试。免费方案包含 5 个运行时间检查(10 分钟间隔)和免费在线审计工具。
  * [Servervana](https://servervana.com) - 支持大型项目和团队的高级运行时间监控。提供 HTTP 监控、基于浏览器的监控、DNS 监控、域名监控、状态页等。免费层包含 10 个 HTTP 监控项、1 个 DNS 监控项和 1 个状态页。
  * [Simple Observability](https://simpleobservability.com) - 在统一平台上进行强大的服务器监控,支持指标和日志,无配置复杂度。单台服务器免费。
  * [sitesure.net](https://sitesure.net) - 网站和 cron 监控 - 2 个监控项免费
  * [skylight.io](https://www.skylight.io/) - 前 100,000 次请求免费(仅限 Rails)
  * [statuscake.com](https://www.statuscake.com/) - 网站监控,测试数量不限但免费存在限制
  * [statusgator.com](https://statusgator.com/) - 状态页监控,3 个监控项免费
  * [superlog.sh](https://superlog.sh/) - 开源的 OpenTelemetry 可观测性(追踪、日志和指标),并支持 AI 智能体事件调查。免费层包含每月 100 万 span、500 万条日志和 1000 万个指标数据点,30 天保留,无需信用卡。完全开源,可自托管。
  * [SweetUptime](https://dicloud.net/sweetuptime-server-uptime-monitoring/) - 服务器监控、运行时间监控、DNS 与域名监控。免费监控 10 台服务器、10 个运行时间和 10 个域名。
  * [syagent.com](https://syagent.com/) - 非商业免费服务器监控服务,提供告警和指标。
  * [The Network Tools](https://thenetworktools.com) - 自动化的域名与网络基础设施监控:定时 DNS 健康检查、SSL 证书到期以及邮件安全(SPF/DKIM/DMARC)检查,附带公开 API 和 MCP 服务器。免费层包含 3 个被监控域名、webhook 和每分钟 100 次请求的 API。
  * [TrustComponent Monitoring](https://www.trustcomponent.com/en/products/monitoring) 提供 10 个免费监控项,支持每五分钟一次的 HTTP、ping 或 TCP 检查,以及 1 个托管状态页。
  * [UptimeObserver.com](https://uptimeobserver.com) - 获得 20 个运行时间监控项,5 分钟间隔,以及可定制的状态页 - 甚至可用于商业用途。畅享通过电子邮件和 Telegram 发送的无限实时通知。开始使用无需信用卡。
  * [uptimetoolbox.com](https://uptimetoolbox.com/) - 5 个网站免费监控,3 分钟间隔,公开状态页。
  * [Wachete](https://www.wachete.com) - 监控 5 个页面,每 24 小时检查一次。
  * [Watchgoose](https://watchgoose.com) - 面向定时任务、备份和后台作业的 Cron 任务与心跳监控及状态页,提供 MCP 服务器。免费层:10 个检查项,200 条 ping 日志,邮件/聊天/webhook 告警,无需信用卡。为符合条件的开源项目提供开源支持计划。
  * [Xitoring.com](https://xitoring.com/) - 运行时间监控:20 个免费,Linux 和 Windows Server 监控:5 个免费,状态页:1 个免费 - 移动应用、多渠道通知,还有更多!
  * [UptimeRobot](https://uptimerobot.com/) - 为个人项目提供免费运行时间监控。包含 50 个监控项,5 分钟检查间隔,支持 HTTP、ping、端口和关键词监控。
  * [Pingaroo](https://pingaroo.dev/) - 1 个网站,2 个 URL,15 分钟间隔的运行时间检查,SSL/DNS/域名检查,邮件告警,无需信用卡。
  * [ViewMend](https://viewmend.com/) - 网站变更监控:按计划检查你的页面,展示文本、布局和 SEO 字段中的变化,并提供前后对照并排视图。免费方案:1 个站点,3 个页面每日检查,1 个页面的运行时间监控,90 天历史,无需信用卡。

**[⬆️ 返回顶部](#table-of-contents)**

## 崩溃与异常处理

  * [Axiom](https://axiom.co/) - 最多存储 0.5 TB 日志,30 天保留。包含与 Vercel 等平台的集成,支持高级数据查询以及邮件/Discord 通知器。
  * [Bugsink](https://www.bugsink.com/) - 使用 Sentry SDK 的错误追踪。为 1 个用户提供免费托管方案,每月最多接收 15,000 个错误。也可免费自托管。
  * [bugsnag.com](https://www.bugsnag.com/) - 初始试用期结束后,每月最多 2,000 个错误免费
  * [CatchJS.com](https://catchjs.com/) - 带截图和点击轨迹的 JavaScript 错误追踪。开源项目免费。
  * [elmah.io](https://elmah.io/) - 面向 Web 开发者的错误日志与运行时间监控。为开源项目提供免费的小型企业订阅。
  * [Embrace](https://embrace.io/) - 移动应用监控。小团队免费,每年最多 100 万用户会话。
  * [Everframe](https://everframe.dev/) - Everframe 将缺陷追踪、崩溃收集、AI 分诊、报告者对话和看板集于一体的平台 - 适用于移动、Web、TV 和 Roku 应用。免费层包含每月 1,000 个活跃安装,缺陷与崩溃报告数量不限,应用和席位不限,全部 SDK,AI 分诊每月 50 份报告。
  * [exceptionless](https://exceptionless.com) - 实时错误、功能特性和日志报告等。每月 3,000 个事件/1 个用户免费。开源且易于自托管以无限制使用。
  * [GlitchTip](https://glitchtip.com/) - 简单、开源的错误追踪。兼容开源 Sentry SDK。每月 1,000 个事件免费,或可自托管且无限制
  * [honeybadger.io](https://www.honeybadger.io) - 异常、运行时间和 cron 监控。小团队和开源项目免费(每月 12,000 个错误)。
  * [Jam](https://jam.dev) - 一键生成对开发者友好的缺陷报告。免费方案,提交次数不限。
  * [measure.sh](https://measure.sh/) - 移动应用监控,支持错误、性能追踪和会话回放。每月 5 GB 数据免费。自托管则无限制。
  * [memfault.com](https://memfault.com) - 云设备可观测性与调试平台。为 [Nordic](https://app.memfault.com/register-nordic)、[NXP](https://app.memfault.com/register-nxp) 和 [Laird](https://app.memfault.com/register-laird) 设备提供 100 台免费设备。
  * [RealUptime Errors](https://realuptime.io/errors) - 兼容 Sentry SDK 的错误追踪。每月 10,000 个事件免费,14 天保留;超出上限后事件会被拒绝并计数,绝不计费。
  * [rollbar.com](https://rollbar.com/) - 异常与错误监控,免费方案每月 5,000 个错误,用户数不限,30 天数据保留
  * [Semaphr](https://semaphr.com) - 面向移动应用的免费一体化 kill switch(紧急开关)。
  * [sentry.io](https://sentry.io/) - Sentry 实时追踪应用异常,并提供小型免费方案。每月 5,000 个错误/1 个用户免费,自托管则使用不限
  * [Vinktar](https://vinktar.com/) - 错误追踪与产品分析合为一体,可由你的编码智能体通过 MCP 完成设置和查询。每月 100 万事件和 5 万个错误免费,无需银行卡。

**[⬆️ 返回顶部](#table-of-contents)**

## 搜索

  * [algolia.com](https://www.algolia.com/) - 托管搜索解决方案,具备容错拼写、相关性排序以及用于轻松构建搜索体验的 UI 库。免费 "Build" 方案包含 100 万条文档和每月 1 万次搜索。还免费提供[开发者文档搜索](https://docsearch.algolia.com/)。
  * [bonsai.io](https://bonsai.io/) - 1 GB 内存和 1 GB 存储免费
  * [searchly.com](https://www.searchly.com/) - 2 个索引和 20 MB 存储免费

**[⬆️ 返回顶部](#table-of-contents)**

## 教育与职业发展

  * [BylineCV](https://bylinecv.com/) - 表单式简历与求职信构建器,帮助你通过 ATS 筛选并在一处管理所有版本。核心简历构建、导出和存储永久免费,AI 功能有每日限额。
  * [Cisco Networking Academy](https://netacad.com/) - 提供与认证对齐的免费课程,涵盖网络安全、网络和 Python 等主题。
  * [CloudCertPrep](https://cloudcertprep.io) - 免费开源的 AWS 认证模拟考试,为 CLF-C02 提供 1,050 多道题目。 支持计时模拟考、按领域练习、间隔重复和学习进度追踪。
  * [CodeTrain](https://codetrain.ai) - AI 编程导师,基于你自己的代码库教学且绝不代写代码。免费层:每月 10 节浏览器内课程,Python/JS 在客户端运行,无需银行卡。
  * [DeepLearning.AI Short Courses](https://www.deeplearning.ai/short-courses/) - 由行业顶尖专家讲授的免费短课,在一小时或更短时间内动手体验最新的生成式 AI 工具与技术。
  * [DevOpsLesson](https://devopslesson.com/) - 免费 DevOps 教程、速查表、故障排查指南、学习路线图、面试准备以及 DevOps 工具:Dockerfile 检查器、K8S YAML 文件生成器、正则表达式测试器。
  * [DevNet Academy](https://devnet-academy.com/) - 面向 Cisco DevNet Expert / CCIE Automation 认证的免费自定进度培训。涵盖 Python Click 和 Flask-RESTx。
  * [Django-tutorial.dev](https://django-tutorial.dev) - 将 Django 作为首个框架学习的免费在线指南,并向用户撰写的文章提供免费 dofollow 反链。
  * [edX](https://www.edx.org/) - 提供超过 4,000 门免费在线课程,来自哈佛大学、麻省理工学院等 250 所顶尖院校,专注于计算机科学、工程和数据科学。
  * [Exercism](https://exercism.org) - 免费、开源的编程教育,覆盖 75 多种编程语言,并有人工导师指导。一家非营利组织。
  * [Free Professional Resume Templates & Editor](https://www.overleaf.com/latex/templates/tagged/cv) - 免费平台,汇集大量资深专业人士的简历模板,可完整克隆编辑并下载,针对 ATS 优化。
  * [FreeCodeCamp](https://www.freecodecamp.org/) - 开源平台,免费提供数据分析、信息安全、Web 开发等领域的课程与认证。
  * [Full Stack Open](https://fullstackopen.com/en/) - 大学水平的免费现代 Web 开发课程,涵盖 React、Node.js、GraphQL、TypeScript 等。完全在线、自定进度。
  * [Interactive CV](https://interactive-cv.com) - AI 驱动的简历构建器,支持实时编辑和 ATS 优化。免费层包含自动将简历转换为高级模板(Harvard、Europass)、PDF 导出、求职追踪器(职位洞察不限数量),以及带聊天/语音功能的简历分享。
  * [Khan Academy](https://www.khanacademy.org/computing/computer-programming) - 免费在线指南,学习基础与高级的 HTML/CSS、JavaScript 和 SQL。
  * [LabEx](https://labex.io) - 通过交互式实验和真实项目,培养 Linux、DevOps、网络安全、编程、数据科学等方面的技能。
  * [MIT OpenCourseWare](https://ocw.mit.edu/) - MIT 开放课件是麻省理工学院 2,500 多门课程教学资料的在线发布平台,向全球学习者和教育者免费分享知识。其 YouTube 频道见 [@mitocw](https://www.youtube.com/@mitocw/featured)
  * [Ralue](https://ralue.app) - 集中式职业档案同步,连接 LinkedIn、GitHub、Credly、WordPress 和 Jira,支持按职位分支简历、AI 岗位匹配、文档编辑助手、求职信,以及基于文档引擎的 PDF/Word 导出器(非画布式)。免费层包含 1 份无水印的在用简历、5 个模板和 AI 额度。
  * [Reactive Resume](https://rxresu.me) - 免费、开源的简历构建器,提供数十种模板。可导出为 PDF、DOCX,并提供可公开分享的简历链接(自愿选择)。
  * [Roadmap.sh](https://roadmap.sh) - 免费学习路线图,覆盖从区块链到 UX 设计的开发各领域。
  * [SharpSkill](https://sharpskill.dev/) - 技术面试准备平台的免费层,包含 20 种技术的速查表、抽认卡、测试和代码审查练习,以及按技术和国家公开的就职市场数据。
  * [TCM Academy Free Tier](https://tcm-sec.com/academy/tcm-academy-free-tier/) - 免费完整的六课程层级,为 IT 初学者提供超过 40 小时的培训。
  * [The Odin Project](https://www.theodinproject.com/) - 免费、开源的平台,课程专注于面向 Web 开发的 JavaScript 和 Ruby。
  * [W3Schools](https://www.w3schools.com/) - 提供 HTML、CSS、JavaScript 等 Web 开发技术的免费教程。
  * [WebTerm Learn](https://learn.webterm.app) - 在浏览器模拟终端中学习 Linux 终端、Git 和 Vim。全部 129 节课免费;每门课的第一节课无需注册账号。

**[⬆️ 返回顶部](#table-of-contents)**

## 电子邮件

  * [Unitpost](https://www.unitpost.com/) - AI 优先的事务性与营销邮件服务。免费额度:每月 5,000 封邮件、每天 200 封、10,000 个联系人、5 个域名。无需信用卡。提供 SDK、MCP 和 REST API。
  * [10minutemail](https://10minutemail.com) - 免费临时邮箱,用于测试。
  * [AhaSend](https://ahasend.com) - 事务性邮件服务,每月 1000 封免费,免费方案包含无限域名、团队成员、webhook 和消息路由。
  * [AliasMail](https://aliasmail.space/) - 注重隐私的邮件转发与别名服务,支持 HMAC-SHA256 签名 webhook 和自定义别名句柄。免费方案包含永久邮件转发、自定义别名和 webhook 集成,无需信用卡。
  * [addy.io](https://addy.io) - 开源匿名邮件转发,免费创建无限邮件别名
  * [anon.li Alias](https://anon.li/alias) - 开源匿名邮件别名/转发解决方案,支持 PGP 加密、回复功能,免费方案含 10 个随机别名和 1 个自定义别名,并提供开发者 API 与 CLI。
  * [Antideo](https://www.antideo.com) - 免费方案每小时 10 次 API 请求,用于邮箱验证、IP 和电话号码校验。无需信用卡。
  * [Anypost](https://anypost.com) - 事务性和群发邮件 API。每月 3,000 封免费,之后低至每 1000 封 8 美分
  * [Atomic Mail](https://atomicmail.ai) - 为 AI 智能体打造的邮箱,完全免费。支持程序化创建收件箱、自定义域名,以及基于开放 JMAP 标准(RFC 8620/8621)的完整收发功能;提供托管 MCP 服务器。是真正的邮箱服务,并非一次性/临时邮箱。
  * [automasend](https://automasend.com) - 自定义域名邮件转发至 Gmail、Outlook、Slack、Discord、Telegram、Microsoft Teams 及 HMAC-SHA256 webhook。免费方案包含 2 个自定义域名、无限别名、每月 1,000 封转发邮件和双向隐藏回复代理。
  * [Brevo](https://www.brevo.com/) - 每月 9,000 封邮件,每天 300 封免费
  * [Alias Email](https://alias.email) - 免费 10 个 Bump 邮箱地址,一个自定义域名
  * [Burnermail](https://burnermail.io/) - 免费 5 个一次性邮箱地址、1 个邮箱、7 天邮箱历史
  * [Buttondown](https://buttondown.com/) - 新闻简报服务。最多 100 个订阅者免费
  * [Canny Pigeons](https://cannypigeons.com/) - DMARC 监控平台,支持 DNS 漂移告警、IP 威胁情报和无限用户。首个域名免费——无需信用卡。
  * [Conduit](https://conduit.email/) - 将收到的邮件转换为 webhook,通过邮件触发你的 API。该服务完全免费。
  * [Contact.do](https://contact.do/) - 链接形式的联系表单(联系表单版的 bitly)
  * [debugmail.io](https://debugmail.io/) - 面向开发者的易用测试邮件服务器
  * [disban.io](https://disban.io/) - 保护用户注册免受一次性邮箱影响,或仅校验邮箱是否来自一次性服务。每月 2000 次免费检查额度,无需信用卡。
  * [dkimvalidator.com](https://dkimvalidator.com/) - 测试邮件的 DNS/SPF/DKIM/DMARC 设置是否正确,roundsphere.com 提供的免费服务
  * [DMARCmetric](https://dmarcmetric.com/) - DMARC 报告监控,支持命名发件来源、SPF/DKIM 对齐和通俗易懂的摘要。1 个域名免费:每月 10,000 条消息、30 天历史、邮件提醒,无需信用卡。
  * [DNSExit](https://dnsexit.com/) - 在你的域名下免费获得最多 2 个邮箱地址,附带 100MB 存储空间。支持 IMAP、POP3、SMTP、SPF/DKIM。
  * [DomainCanary](https://domaincanary.com) - DMARC 强制执行服务,保护你的域名免遭邮件伪造。首个域名免费,含 90 天报告详情和你自行发布的分步策略。
  * [eForward](https://eforward.com) - 自定义域名邮件转发。免费方案包含 1 个域名、1 个邮箱、10 个别名(全能别名也计入)、catch-all 兜底收取,以及从你的别名回复/发信(每天最多 5 个新收件人)。无需信用卡。
  * [Email Spam Tester](https://email-spam-tester.com/) - 测试邮件的技术部分、内容、链接权威性和总体得分。还可测试邮件落入的位置:收件箱、垃圾箱或促销。支持 Gmail、GMX、Yahoo、AOL 及其他邮件服务商的收件箱测试。免费使用,无需信用卡或注册。同时支持 API 和 MCP。
  * [EmailGuard](https://emailguard.lazrek.com/) - 通过简单 API 屏蔽一次性邮箱、捕捉拼写错误并验证 MX 记录。每月 100 次免费请求。
  * [EmailJS](https://www.emailjs.com/) - 这不是完整的邮件服务器;它只是一个邮件客户端,你可以直接从客户端发送邮件而无需暴露凭据,免费方案每月 200 次请求、2 个邮件模板、请求最大 50Kb、联系人历史受限。
  * [EmailLabs.io](https://emaillabs.io/en) - 每月最多免费发送 9,000 封邮件,每天最多 300 封。
  * [EmailQo Email Infrastructure Grader](https://emailqo.com/email-grader) - 免费邮件基础设施评分工具,检查 SPF、DKIM、DMARC 和邮件服务器配置。为任意域名打出百分制得分。无需注册。
  * [EmailOctopus](https://emailoctopus.com) - 最多 2,500 个订阅者,每月 10,000 封邮件免费
  * [Emailvalidation.io](https://emailvalidation.io) - 每月 100 次免费邮箱验证
  * [Emitlo](https://emitlo.com) - 每月 12,000 封邮件免费,Email API 和 SMTP,支持 SPF/DKIM/DMARC,无需信用卡。
  * [EtherealMail](https://ethereal.email) - Ethereal 是一个虚假 SMTP 服务,主要面向 Nodemailer 和 EmailEngine 用户(但不限于)。它是完全免费的反事务性邮件服务,消息永远不会实际投递。
  * [FlatInbox](https://flatinbox.com) - 在你自己的域名上提供免费商务邮箱:每月发送 500 封、接收 5,000 封,10 GB 存储,团队成员、地址和域名数量无限。无需信用卡。
  * [forwardemail.net](https://forwardemail.net) - 自定义域名免费邮件转发。用你的域名创建并转发无限数量的邮箱地址(**注意**:由于垃圾邮件问题,使用 .casa、.cf、.click、.email、.fit、.ga、.gdn、.gq、.lat、.loan、.london、.men、.ml、.pl、.rest、.ru、.tk、.top、.work 顶级域名需付费)
  * [FrostyVerify](https://frostyverify.com) - 邮箱验证,可通过 Web 应用、REST API 和 MCP 服务器使用,每月 1,000 次免费邮箱验证,无需信用卡
  * [Groundmail](https://groundmail.dev) - 事务性邮件 API 和 SMTP 中继。每月 3,000 封免费(每天 100 封),三个域名、三个智能体邮箱,包含收件邮件。 
  * [Imitate Email](https://imitate.email) - 用于在构建/QA 和 CI/CD 全流程中测试邮件功能的沙盒邮件服务器。免费账户每天可发 15 封邮件,永久有效。
  * [ImprovMX](https://improvmx.com) - 免费邮件转发。
  * [Inboxes App](https://inboxesapp.com) - 每天最多创建 3 个临时邮箱,用完后通过便捷的 Chrome 扩展删除。非常适合测试注册流程。
  * [inboxkitten.com](https://inboxkitten.com/) - 免费临时/一次性邮箱收件箱,邮件最多 3 天后自动删除。开源且可自托管。
  * [Is It Disposable](https://isitdisposable.com/) - 检测并屏蔽一次性邮箱地址。免费方案每月 250 次查询,无需信用卡。
  * [KaiMail](https://kaimail.net) - 支持 ARC/DKIM 签名的自定义域名邮件转发。免费方案包含 1 个域名、1 个邮箱、每月 300 封邮件,消息大小最大 1MB。还提供收信 webhook。有为开源项目准备的特别方案。
  * [mail-tester.com](https://www.mail-tester.com) - 测试邮件的 DNS/SPF/DKIM/DMARC 设置是否正确,每月 20 次免费。
  * [Mailpassed DMARC monitoring](https://mailpassed.com/monitor) - 一个用通俗语言解释 DMARC 报告的仪表盘。一个域名永久免费,可查看 30 天视图和 13 个月的报告历史,无需信用卡
  * [Maileroo](https://maileroo.com) - 面向开发者的 SMTP 中继和邮件 API。每月 5,000 封邮件、无限域名、免费邮箱验证、黑名单监控、邮件测试器等。
  * [mailcatcher.me](https://mailcatcher.me/) - 捕获邮件并通过 Web 界面展示。
  * [mailchannels.com](https://www.mailchannels.com) - 邮件 API,支持 REST API 和 SMTP 集成,每月最多 3,000 封免费。
  * [UserCheck](https://www.usercheck.com) - 防止用户使用临时邮箱地址注册,每小时 120 次请求(每月约 86,400 次)
  * [Maildroppa](https://maildroppa.com) - 最多 100 个订阅者,邮件数量和自动化功能均免费无限。
  * [MailerLite.com](https://www.mailerlite.com) - 每月 1,000 个订阅者,每月 12,000 封邮件免费
  * [MailerSend.com](https://www.mailersend.com) - 邮件 API、SMTP,事务性邮件每月 500 封免费,每天 100 次 API 请求
  * [mailinator.com](https://www.mailinator.com/) - 免费公共邮件系统,可使用任意你想要的收件箱
  * [Mailjet](https://www.mailjet.com/) - 每月 6,000 封邮件免费(每日发送上限 200 封)
  * [Mailkube](https://mailkube.com/) - 面向开发者的邮件基础设施,每月 4,000 封邮件免费,包含无限域名
  * [mailsac.com](https://mailsac.com) - 临时邮箱测试免费 API、免费公共邮箱托管、出站捕获、邮件转 Slack/websocket/webhook(每月 API 上限 1,500 次)
  * [Mailtrap.io](https://mailtrap.io/) - 邮件 API 和 SMTP,每月 4,000 封免费,每日限 150 封。邮件营销包含 500 个联系人和每月 1,500 封邮件。邮件沙盒包含每月 50 封测试邮件、一个沙盒,最多保存 10 封邮件。
  * [Mutant Mail](https://www.mutantmail.com/) - 免费 10 个邮件 ID、1 个域名、1 个邮箱。所有邮件 ID 共用单个邮箱。
  * [mxRaven](https://mxraven.com/) - 可编程收件邮件基础设施,支持 webhook、转发和自动回复路由,并提供持久化拉取式事件流,无需公网端点即可消费邮件。免费方案包含每月 1,000 个出站和 1,000 个入站任务、1 个工作区和 1 个域名。
  * [OneSignal](https://onesignal.com/) - 每月 10,000 封邮件,无需信用卡。
  * [Orbisearch](https://orbisearch.com) - 免费批量邮箱验证器,每天 100 次验证,无需注册。
  * [Parsio.io](https://parsio.io) - 免费邮件解析器(转发邮件、提取数据、发送到你的服务器)
  * [Pharos](https://pharos.email) - 面向开发者的事务性邮件 API 和 SMTP 中继服务。每月 3,000 封免费。
  * [Plunk](https://useplunk.com) - 每月 3K 封邮件免费
  * [Postmark](https://postmarkapp.com/) - 每月 100 封免费,DMARC 每周摘要不限数量。
  * [Proton Mail](https://proton.me/mail) -  免费安全邮箱服务提供商,内置端到端加密。1GB 免费存储。
  * [Reloop](https://reloop.sh) - 面向开发者的事务性邮件 API 和 SMTP。免费方案:每月 3,000 封邮件、每天 200 封、一个自定义域名和一个智能体收件箱。
  * [Resend](https://resend.com) - 面向开发者的事务性邮件 API。每月 3,000 封邮件、每天 100 封免费,三个自定义域名。
  * [SendBridge Mail Tester](https://sendbridge.com/mail-tester) — 免费邮件送达率测试,无需注册。生成一个唯一收件箱地址,然后分析 SPF、DKIM、DMARC、Rspamd 垃圾邮件得分、23+ 个 RBL 黑名单、反向 DNS 和内容质量。测试次数无限,数秒出结果,报告页面可分享。
  * [Sender](https://www.sender.net) - 每月最多 15,000 封邮件,最多 2,500 个订阅者
  * [Sendpulse](https://sendpulse.com) - 每月 500 个订阅者,每月 15,000 封邮件免费
  * [SendRaven](https://sendraven.ai) - SendRaven 为事务性邮件和智能体驱动对话提供邮件 API,包括入站回复和会话线程。免费方案包含每月 3,000 封出站邮件、无限联系人和入站回复,需要绑卡。
  * [SendStreak](https://www.sendstreak.com/) - 邮件框架即服务,为你自己的 SMTP 服务器(如 AWS、Maileroo、Gmail)添加模板、自动化、历史记录等功能。每天 100 封邮件免费,无时限。
  * [SimpleLogin](https://simplelogin.io/) - 开源、可自托管的邮件别名/转发解决方案。免费 10 个别名、无限流量、无限回复/发信。教育工作者(学生、研究人员等)免费。
  * [SMTPfast](https://smtpfa.st/) - SMTPfast 是面向开发者的简单邮件 API,免费方案包含每月 3,000 封邮件、1 个域名和 1,000 个联系人,无需信用卡。
  * [Substack](https://substack.com) - 无限量免费订阅的新闻简报服务。当你开始收费时再付费。
  * [Suped](https://www.suped.com/) - 用户友好的 DMARC 监控平台。免费方案覆盖一个域名,每月最多 1,000 封邮件。
  * [Sweego](https://www.sweego.io/) - 面向开发者的欧洲事务性邮件 API。每天 100 封免费。
  * [temp-mail.io](https://temp-mail.io) - 免费一次性临时邮箱服务,支持同时使用多个邮箱和转发
  * [Temp-Mail.org](https://temp-mail.org/en/) - 利用多种域名的临时/一次性邮箱生成工具。每次重新加载页面时邮箱地址都会刷新。完全免费,其服务不含任何付费定价。
  * [TempMailDetector.com](https://tempmaildetector.com/) - 每月最多免费验证 200 个邮箱,查看邮箱是否为临时邮箱。
  * [turboSMTP](https://serversmtp.com) - SMTP 中继服务,每天 200 封或每月 6000 封邮件免费,永久免费,无时限、无过期。Web API、SPF/DKIM 认证、抑制列表管理、1 个发送域名、2 个 API 密钥、2FA、工单和聊天支持,符合 GDPR。
  * [Tuta](https://tuta.com/) - 免费安全邮箱服务提供商,内置端到端加密,无广告、无跟踪。1GB 免费存储、一个日历(Tuta 也有[付费方案](https://tuta.com/pricing)。)。Tuta 还部分[开源](https://github.com/tutao/tutanota),因此你可以自托管。
  * [VaelMail](https://vaelmail.com) - 注重隐私的网页邮箱,采用确定性 16 位账户密钥,零手机验证。免费方案包含 50 MB 仅收信邮箱存储、无限子地址寻址和持久化的 @vael.pw 别名,无需信用卡。
  * [Verifalia](https://verifalia.com/email-verification-api) - 实时邮箱验证 API,支持信箱确认和一次性邮箱地址检测;每天 25 次免费邮箱验证。
  * [VerificarEmails](https://www.verificaremails.com/en/) - 邮箱验证服务,可通过表单逐个验证邮箱地址,也可在 AI 服务中通过表单、API 或 MCP 批量验证。无需注册即可免费使用。
  * [verimail.io](https://verimail.io/) - 批量和 API 邮箱验证服务。每月 100 次免费验证
  * [Waitlio](https://waitlio.com/) - 面向产品发布的等候名单管理软件。创建品牌化等候页面、收集并验证订阅邮箱、用标签和分析管理注册。免费方案包含每月 100 个订阅者、1 个等候名单和 API 访问。
  * [Wraps](https://wraps.dev) - 部署到你自己的 AWS 账户(SES)的邮件基础设施,附带仪表盘。直接向 AWS 支付发送费用。免费方案覆盖 1 个 AWS 账户、无限域名和联系人。
  * [ZeroSMTP](https://github.com/msgwing/ZeroSMTP) - msgwing.com 域名上的免费 SMTP 中继,每天最多 200 封邮件,无付费方案。仅从共享的 @msgwing.com 地址发送(不支持自定义域名)。提供 15 种语言的即用代码示例,以及 Windows Server/Linux/网络打印机配置指南。

**[⬆️ 返回顶部](#table-of-contents)**

## 功能开关管理平台

  * [Abby](https://www.tryabby.com) - 开源功能开关与 A/B 测试。代码即配置与全类型 TypeScript SDK。与 Next.js 和 React 等框架深度集成。慷慨的免费方案和低成本的扩容选项。
  * [ConfigCat](https://configcat.com) - ConfigCat 是以开发者为中心的功能开关服务,团队规模不限、支持出色、价格合理。免费方案最多 10 个开关、两个环境、1 个产品、每月 500 万次请求。
  * [Featureflip](https://featureflip.io/) - Featureflip 是功能齐全的功能开关平台,会通过提交自己的 pull request 移除失效开关。免费方案包含 10 个开关、2 个环境、1 个项目、3 个用户,无用量上限。
  * [Flagpool](https://www.flagpool.io/en/) - 注重简单易用的功能开关管理平台。免费方案包含每月最多创建 10 个新开关、无限请求和定向规则。
  * [Flagsmith](https://flagsmith.com) - 自信地发布功能;跨 Web、移动和服务器端应用管理功能开关。使用我们的托管 API、部署到你自己的私有云,或在本地运行。
  * [GrowthBook](https://growthbook.io) - 开源功能开关和 A/B 测试提供商,内置贝叶斯统计分析引擎。最多 3 个用户免费,功能开关和实验数量无限。
  * [Rollgate](https://rollgate.io) - 欧盟托管的功能开关管理,支持定时发布、即时回滚和 A/B 测试。包含 12 种 SDK。免费方案每月最多 50 万次 API 请求、无限开关、3 名团队成员,无需信用卡。
  * [Statsig](https://www.statsig.com) - 功能强大的平台,用于功能管理、A/B 测试、分析等。其慷慨的免费方案提供无限的席位、开关、实验和动态配置,支持每月最多 100 万个事件。


**[⬆️ 返回顶部](#table-of-contents)**

## 字体

  * [Befonts](https://befonts.com/) - 提供多款独特字体,可用于个人或商业用途。
  * [Bunny](https://fonts.bunny.net) - 注重隐私的 Google Fonts
  * [dafont](https://www.dafont.com/) - 本网站展示的字体归其作者所有,属于免费软件、共享软件、演示版本或公有领域。
  * [Everything Fonts](https://everythingfonts.com/) - 提供多种工具;@font-face、单位转换器、Font Hinter 和 Font Submitter。
  * [Font Squirrel](https://www.fontsquirrel.com/) - 授权商业使用的免费字体。精心挑选这些字体并以易用的形式呈现。
  * [FontGet](https://www.fontget.com/) - 提供多种可下载字体,并按标签整齐分类。
  * [fonts.xz.style](https://fonts.xz.style/) - 使用 CSS 向网站提供字体家族的免费开源服务。
  * [Fontsensei](https://fontsensei.com/) - 由用户打标签的开源 Google 字体。含 CJK(中文、日语、韩语)字体标签。
  * [Fontshare](https://www.fontshare.com/) - 一个免费字体服务。它是不断壮大的专业级字体合集,个人和商业用途 100% 免费。
  * [Google Fonts](https://fonts.google.com/) - 大量免费字体,可通过下载或链接到 Google 的 CDN 快速便捷地在网站上安装。

**[⬆️ 返回顶部](#table-of-contents)**

## 表单

  * [Backforms](https://backforms.com) - 多渠道无头表单后端,免费方案提供每月 300 条提交、垃圾邮件防护,以及通过 WhatsApp(BYOK)、Telegram、Discord 和邮件的即时提醒。
  * [BootForm](https://bootform.com/) - 面向构建者的表单后端。免费方案:每月 250 条提交,表单数量无限。邮件和 Discord 通知、蜜罐/CAPTCHA,以及供 AI 编码智能体创建和配置表单、管理提交的 MCP 服务器。
  * [FabForm](https://fabform.io/) - 面向智能开发者的表单后端平台。免费方案允许每月 250 条表单提交。友好的现代 GUI。与 Google Sheets、Airtable、Slack、邮件等集成。
  * [Feathery](https://feathery.io) - 强大且对开发者友好的表单构建器。构建注册与登录、用户引导、支付流程、复杂金融应用等。免费方案允许每月最多 250 条提交和五个活动表单。
  * [feedback.fish](https://feedback.fish/) - 免费方案允许共收集 25 条反馈提交。易于集成,提供 React 和 Vue 组件。
  * [FluidForms](https://fluidforms.ai/) - 具备 AI 驱动逻辑的表单构建器与后端。免费方案包含每月 100 份回复、无限表单(含 AI 创建的表单)、webhook 和嵌入。
  * [Form.taxi](https://form.taxi/) - HTML 表单提交端点。具备通知、垃圾邮件拦截和符合 GDPR 的数据处理。基础用量有免费方案。
  * [Formboost.app](https://formboost.app) - 开发者优先的表单后端,提供简单 HTTP 端点、每月 500 条免费提交、垃圾邮件防护、邮件通知,并内置 Slack、Discord 和 Telegram 集成。无需后端。
  * [Formcarry.com](https://formcarry.com) - HTTP POST 表单端点,免费方案允许每月 100 条提交。
  * [Formester.com](https://formester.com) - 在你的网站上分享和嵌入外观独特的表单——创建表单数量不限,功能不受方案限制。每月最多 100 条提交免费。
  * [Formgong](https://formgong.com/) - 面向需要联系表单等表单的生成式网站的多语言表单后端。免费方案:每月 250 条提交、邮件和 Telegram 通知。
  * [Forminit](https://forminit.com/) - 面向网站和应用的无头表单后端。免费方案包含每月 250 条提交、文件上传(100 MB 存储)、服务端验证和垃圾邮件防护。用 AI 对提交分类、用表单分析跟踪趋势,并通过邮件、Slack、Discord 或 webhook 自动发送通知。还包含条件工作流、Zapier 集成和 CSV 导出。
  * [FormKeep.com](https://www.formkeep.com/) - 无限表单,每月 50 条提交,具备垃圾邮件防护、邮件通知和可导出 HTML 的拖拽设计器。附加功能包括自定义字段规则、团队以及 Google Sheets、Slack、ActiveCampaign 和 Zapier 集成。
  * [Formkove](https://formkove.com/) - 面向 HTML 和 JS 表单的表单后端,具备 AI 垃圾过滤、蜜罐和 Turnstile 支持、邮件通知、CSV 导出和托管 MCP 服务器。免费方案包含每月 300 条提交,外加 AI 标签、路由和集成(Slack、Teams、Discord、Sheets、webhook 等)的 50 条提交试用。
  * [Form Plume](https://formplume.com) - Form Plume 是面向 HTML 和 JavaScript 表单的表单后端。一个端点即可获得垃圾过滤、邮件通知、文件上传、webhook 和整洁的收件箱。每月 500 条提交免费。
  * [Formlane](https://smallwerk.com/formlane) - Formlane 是面向静态网站、建站工具或 AI 构建应用的表单后端。一个端点即可获得带回复地址的邮件通知、无需 captcha 的垃圾过滤和 CSV 导出。所有提交存储在法兰克福。免费方案:每月 250 条提交,非试用。
  * [formlets.com](https://formlets.com/) - 在线表单,单页表单每月数量无限、每月 100 条提交、邮件通知。
  * [forms.app](https://forms.app/) - 创建具备条件逻辑、自动计分器和 AI 等强大功能的在线表单。免费方案可收集最多 100 份回复,可将表单嵌入网站或通过链接使用。
  * [formspark.io](https://formspark.io/) - 表单转邮件服务,免费方案允许无限表单、每月 250 条提交,并由客户协助团队提供支持。
  * [Formspree.io](https://formspree.io/) - 使用 HTTP POST 请求发送邮件。免费方案限制每个表单每月 50 条提交。
  * [Formsubmit.co](https://formsubmit.co/) - 为你的 HTML 表单提供的简单表单端点。永久免费。无需注册。
  * [FormTango](https://formtango.com) - 面向静态站点和 AI 构建应用的表单后端。免费方案:每月 100 条提交、无限表单、垃圾过滤和邮件通知。端点可通过 API 创建,无需账户。
  * [Formware.io](https://formware.io/) - 无需编程知识,几秒钟内创建完全响应式且引人入胜的表单,并免费收集无限回复!
  * [HeroTofu.com](https://herotofu.com/) - 具备机器人检测和加密归档的表单后端。通过 UI 将提交转发到邮件、Slack 或 Zapier。使用你自己的前端。无需服务器代码。免费方案提供无限表单和每月 100 条提交。
  * [HeyForm.net](https://heyform.net/) - 拖拽式在线表单构建器。免费方案允许创建无限表单并收集无限提交。附带预建模板、反垃圾功能和 100MB 文件存储。
  * [Jotform.com](https://jotform.com/) - 免费在线创建表单、收集提交、接受付款,并通过内置电子签名完成文档签署。免费方案包含 5 个表单、每月 100 条提交、10 份电子签名文档、10 条付款提交等。
  * [Kwes.io](https://kwesforms.com/) - 功能丰富的表单端点,与静态网站配合出色。免费方案包含最多 1 个网站、每月最多 50 条提交。
  * [Lucid Forms](https://lucidforms.co/) - 面向网站的表单端点。为任何 HTML、JS 框架或无代码网站添加可用的联系表单,无需构建后端。免费方案包含每月 250 条提交、邮件通知、智能垃圾过滤和 Google Sheets 集成。
  * [Makeform](https://www.makeform.ai/) - 基于聊天的表单构建器。表单和提交数量无限的免费表单构建器。99% 的功能免费,包括添加 logo、条件逻辑、文件上传、收款、集成和 webhook。Pro 方案(每月 $19)可移除 Makeform 品牌标识,并支持自定义域名和团队功能。Business 方案(每月 $59)支持 RBAC、邮箱验证和单点登录(SSO)。
  * [Nisuform](https://nisuform.com) - 面向任何网站的简单、易用且安全的表单后端,拥有漂亮的表单模板和直观的表单构建器。通过 MCP 支持 AI。免费方案包含 100 条免费提交、垃圾防护和 Turnstile。
  * [Pageclip](https://pageclip.co/) - 免费方案允许一个站点、一个表单和每月 1,000 条提交。
  * [SimplePDF.eu](https://simplepdf.eu/embed) - 在你的网站上嵌入 PDF 编辑器,将任意 PDF 变为可填写表单。免费方案允许无限 PDF,每个 PDF 三个提交。
  * [smartforms.dev](https://smartforms.dev/) - 强大且易用的网站表单后端,永久免费方案允许每月 50 条提交、250MB 文件存储、Zapier 集成、CSV/JSON 导出、自定义重定向、自定义响应页面、Telegram 和 Slack 机器人、单封邮件通知。
  * [staticforms.dev](https://www.staticforms.dev/) - 免费轻松集成 HTML 表单,无需任何服务器端代码。用户提交表单后,包含表单内容的邮件将发送到你注册的地址。
  * [Survicate](https://survicate.com/) - 用一个工具从所有来源收集反馈并发送跟进调查。用 AI 自动分析反馈并提取洞察。免费邮件、网站、产品内或移动端调查、AI 调查创建器和每月 25 份回复。
  * [Tally.so](https://tally.so/) - 99% 的功能均免费。免费方案让你拥有:无限表单、无限提交、邮件通知、表单逻辑、收款、文件上传、自定义感谢页面等更多功能。
  * [Typeform.com](https://www.typeform.com/) - 在网站上嵌入设计精美的表单。免费方案每个表单仅限十个字段和每月 100 份回复。
  * [Vidhook](https://vidhook.io/) - 用高回复率的愉悦调查收集反馈。免费方案包含 1 个活动调查、每个调查 25 份回复和可自定义模板。
  * [WaiverCat](https://waivercat.com) - 带 REST API 的电子签名平台。可通过 webhook 接收通知。免费方案会对已签署文档加水印,但允许无限信封 + 签名。
  * [Web3Forms](https://web3forms.com) - 面向静态和 JAMStack 网站的联系表单,无需编写后端代码。免费方案允许无限表单、无限域名和每月 250 条提交。
  * [whatayarn](https://whatayarn.com/) - 在线表单构建器。免费方案下表单和回复数量无限,受合理使用限制。
  * [Wufoo](https://www.wufoo.com/) - 可在网站上使用的快捷表单。免费方案每月限 100 条提交。
  * [FormNX](https://FormNX.com/) - 创建无限表单,免费获得无限提交。使用专业制作的 1000+ 表单模板或从零开始创建表单。享有邮件通知、表单逻辑、收款、文件上传、自定义感谢页面等众多功能。

**[⬆️ 返回顶部](#table-of-contents)**

## 生成式 AI

  * [Arize AX](https://arize.com/) - AI 可观测性与评估平台,帮助团队理解、评估并持续改进 AI 智能体和应用。免费方案包含无限用户和评估、每月 25k spans 和 1GB 摄取、15 天保留期和 Signal(每月 10 个问题)。无需信用卡。可通过 Arize Phoenix 自托管开源版本。
  * [Braintrust](https://www.braintrustdata.com/) - 面向生成式 AI 的评估、提示词游乐场和数据管理。免费方案提供每周最多 1,000 条私有评估行。
  * [Clair](https://askclair.ai/) - 临床 AI 参考工具。学生可免费使用专业工具套件,包括 Open Search、Clinical Summary、Med Review、药物相互作用、ICD-10 编码和 Stewardship。此外还提供专业套件的免费试用。
  *  [Claix](https://www.claix.dev/) - 面向通过 MCP 和 REST 访问的 AI 智能体的 SQL 防火墙和作用域数据库访问层,支持 PostgreSQL、MySQL、MariaDB、SQL Server 和 SQLite。强制执行多租户行作用域读取(Retrieve)以及基于规则的写入检查和审批(Guards)。免费方案包含每月 50 次 retrieve 调用、每月 1,000 次 guard 检查、1 个数据库连接和 1 个工作区,无需信用卡。[#opensource](https://github.com/claix-dev/claix-core)
  * [Comet Opik](https://www.comet.com/site/products/opik/) - 在你的开发和生产生命周期中评估、测试和交付 LLM 应用。[#opensource](https://github.com/comet-ml/opik/)
  * [evalship](https://evalship.com) - 捕捉 AI 提示词和响应中的问题:为每天交付 AI 功能提供简单的监控和评估。1 个私有仓库 2 个用户免费、每月 250,000 个事件、30 天历史。公共仓库免费。
  * [Future AGI](https://futureagi.com) - 开源平台,用于评估、观测和改进 LLM 与 AI 智能体应用,具备链路追踪、评估、模拟和护栏。免费方案包含 50GB 存储、2K 评估额度、每月 100K 次 AI 网关请求、100 万 token 的文本智能体模拟和 60 分钟语音模拟,外加无限项目/席位和 BYOK 的 LLM-as-judge,平台费用为 $0。[#opensource](https://github.com/future-agi/future-agi)
  * [Gonka Broker](https://gonkabroker.com/) - 兼容 OpenAI 的 API,通过去中心化 Gonka.ai GPU 网络提供服务,支持开源模型。每月 100 万+ 免费 token。可与众多 AI 工具轻松集成。
  * [Langfuse](https://langfuse.com/) - 开源 LLM 工程平台,帮助团队协作调试、分析和迭代其 LLM 应用。永久免费方案包含每月 50k 观测值和全部平台功能。[#opensource](https://github.com/langfuse/langfuse)
  * [LangWatch](https://langwatch.ai) - 帮助 AI 团队衡量、监控和优化 LLM 应用的 LLMOps 平台,兼顾可靠性、成本效益和性能。借助强大的 DSPy 组件,我们让工程师与非技术团队无缝协作,微调和生产化 GenAI 产品。免费方案包含全部平台功能、每月 1k 条链路和一个 DSPy 优化器工作流。[#opensource](https://github.com/langwatch/langwatch)
  * [Latitude](https://latitude.so) - 开源(MIT)LLM 可观测性与评估平台,用于追踪、监控和评估生产环境中的 AI 智能体。免费入门方案包含每月 20K 额度、30 天数据保留和无限席位。[#opensource](https://github.com/latitude-dev/latitude-llm)
  * [Lumenfall.ai](https://lumenfall.ai/) - AI 媒体网关,通过兼容 OpenAI 的 API 提供对主流图像生成模型的统一访问。平台本身免费使用,零加价、无订阅费。多数模型的推理费用按供应商原价计费,但注册用户可永久免费、无限量使用 FLUX.1 [schnell] FP8。内置故障转移和供应商容灾。
  * [Maxim](https://www.getmaxim.ai) - 具备智能体模拟和提示词游乐场的 LLM 评估与可观测性平台。免费方案提供每月 10k 条日志,以及通过 BYOK 使用提示词游乐场、模拟和评估。
  * [Mediaworkbench.ai](https://mediaworkbench.ai) - MediaWorkbench.ai 为 Azure OpenAI、DeepSeek 和 Google Gemini 模型提供 100,000 个免费词元,让用户可以使用强大的代码生成、深度研究和图像创建工具。
  * [onomeo](https://onomeo.com/) - Onomeo 让你用一个密钥访问数十个 AI 模型。使用标准 OpenAI 格式即可直接接入 Cline、SillyTavern 或 Open WebUI 等工具。35 个模型完全免费(每个用户 5 小时 60 次请求,所有用户共享池为 5 小时 450 次)。每日签到额度可让你使用 Claude 和 GPT 等大模型,直至每日上限。额外额度每月 $5 起。我们处于公开测试阶段,因此偶尔会不稳定。适合休闲使用,但还不足以作为日常主力工具。欢迎随时反馈。
  * [OpenRouter](https://openrouter.ai/models?q=free) - 提供多种免费 AI 模型,包括 DeepSeek R1、V3、Llama 和 Moonshot AI。这些模型在自然语言处理方面表现出色,适用于多样化的开发需求。注意,虽然这些模型免费使用,但受速率限制。此外,OpenRouter 还提供满足更高级需求的付费模型,例如 Claude、OpenAI、Grok、Gemini 和 Nova。
  * [Pollinations.AI](https://pollinations.ai/) - 易用、免费的图像生成 AI,提供免费 API。无需注册或 API 密钥,并有多种集成到网站或工作流的方式。[#opensource](https://github.com/pollinations/pollinations)
  * [Portkey](https://portkey.ai/) - Gen AI 应用控制面板,具备可观测性套件和 AI 网关。每月免费发送并记录最多 10,000 次请求。
  * [ReportGPT](https://ReportGPT.app) - AI 驱动写作助手。只要你自带 API 密钥,整个平台免费使用。
  * [Respan](https://www.respan.ai/) - LLM 可观测性与网关,一种格式支持 200+ 模型。免费方案包含每月 100,000 条日志、1,000 个评分、五个数据集、两个评估器和十个提示词,无需信用卡。
  * [telemetry.dev](https://telemetry.dev) - 基于 OpenTelemetry 构建的 AI/LLM 应用可观测性。追踪模型调用和工具步骤,包括 token、成本、延迟和错误;可通过 HTTP 从任意语言发送 OTLP,或使用 TypeScript SDK。免费方案包含每月 10,000 个 spans、7 天保留期、1 个项目和 2 个席位,无需信用卡。
  * [Transcript LOL](https://transcript.lol/) - 使用 AI 将音频或视频转换为文字。使用 LLM 生成摘要和其他洞察。免费方案包含每天 2 次转录。你可以上传文件、录制语音笔记或使用 YouTube、Instagram 等链接。免费版还支持 WhatsApp、Telegram 以及直接从云存储导入文件——Google Drive、Dropbox、Box 和 OneDrive。无需 API 密钥。注册即可使用。还有适用于移动设备、桌面和 Chromebook 的应用。
  * [Weflayr](https://weflayr.com/) - 为 LLM 应用追踪每个客户的 AI 成本和利润率。SDK 记录你对 OpenAI、Anthropic、Google 和其他供应商的调用,此成本可观测性始终免费。当你使用自己的供应商 API 密钥时,兼容 OpenAI 的网关也免费。
  * [Zenable](https://zenable.io) - 使用以 Policy as Code 构建的护栏,即时自动修复 Cursor、Windsurf 和 Copilot 等工具的输出,使其符合你公司的质量和合规标准。免费方案包含每天 100 次 MCP 服务器工具调用和通过 GitHub App 每天 25 次免费自动 pull request 审查。

**[⬆️ 返回顶部](#table-of-contents)**

## CDN 与防护

  * [bootstrapcdn.com](https://www.bootstrapcdn.com/) - 面向 bootstrap、bootswatch 和 fontawesome.io 的 CDN
  * [CacheFly](https://portal.cachefly.com/signup/free2023) - 每月最多 5 TB 免费 CDN 流量、19 个核心 PoP、1 个域名和通用 SSL。
  * [cdnjs.com](https://cdnjs.com/) - 简单。快速。可靠。极致的内容分发。cdnjs 是免费开源的 CDN 服务,受超过 11% 的网站信赖,由 Cloudflare 提供支持。
  * [developers.google.com](https://developers.google.com/speed/libraries/) - Google Hosted Libraries 是最流行的开源 JavaScript 库的内容分发网络
  * [Gcore](https://gcorelabs.com/) - 全球内容分发网络,每月免费 1 TB 流量和 100 万个请求,以及
    免费 DNS 托管
  * [jsdelivr.com](https://www.jsdelivr.com/) - 免费、快速、可靠的开源 CDN。支持 npm、GitHub、WordPress、Deno 等。
  * [Microsoft Ajax](https://learn.microsoft.com/en-us/aspnet/ajax/cdn/overview) - Microsoft Ajax CDN 托管 jQuery 等流行的第三方 JavaScript 库,让你轻松将其添加到 Web 应用中
  * [Namecheap Supersonic](https://www.namecheap.com/supersonic-cdn/#free-plan) - 免费 DDoS 防护
  * [ovh](https://www.ovhcloud.com/en-ie/security/ssl-gateway/) - 免费 DDoS 防护和 SSL 证书
  * [PromoProxy](https://promoproxy.net/) - 免费云安全 Web 网关。免费方案包含最多 5 个用户和每天 1 GB。
  * [raw.githack.com](https://raw.githack.com/) - **rawgit.com** 的现代替代品,使用 Cloudflare 简单托管文件
  * [Skypack](https://www.skypack.dev/) - 100% 原生 ES 模块 JavaScript CDN。每个域名每月 100 万次请求免费。
  * [statically.io](https://statically.io/) - 面向 Git 仓库(GitHub、GitLab、Bitbucket)、WordPress 相关资源和图像的 CDN
  * [Stellate](https://stellate.co/) - Stellate 是面向你的 GraphQL API 的超快速、可靠 CDN,两个服务免费。
  * [toranproxy.com](https://toranproxy.com/) - 面向 Packagist 和 GitHub 的代理。永不失败的 CD。个人使用免费,一名开发者,无支持
  * [UNPKG](https://unpkg.com/) - npm 上万物皆可用的 CDN
  * [weserv](https://images.weserv.nl/) - 图像缓存与缩放服务。借助全球缓存即时处理图像。

**[⬆️ 返回顶部](#table-of-contents)**

## 平台即服务 PaaS

  * [ampt.dev](https://getampt.com/) - Ampt 让团队无需复杂配置或管理基础设施，即可在 AWS 上构建、部署和扩展 JavaScript 应用。免费预览版套餐包含每小时 500 次调用、每天 2,500 次调用和每月 50,000 次调用。仅付费套餐允许使用自定义域名。
  * [anvil.works](https://anvil.works) - 纯 Python 的 Web 应用开发。免费层级提供无限数量的应用和 30 秒超时。
  * [appwrite](https://appwrite.io) - 项目数量无限且不会暂停项目（支持 WebSocket），并提供身份验证服务。免费层级每个项目包含 1 个数据库、3 个存储桶、5 个函数。
  * [Clever Cloud](https://clever.cloud) - 欧洲 PaaS，提供自动部署、自动扩缩容、托管数据库以及基于 Git 的工作流。注册即含 €20 免费额度，提供含免费 MySQL 和 PostgreSQL 数据库的受限 DEV 套餐，以及 Heptapod 和 FS Buckets 等服务的免费额度。
  * [Choreo](https://wso2.com/choreo/) - AI 原生的内部开发者平台即服务。免费层级包含最多 5 个组件和每月 $100 额度。
  * [codenameone.com](https://www.codenameone.com/) - 面向 Java/Kotlin 开发者的开源跨平台移动应用开发工具链。可商用免费，项目数量不限
  * [Cohesivity](https://cohesivity.ai) - 专为 AI 智能体打造的无头后端与服务。包含托管、数据库、存储、LLM 和第三方 API。智能体式注册。免费层级包含 10 个项目、10 万边缘请求、10 GB 对象存储、100 封邮件，以及每月用于 AI 和搜索的 5 美元额度。
  * [Daestro](https://daestro.com) - 跨云服务商与本地环境运行计算任务。免费层级包含最多 10 个并发任务运行、2 个计算实例、自托管计算、1 个云服务商、1 个容器镜像仓库和 1 个定时任务。
  * [Deplexo](https://deplexo.com/) - 面向开发者的 PaaS，用于部署和托管应用，支持基于 Git 的部署、自定义域名、自动 HTTPS 和 Dockerfile。可运行 Node.js、Python、Go、Java、Rust、PHP、静态站点等。免费层级包含 1 个应用（0.25 vCPU、128 MB 内存、250 MB 磁盘）和 100 GB 带宽。
  * [domcloud.co](https://domcloud.co) - 提供基于 GitHub 的 CI/CD、SSH 以及 MariaDB/Postgres 数据库的 Linux 托管服务。免费版有 1 GB 存储和每月 1 GB 流量限制，且仅限使用免费域名。
  * [encore.dev](https://encore.dev/) - 后端框架，利用静态分析自动提供基础设施、无样板代码等能力。为个人项目提供免费云托管。
  * [EthioDeploy](https://ethiodeploy.com/) - 托管与智能体式编码平台，内置分析、数据库、GitHub CI/CD、免费子域名、CLI 和 AI 编码智能体。免费层级允许 1 个项目（256 MB 内存 / 0.5 CPU），空闲 30 分钟后休眠，512 MB 数据库，默认模型一次性 100,000 tokens。
  * [faable.com](https://faable.com/) - 部署应用，自动检测 Python 和 Node.js 框架。免费层级包含每个项目 1 个 0.5 CPU / 1 GB 内存实例、10 GB 带宽、每天 10 次成功部署、自动 SSL 和内置 WAF，另支持 OAuth 2.0 / OIDC 身份验证。应用无流量 2 小时后休眠。欧洲服务器。
  * [gigalixir.com](https://gigalixir.com/) - Gigalixir 为 Elixir/Phoenix 应用提供一个永不休眠的免费实例，以及限制为 2 个连接、10,000 行且无备份的免费层级 PostgreSQL 数据库。
  * [Northflank](https://northflank.com) - 通过强大的 UI、API 和 CLI 构建并部署微服务、任务和托管数据库。可从版本控制和外部 Docker 镜像仓库无缝扩缩容器。免费层级包含 2 个服务、2 个定时任务和 1 个数据库。
  * [Ownkube](https://ownkube.io) - 面向个人软件的云。与你的编码智能体一起部署应用、工作进程、任务和托管数据库，使用永不失效的 $5 起预付费额度。免费层级：Starter 套餐将全部内容运行在你自己 AWS 账户的单个实例上，无需信用卡（实例费用由 AWS 收取）。
  * [pipedream.com](https://pipedream.com) - 为开发者打造的集成平台。基于任意触发器开发任意工作流。工作流是你可以[免费](https://docs.pipedream.com/pricing/)运行的代码。无需管理服务器或云资源。
  * [pythonanywhere.com](https://www.pythonanywhere.com/) - 云端 Python 应用托管。初学者账户免费，可在 your-username.pythonanywhere.com 域名下运行 1 个 Python Web 应用，512 MB 私有文件存储，1 个 MySQL 数据库
  * [Ravion](https://www.ravion.com/) - 以 Git 推送式工作流在你自己的 AWS 账户上部署 Web 服务、数据库等。Individuals 套餐对个人用户免费，含最多 50 个模块、每月 2,000 分钟流水线时间和 $20 的 AI tokens。AWS 费用由 AWS 计费，但你可以使用抵扣额度和 AWS 免费层级。
  * [Runsite](https://runsite.app/) - 欧洲 PaaS，可从 GitHub 自动部署 Web 服务或静态站点（1 个 Web 0.1 vCPU/256 MB 免费）、托管 PostgreSQL 和 Valkey(Redis)（免费 30 天）、事务性邮件（每月免费 3,000 封）、S3 兼容存储（免费 5 GB），建站所需一应俱全。服务器位于德国。
  * [SnapDeploy](https://snapdeploy.dev/) - 在 AWS 上托管 Docker 容器或 GitHub 仓库。免费层级：最多 4 个容器、每月 100 运行小时、每天 10 次部署。空闲 15 分钟后休眠，收到下一个请求时唤醒。无需信用卡。
  * [Staxa](https://staxa.dev/) - 多租户应用托管：通过 Web 应用或 API 集成，每个租户在隔离的 Kubernetes 命名空间中获得自己的应用、数据库、子域名和 TLS。免费层级包含 2 个租户，每个最多 2 个服务（0.5 vCPU、512 MB），免费应用空闲 24 小时后休眠。
  * [The Vibe Hosting](https://thevibehosting.com/) - 为编码智能体打造的无摩擦 vibe 托管。一条 curl 命令即可让你的智能体在几秒内获得一个 HTTPS 子域名下的 root 权限 Linux 主机。免费层级：完成手机验证后可 24/7 使用 2 核 512 MB 服务器，无需信用卡。
  * [Uppcoder](https://portal.uppcoder.com/) - 托管在自有基础设施上的全栈开发环境，可选择框架、位于 https 之后的数据库引擎并支持 SSH 访问，编辑器内置 vscode + 终端。免费层级：常开、2GB 磁盘和 2GB 内存。无需信用卡。
  * [velixir](https://velixir.net/) - 欧盟托管的 PaaS，可从源码构建任意语言的 Web 应用（Node.js、Python、Go、Ruby、PHP、Java、Elixir、Rust、.NET 等），无需 Dockerfile。免费层级包含 1 个应用（0.25 vCPU、256 MB 内存）空闲时休眠、支持自定义域名与 TLS，无需信用卡。
  * [WunderGraph](https://cloud.wundergraph.com) - 一个开源平台，让你能够快速构建、发布和管理现代 API。内置 CI/CD、GitHub 集成和自动 HTTPS。[免费套餐](https://wundergraph.com/pricing)最多 3 个项目、1GB 出口流量、每月 300 分钟构建时间
  * [YepCode](https://yepcode.io) - 在无服务器环境中连接 API 与服务的一体化平台。兼具 NoCode 工具的敏捷与优势，同时拥有编程语言的全部能力。免费层级包含 [1,000 个 yeps](https://yepcode.io/pricing/)。

**[⬆️ Back to Top](#table-of-contents)**

## 后端即服务 BaaS

  * [Activepieces](https://www.activepieces.com) - 构建自动化流程，将多个应用连接到你的应用后端。例如当你的应用中触发事件时发送 Slack 消息或添加 Google Sheet 行。每月最多 5,000 个任务免费。
  * [back4app.com](https://www.back4app.com) - Back4App 是一个基于 Parse 平台、易用、灵活且可扩展的后端。
  * [backendless.com](https://backendless.com/) - 移动端与 Web 端 BaaS，免费 1 GB 文件存储、每月 50,000 次推送通知，以及表中 1,000 个数据对象。
  * [connectycube.com](https://connectycube.com) - 无限聊天消息、点对点语音与视频通话、文件附件和推送通知。1,000 用户以内的应用免费。
  * [convex.dev](https://convex.dev/) - 响应式后端即服务，托管你的数据（带关系与可序列化 ACID 事务的文档）、无服务器函数，以及用于向各类客户端流式推送更新的 WebSockets。小型项目免费：最多 100 万条记录、每月 500 万次函数调用。
  * [FastHook](https://www.fasthook.io/) - 连接你的应用以自动化任务。免费套餐包含每月 5,000 个额度，支持最多 3 个活跃工作流。
  * [Flutter Flow](https://flutterflow.io) - 不写一行代码即可构建你的 Flutter 应用 UI。还集成了 Firebase。免费套餐可完全访问 UI Builder 和免费模板。
  * [getstream.io](https://getstream.io/) - 用几个小时而不是几周构建可扩展的应用内聊天、消息、视频与音频以及信息流
  * [IFTTT](https://ifttt.ai/) - 自动化你喜爱的应用和设备。免费 2 个 Applets
  * [Integrately](https://integrately.com) - 一键自动化繁琐任务。免费 100 个任务、15 分钟
  * [LeanCloud](https://leancloud.app/) - 移动后端。免费 1GB 数据存储、256MB 实例、每天 3,000 次 API 请求和每天 10,000 次推送。（API 与 Parse 平台非常相似）
  * [nhost.io](https://nhost.io) - 面向 Web 和移动应用的无服务器后端。免费套餐包含 PostgreSQL、GraphQL (Hasura)、身份验证、存储和无服务器函数。
  * [onesignal.com](https://onesignal.com/) - 无限免费推送通知。每月发送 10,000 封邮件，联系人数量无限并可访问 Auto Warm Up。
  * [paraio.com](https://paraio.com) - 后端服务 API，具备灵活的身份验证、全文搜索和缓存。1 个应用免费，1GB 应用数据。
  * [pubnub.com](https://www.pubnub.com/) - 每月最多 100 万条消息和 100 台日活跃设备的免费推送通知
  * [pusher.com](https://pusher.com/beams) - 面向 2,000 个月活跃用户的免费无限推送通知。iOS 和 Android 设备统一 API。
  * [simperium.com](https://simperium.com/) - 即时自动地在任何地方同步数据，多平台，结构化数据发送与存储无限制，每月最多 2,500 用户
  * [snill.ai](https://snill.ai) - AI 无代码平台，将自然语言描述变成包含关系型数据库、仪表盘、工作流、REST API 和 webhook 的完整业务系统。面向独立经营者的免费套餐包含 2 个应用、1,000 条记录和每天 10 次 AI 请求。
  * [Supabase](https://supabase.com) - 构建后端的开源 Firebase 替代方案。免费套餐提供身份验证、实时数据库和对象存储。
  * [tyk.io](https://tyk.io/) - 具备身份验证、配额、监控和分析的 API 管理。提供免费云服务
  * [zapier.com](https://zapier.com/) - 连接你使用的应用以自动化任务。每 15 分钟 5 个 zaps，每月 100 个任务
更新时间，五个活跃自动化流程，webhooks。


**[⬆️ Back to Top](#table-of-contents)**

## 低代码平台

  * [appsmith](https://www.appsmith.com/) - 用于构建管理面板、内部工具和仪表板的低代码项目。可集成 15+ 种数据库和任意 API。
  * [BudiBase](https://budibase.com/) - Budibase 是一个开源低代码平台，可在几分钟内创建内部应用。支持 PostgreSQL、MySQL、MSSQL、MongoDB、Rest API、Docker、K8s
  * [Clappia](https://www.clappia.com) - 一个低代码平台，专为构建带有可自定义移动和 Web 应用的业务流程应用而设计。提供拖放界面，具备离线支持、实时位置追踪等功能，并与多种第三方服务集成
  * [lil'bots](https://www.lilbots.io/) - 在线编写和运行脚本，利用 OpenAI、Anthropic、Firecrawl 等内置免费 API。非常适合构建 AI 智能体/内部工具并与团队共享。免费层级包含 API 完整访问权限、AI 编码助手和每月 10,000 执行额度。
  * [manubes](https://www.manubes.com) - 功能强大的无代码云平台，专注于工业生产管理。单用户免费，每月 100 万工作流活动（[也有德语版](https://www.manubes.de)）。
  * [Mendix](https://www.mendix.com/) - 面向企业的快速应用开发，无限可访问的沙箱环境，支持全部用户、每应用 0.5 GB 存储和 1 GB 内存。此外免费层级允许使用 Studio 和 Studio Pro IDE。
  * [outsystems.com](https://www.outsystems.com/) - 面向本地部署或云的企业 Web 开发 PaaS，免费"个人环境"允许无限代码和最多 1 GB 数据库
  * [ReTool](https://retool.com/) - 用于构建内部应用的低代码平台。Retool 具有极强的可定制性。只要你能用 JavaScript 和一个 API 写出来，就能在 Retool 中实现。免费层级允许每月最多 5 个用户，应用和 API 连接数量无限。
  * [ToolJet](https://www.tooljet.com/) - 可扩展的低代码框架，用于构建业务应用。连接数据库、云存储、GraphQL、API 端点、Airtable 等，并使用拖放式应用构建器构建应用。
  * [UI Bakery](https://uibakery.io) - 低代码平台，可更快地构建自定义 Web 应用。支持通过拖放构建 UI，并可通过 JavaScript、Python 和 SQL 高度定制。提供云端和自托管两种方案。5 用户以内免费。

**[⬆️ Back to Top](#table-of-contents)**

## Web 托管

  * [Alwaysdata](https://www.alwaysdata.com/) - 1 GB 免费 Web 托管，支持 MySQL、PostgreSQL、RabbitMQ、.NET、Deno、Elixir、Go、Java、Lua、Node.js、PHP、Python、Ruby、Rust。支持自定义 Web 服务器，通过 FTP、WebDAV 和 SSH 访问。包含邮箱、邮件列表和应用安装器。免费套餐不支持自定义域名。
  * [Awardspace.com](https://www.awardspace.com) - 免费 Web 托管 + 免费短域名、PHP、MySQL、应用安装器、邮件发送且无广告。
  * [BitHut](https://bithut.app) - 面向站点、机器人和脚本的智能托管，整个团队共享一块记忆。直接从你的 AI 助手通过 MCP 或从 GitHub 和 GitLab 部署你的工作，并将项目记忆保存为文档、决策日志和个人笔记。免费套餐：1 个不限时长的静态站点、带 HTTPS 和 CDN 的自定义域名，无需信用卡。
  * [boomurl](https://boomurl.com) - 将静态站点（HTML/Markdown/图片/PDF 或整个文件夹）发布为即时 HTTPS URL，无需账户；免费层级会显示一个小横幅。支持自定义域名。
  * [Bubble](https://bubble.io/) - 可视化编程，无需代码构建 Web 和移动应用，带有 Bubble 品牌标识免费使用。
  * [dAppling Network](https://www.dappling.network/) - 面向 Web3 前端的去中心化 Web 托管平台，专注于提升正常运行时间和安全性，并为用户提供额外的访问入口。
  * [DigitalOcean](https://www.digitalocean.com/pricing) - 在 App Platform Starter 层级免费构建和部署 3 个静态站点。
  * [FreeFlarum](https://freeflarum.com/) - 社区驱动的免费 Flarum 托管，最多 250 用户（捐赠即可移除页脚水印）。
  * [Harvis.dev](https://harvis.dev) - 通过 CLI（`npx harvis`）进行静态站点托管，无需配置文件或构建步骤。包含免费子域名、免费表单提交集合、GitHub Actions 集成、CloudFlare CDN、免费 SSL。
  * [Koyeb](https://www.koyeb.com/) - 无服务器平台，免费 Hobby 套餐提供每月 550 免费计算小时（512 MB 内存免费层级）、1 个免费 PostgreSQL 数据库和自定义域名 SSL。
  * [MDB GO](https://mdbgo.com/) - 1 个项目的免费托管，容器 TTL 两周，每项目 500 MB 内存，SFTP - 1G 磁盘空间。
  * [Mirin](https://mirin.com) - 面向小企业的网站平台与托管服务，配备 AI 网站构建器和可视化编辑器。从免费的主页重设计开始；免费套餐包含 1 个托管在 mymirin.com 地址的站点、最多 3 个页面、可视化编辑，以及每 30 天 10 个 AI 额度（带有 Made with Mirin 标识，无需信用卡）。
  * [Neocities](https://neocities.org) - 静态站点，1 GB 免费存储和 200 GB 带宽。
  * [Netlify](https://www.netlify.com/) - 免费构建、部署和托管静态站点/应用，每月 300 credits（相当于 30 GB 带宽）。
  * [Pagehaus](https://pagehaus.app) - 纯 HTML 站点的托管，通过 SFTP 或浏览器上传。免费套餐：1 个站点、250 MB 存储、每月 20 GB 传输、pagehaus.site 子域名上的 HTTPS、联系表单、Server Side Includes 和无 cookie 分析。不过期，无需信用卡。
  * [PandaStack](https://www.pandastack.io/) - 面向开发者的生态系统，包含多种形式的 Web 托管（静态 Web 托管、基于容器的 Web 托管、wordpress 以及许多其他几次点击即可使用的托管应用）。1 个免费 Web 托管（静态或容器）和 1 个免费数据库，含 100GB 带宽和每月 300 分钟构建时间。
  * [pantheon.io](https://pantheon.io/) - Drupal 和 WordPress 托管、自动化 DevOps 和可扩展基础设施。开发者和机构免费。不支持自定义域名。
  * [Qoddi](https://qoddi.com) - 类似 Heroku 的 PaaS 服务，采用以开发者为中心的方式并提供全包容功能。静态资源、预发布环境和开发者应用的免费层级。
  * [readthedocs.com](https://readthedocs.com/) - 免费文档托管，支持版本管理、PDF 生成等
  * [Reliant](https://reliantlabs.io) - 以生产环境最佳实践托管、监控和部署你的服务。内置跟踪、持续性能分析、指标和日志，并与每次发布关联，帮助你定位问题并按需自动回滚。每个组织 1 个免费静态站点、1 GiB 存储、每月 10 GiB 流量、带 HTTPS 的 CDN、自定义域名、无需信用卡、使用开源 forge CLI 部署。
  * [render.com](https://render.com) - 统一的云平台，用于构建和运行应用与站点，提供免费 SSL、全球 CDN、私有网络、基于 Git 的自动部署，以及完全免费的 Web 服务、数据库和静态网页套餐。
  * [Revdoku](https://revdoku.com/) — 直接从 ChatGPT、Claude、Codex 和其他 AI 智能体发布文件、报告、自定义微型站点，作为公开或密码保护的网站。免费层级：2GB 存储、2 个在线站点/应用、1 个数据库（25 MB）、3 个 AI 连接、每桶 1k 文件（单文件 100 MB）、基础分析。
  * [ShipStatic](https://shipstatic.com) - 让你的 AI 智能体自主操作的静态托管：`npx @shipstatic/ship ./dist` 即可上线站点，无需安装、无需注册、无需仓库、无需构建。同样提供 MCP、SDK 和 API。免费账户可永久保留站点，含自动 HTTPS、全球边缘分发和不计量带宽；自定义域名需付费。
  * [Solta](https://solta.now) - Solta 把文件变成带有自己链接的站点。粘贴 HTML、拖入文件夹或 PDF，然后分享。MCP 连接器让 Claude、ChatGPT 及其他任何支持 MCP 的 AI 应用替你发布和更新站点。免费套餐包含 2 个在线站点、100 MB 存储和最大 10 MB 的上传。无需账户即可发布。
  * [SourceForge](https://sourceforge.net/) - 免费查找、创建和发布开源软件
  * [surge.sh](https://surge.sh/) - 面向前端开发者的静态 Web 发布。站点数量无限，支持自定义域名
  * [tilda.cc](https://tilda.cc/) - 1 个站点、50 个页面、50 MB 存储，仅能使用 170+ 个预定义块中的主要部分，无字体、无 favicon、无自定义域名
  * [Vercel](https://vercel.com/) - 构建、部署和托管 Web 应用，提供免费 SSL、全球 CDN，每次 `git push` 都会生成独特的 Preview URL。非常适合 Next.js 和其他静态站点生成器。
  * [Versoly](https://versoly.com/) - 专注 SaaS 的网站构建器 - 无限网站、70+ 区块、五个模板、自定义 CSS、favicon、SEO 和表单。不支持自定义域名。
* [Stormkit](https://www.stormkit.io) - 可自托管、替代 Vercel 的方案，用于构建、托管和部署现代前端与 JavaScript 应用。免费套餐包含 1 个应用、50 GB 带宽、无限自定义域名和免费 SSL。

**[⬆️ Back to Top](#table-of-contents)**

## DNS

  * [1.1.1.1](https://developers.cloudflare.com/1.1.1.1/) - 由 Cloudflare 提供的免费公共 DNS 解析器，快速且安全（加密你的 DNS 查询）。可用于绕过网络服务商的 DNS 封锁、防止 DNS 查询窃听，以及[屏蔽成人内容和恶意软件](https://developers.cloudflare.com/1.1.1.1/1.1.1.1-for-families)。也可[通过 API](https://developers.cloudflare.com/1.1.1.1/encrypted-dns/dns-over-https/make-api-requests)使用。注意：仅是 DNS 解析器，不是 DNS 托管商。
  * [1984.is](https://www.1984.is/product/freedns/) - 免费 DNS 服务，带 API 及许多其他免费 DNS 功能。
  * [cloudns.net](https://www.cloudns.net/) - 免费 DNS 托管，最多 1 个域名、50 条记录
  * [deSEC](https://desec.io) - 支持 API 的免费 DNS 托管，以安全为设计理念。运行于开源软件之上，并由 [SSE](https://www.securesystems.de/) 支持。
  * [dns.he.net](https://dns.he.net/) - 支持动态 DNS 的免费 DNS 托管服务
  * [dnspod.com](https://www.dnspod.com/) - 免费 DNS 托管。
  * [DNSvivo](https://dnsvivo.com/) - 免费托管 DNS，具备自动故障转移、加权负载均衡和动态 DNS（DDNS）。包含 2 个域名、从 5 个位置监控的 5 个 IP 地址和 3 条 DDNS 记录。
  * [duckdns.org](https://www.duckdns.org/) - 免费 DDNS，免费层级最多 5 个域名。提供针对各种场景的配置指南。
  * [Dynv6.com](https://dynv6.com/) - 免费 DDNS 服务，支持 [API](https://dynv6.com/docs/apis)并管理大量 DNS 记录类型（如 CNAME、MX、SPF、SRV、TXT 等）。
  * [freedns.afraid.org](https://freedns.afraid.org/) - 免费 DNS 托管。还基于大量公共用户[贡献的域名](https://freedns.afraid.org/domain/registry/)提供免费子域名。注册后从"Subdomains"菜单获取免费子域名。
  * [Glauca](https://docs.glauca.digital/hexdns/) - 最多 3 个域名的免费 DNS 托管，支持 DNSSEC
  * [Hetzner](https://www.hetzner.com/dns-console) - Hetzner 提供的支持 API 的免费 DNS 托管。
  * [huaweicloud.com](https://www.huaweicloud.com/intl/en-us/product/dns.html) - 华为提供的免费 DNS 托管
  * [luadns.com](https://www.luadns.com/) - 免费 DNS 托管，三个域名，全部功能且限制合理
  * [namecheap.com](https://www.namecheap.com/domains/freedns/) - 免费 DNS。域名数量不限
  * [nextdns.io](https://nextdns.io) - 基于 DNS 的防火墙，每月 30 万次免费查询
  * [noip.at](https://noip.at/) - 免费 DDNS 服务，无需注册、无跟踪、无日志、无广告。域名数量不限。
  * [noip](https://www.noip.com/) - 动态 DNS 服务，免费 3 个主机名，每 30 天需确认一次
  * [Nomadns](https://nomadns.net) - 免费开源的 DDNS 服务。每账户 3 个子域名，每个子域名最多 10 个设备主机名，支持 IPv4/IPv6、HTTPS 更新、DNSSEC 和 ACME DNS-01。
  * [nip.io](https://nip.io/) - 免费 DNS 服务，用内嵌 IP 地址的主机名查询时会返回该 IP 地址。
  * [zilore.com](https://zilore.com/en/dns) - 免费 DNS 托管，5 个域名。
  * [zoneedit.com](https://www.zoneedit.com/free-dns/) - 支持动态 DNS 的免费 DNS 托管。
  * [Zonomi](https://zonomi.com/) - 即时 DNS 传播的免费 DNS 托管服务。免费套餐：1 个 DNS 区域（域名），最多 10 条 DNS 记录。

**[⬆️ Back to Top](#table-of-contents)**

## 域名

  * [DigitalPlat](https://domain.digitalplat.org) - 免费子域名。
  * [DNSHE](https://www.dnshe.com/) - 跨多个域名后缀的免费子域名注册，支持自定义 nameserver。
  * [isroot.in](https://isroot.in) - 免费的 isroot.in 子域名。
  * [pp.ua](https://nic.ua/) - 免费 pp.ua 子域名。

**[⬆️ Back to Top](#table-of-contents)**

## 基础设施即服务 IaaS

  * [4EVERLAND](https://www.4everland.org/) - 兼容 AWS S3 - API、接口操作、CLI 及其他上传方式，以安全、便捷、高效的方式在 IPFS 和 Arweave 网络上传和存储文件。注册用户可免费获得 6 GB 的 IPFS 存储和 300MB 的 Arweave 存储。小于 150 KB 的 Arweave 文件上传完全免费。
  * [backblaze.com](https://www.backblaze.com/b2/) - Backblaze B2 云存储。免费 10 GB（类 Amazon S3）对象存储，期限不限
  * [filebase.com](https://filebase.com/) - 由区块链驱动、兼容 S3 的对象存储。5 GB 免费存储，时长不限。
  * [InstaBox](https://instabox.sh/) - 面向 AI 智能体和开发者的云 Linux 机器，运行于 Firecracker microVM，预装 Docker 和常用工具链。免费套餐：1 台 4 vCPU / 8 GiB 的机器、20 GiB 磁盘、每月 5 个快照和 100 GiB 出口流量，无需信用卡。不是持久 VPS：免费机器空闲 30 分钟后暂停，每次会话最多运行 8 小时。
  * [Modal](https://modal.com) - AI 驱动的 IaaS；每月提供 $30 免费额度；持久存储的第一个 TB-month 永不消耗额度
  * [Out Plane](https://outplane.com) - 面向编码智能体的云沙箱（Hangars），外加位于德国的应用托管。免费：Hangars 是让 Claude Code、Codex 和 Cursor 等智能体运行的云机器，无需信用卡；智能体使用你自己的套餐或 API key。应用托管为付费，$9/月起，含 14 天免费试用。

**[⬆️ Back to Top](#table-of-contents)**

## 托管数据服务

  * [8base.com](https://www.8base.com/) - 8base 是一个面向 JavaScript 开发者、基于 MySQL 和 GraphQL 及无服务器后端即服务的全栈低代码开发平台。它让你使用 UI 应用构建器快速开始构建 Web 应用并快速扩展。免费层级包含行数：2,500、存储：500、无服务器计算：1Gb/h，客户端应用用户：5。
  * [airtable.com](https://airtable.com/) - 看起来像电子表格，但实际上是关系型数据库，无限数据库、每个库 1,200 行、每月 1,000 次 API 请求
  * [Aiven](https://aiven.io/) - Aiven 在其开源数据平台上提供免费 PostgreSQL 和 Valkey（兼容 Redis）套餐。单节点、1 CPU、1GB 内存和 1GB 存储。可轻松迁移到更大套餐或跨云迁移。
  * [BackupDrill](https://backupdrill.com) - 将 Supabase 项目备份到你自己的 S3/R2/B2 存储桶，然后按计划执行恢复演练以证明备份可以恢复。提供免费套餐：一个项目每周备份，并在首次备份时进行一次恢复演练。
  * [CockroachDB Cloud](https://www.cockroachlabs.com/pricing/) - 免费层级每月提供 5,000 万 RUs 和 10 GiB 存储（价值等同于 $15）。([什么是 Request Units](https://docs.cockroachlabs.com/docs/cockroachcloud/metrics-request-units))
  * [codehooks.io](https://codehooks.io/) - 易用的 JavaScript 无服务器 API/后端与 NoSQL 数据库服务，具备函数、类 MongoDB 查询、键值查找、任务系统、实时消息、工作队列、强大的 CLI 和基于 Web 的数据管理器。免费套餐有 5GB 存储和每分钟 60 次 API 调用。包含 2 名开发者。无需信用卡。
  * [Couchbase Capella](https://www.couchbase.com/products/capella/) - 部署一个永久免费层级的全托管数据库集群，含 1 个节点和 8GB 存储，为开发者打造从 IoT 到 AI 的下一代应用而构建
  * [CrateDB](https://cratedb.com/) - 面向实时分析的分布式开源 SQL 数据库。[免费层级 CRFREE](https://crate.io/lp-crfree)：单节点，2 CPU、2 GiB 内存、8 GiB 存储。每个组织一个集群，无需支付方式。
  * [filess.io](https://filess.io) - filess.io 是一个平台，你可以免费创建两个数据库，每个数据库最多 10 MB，支持以下 DBMS：MySQL、MariaDB、MongoDB 和 PostgreSQL。
  * [InfluxDB](https://www.influxdata.com/) - 时序数据库，免费写入 3MB/5 分钟、读取 30MB/5 分钟、10,000 基数序列
  * [Layerbase](https://layerbase.com/) - 2 个免费托管数据库，可选：Postgres、MariaDB、Redis、Valkey、DuckDB、SQLite、libSQL 和 TypeDB。全部支持 TLS。可分支 8 个免费引擎中的 7 个，每数据库 1 个分支 - 免费吞吐量限制为每天 10 GB、每周 50 GB、每月 150 GB。更高层级还提供 10 个额外引擎，不计费。
  * [MemCachier](https://www.memcachier.com/) - 托管 Memcache 服务。免费至 25MB、1 个代理服务器和基础分析
  * [MongoDB Atlas](https://www.mongodb.com/cloud/atlas) - 免费层级提供 512 MB
  * [Neo4j Aura](https://neo4j.com/cloud/aura/) - 托管原生图数据库管理系统/分析平台，使用 Cypher 查询语言和 REST API。图规模受限（20 万节点、40 万关系）。
  * [Neon](https://neon.com) - 托管 Postgres，每项目 0.5 GB 存储、100 个项目、每项目 10 个分支、每项目每月 100 CU 小时的计算量、自动扩展到 2 CU，5 分钟后缩容至零。包含每项目 5 GB 的 S3 兼容对象存储，随数据库一起分支。每项目 5 GB 网络传输，所有产品共享。
  * [Nile](https://www.thenile.dev/) - 面向 B2B 应用的 Postgres 平台。无限数据库、始终可用不停机、1GB 存储（总量）、5,000 万查询 tokens、自动扩缩容、无限向量 embeddings
  * [Prisma Postgres](https://prisma.io/postgres) - 基于 unikernel 构建并运行在裸金属上的超快托管 Postgres（PostgreSQL 17），零冷启动。免费套餐包含 1.01 GB 存储、每月 20 万次操作和 50 个数据库，无需信用卡。适用于任何 Postgres 客户端或 ORM。
  * [Qdrant](https://qdrant.tech/) - 用于 embedding 数据的向量数据库，单节点集群，0.5 vCPU、1GB 内存和 4GB 磁盘。
  * [Raff](https://rafftechnologies.com/products/managed-databases) - 托管 PostgreSQL、MySQL 和 Valkey，每账户 1 个免费数据库且永不过期，1 vCPU、1 GB 内存和 2 GB 存储（Valkey：512 MB 内存），PostgreSQL 支持 20 个直连和 200 个池化连接，每个数据库启用 TLS，无连接 7 天后暂停并约一分钟内恢复。无出口流量费用。
  * [restdb.io](https://restdb.io/) - 快速直接的 NoSQL 云数据库服务。使用 restdb.io 你可以获得 schema、关系、自动 REST API（支持类 MongoDB 查询），以及高效的多用户数据管理界面。免费套餐允许 3 个用户、2,500 条记录、每秒 1 次 API 请求。
  * [ReviveDB](https://revivedb.dev/) - 你的 Supabase 应用的后悔药。ReviveDB 为你的数据库和 Auth、Storage 文件、Edge Functions 及支持的项目配置保留恢复点，只有在数据库从中恢复并比对之后才将备份标记为就绪。免费套餐覆盖一个项目，每周备份和三个恢复点。
  * [SeaTable](https://seatable.com/) - 由 Seafile 团队打造的灵活、类电子表格数据库。无限表格、2,000 行、1 个月版本历史、最多 25 名团队成员。
  * [skyvia.com](https://skyvia.com/) - 云数据平台，提供免费层级，beta 期间所有套餐完全免费
  * [StackBy](https://stackby.com/) - 一个工具结合电子表格的灵活性、数据库的能力，并内置与你喜爱的业务应用集成。免费套餐包含无限用户、十个 stacks，每个 stack 2GB 附件。
  * [Tinybird](https://tinybird.co) - 无服务器托管的 ClickHouse，支持免连接的 HTTP 数据摄取，并允许你将 SQL 查询发布为托管 HTTP API。免费层级无时间限制，每天 10GB 存储 + 1,000 次 API 请求。
  * [Turso by ChiselStrike](https://turso.tech/) - Turso 是边缘数据库中的 SQLite 开发者体验。Turso 提供永久免费的 starter 套餐、总计 9 GB 存储、最多 500 个数据库、最多 3 个位置、每月 10 亿行读取，以及基于 SQLite 的本地开发支持。
  * [Upstash](https://upstash.com/) - 无服务器 Redis，免费层级每月 50 万条命令、数据库最大 256MB、20 个并发连接

**[⬆️ Back to Top](#table-of-contents)**

## 隧道 WebRTC WebSocket 服务器与其他路由

  * [cname.dev](https://cname.dev/) - 免费且安全的动态反向代理服务。
  * [conveyor.cloud](https://conveyor.cloud/) - Visual Studio 扩展，将 IIS Express 暴露到本地网络或通过隧道暴露到公网 URL。
  * [Expose](https://expose.dev/) - 通过安全隧道暴露本地站点。免费套餐包括欧盟服务器、随机子域名和单用户。
  * [Hamachi](https://www.vpn.net/) - LogMeIn Hamachi 是一项托管 VPN 服务，让你安全地为分布式团队扩展类局域网网络，免费套餐允许无限网络、最多 5 人
  * [Hookdeck](https://hookdeck.com/pricing) - 在任何地方开发、测试和监控你的 webhook。每月 10 万请求和 10 万次尝试，保留三天。
  * [localhost.run](https://localhost.run/) - 通过隧道将本地运行的服务器暴露到公网 URL。
  * [localtonet](https://localtonet.com/) - 多协议隧道，支持 HTTP、TLS、TCP、UDP、文件服务器（Default、SFTP、WebDAV）和代理隧道（HTTP、SOCKS5、Shadowsocks、VLESS）。免费套餐：1 条隧道、每月 1GB 带宽、30 分钟超时（HTTP 隧道除外）。
  * [localtunnel](https://theboroer.github.io/localtunnel-www/) - 通过隧道将本地运行的服务器暴露到公网 URL。提供免费托管版本，且[开源](https://github.com/localtunnel/localtunnel)。
  * [LocalXpose](https://localxpose.io) - 反向代理，让你把本地主机服务器暴露到互联网。免费套餐隧道生命周期为 15 分钟。
  * [ngrok.com](https://ngrok.com/) - 通过隧道将本地运行的服务器暴露到公网 URL。
  * [Pinggy](https://pinggy.io) - 一条命令即可为 localhost 生成公网 URL，无需下载。支持 HTTPS / TCP / TLS 隧道。免费套餐隧道生命周期为 60 分钟。
  * [Radmin VPN](https://www.radmin-vpn.com/) - 通过启用 VPN 的类局域网网络将多台电脑连接在一起。对等节点数量无限。（Hamachi 替代方案）
  * [serveo](https://serveo.net/) - 将本地服务器暴露到互联网。无需安装、无需注册。免费子域名，无限制。
  * [stun:global.stun.twilio.com:3478?transport=udp](stun:global.stun.twilio.com:3478?transport=udp) - Twilio STUN
  * [stun:stun.l.google.com:19302](stun:stun.l.google.com:19302) - Google STUN
  * [Tailscale](https://tailscale.com/) - 零配置 VPN，使用开源 WireGuard 协议。可安装在 MacOS、iOS、Windows、Linux 和 Android 设备上。个人用途免费套餐支持 100 台设备和三个用户。
  * [webhookrelay.com](https://webhookrelay.com) - 管理、调试、分发你的所有 webhook 并代理到公网或内部（即 localhost）目标。还通过隧道把私有网络中运行的服务器暴露出来，获得一个公网 HTTP 端点（`https://yoursubdomain.webrelay.io <----> http://localhost:8080`）。
  * [Xirsys](https://www.xirsys.com/pricing/) - 无限 STUN 用量 + 每月 500 MB TURN 带宽、带宽上限、单一地理区域。
  * [ZeroTier](https://www.zerotier.com) - FOSS 托管虚拟以太网即服务。免费套餐支持最多 25 个客户端的端到端加密网络，数量不限。提供桌面/移动/NA 客户端；Web 界面用于配置自定义路由规则及审批私有网络中的新客户端节点

**[⬆️ Back to Top](#table-of-contents)**

## 问题跟踪与项目管理

  * [acunote.com](https://www.acunote.com/) - 免费的项目管理与 SCRUM 软件,最多支持 5 名团队成员
  * [AgileHero](https://agilehero.io/) - 一体化项目管理工具。免费方案包含供 2 名用户使用的看板、待办列表(backlog)、史诗(epics)、估算扑克、MCP 服务器、REST API 和 webhook。
  * [Archboard](https://getarchboard.app/) - 供你的团队和 AI 代理实时编辑的架构图。免费方案:1 个席位、3 张图、全部内置节点包,以及通过与你的 AI 代理(MCP)实时编辑。
  * [asana.com](https://asana.com/) - 与协作者一起使用私有项目免费
  * [Backlog](https://backlog.com) - 团队发布优秀项目所需的一切尽在一个平台。免费方案提供 1 个项目、十名用户和 100MB 存储空间。
  * [Basecamp](https://basecamp.com/personal) - 待办清单、里程碑管理、类论坛消息、文件共享与时间跟踪。最多 3 个项目、20 名用户和 1GB 存储空间。
  * [bitrix24.com](https://www.bitrix24.com/) - 内联网与项目管理工具。免费方案为无限用户提供 5GB 空间。
  * [cacoo.com](https://cacoo.com/) - 在线实时图表:流程图、UML、网络图。免费最多每张图 15 名用户、25 个工作表
  * [clickup.com](https://clickup.com/) - 项目管理。免费,并提供带云存储的高级版本。可用移动应用和 Git 集成。
  * [Clockify](https://clockify.me) - 时间跟踪与工时表应用,让你跨项目记录工作时长。无限用户,永久免费。
  * [Cloudcraft](https://cloudcraft.co/) - 使用 Cloudcraft 可视化设计器在几分钟内设计专业架构图,针对 AWS 优化,智能组件还能展示实时数据。免费方案为单个用户提供无限私有图表。
  * [Confluence](https://www.atlassian.com/software/confluence) - Atlassian 的内容协作工具,用于帮助团队高效协作并共享知识。免费方案最多 10 名用户。
  * [Crosswork](https://crosswork.app/) - 多功能项目管理平台。最多 3 个项目免费,无限用户,1GB 存储。
  * [diagrams.net](https://app.diagrams.net/) - 在线图表,存储在本地的 Google Drive、OneDrive 或 Dropbox 中。所有功能与存储级别均免费
  * [easyretro.io](https://www.easyretro.io/) - 简洁直观的迭代回顾(sprint retrospective)工具。免费方案有 3 个公开看板和每个看板每月一份问卷。
  * [freedcamp.com](https://freedcamp.com/) - 任务、讨论、里程碑、时间跟踪、日历、文件和密码管理器。免费方案提供无限项目、用户和文件存储。
  * [GForge](https://gforge.com) - 面向复杂项目的项目管理与问题跟踪工具集,提供私有部署和 SaaS 选项。SaaS 免费方案前 5 名用户免费,且开源项目免费。
  * [gleek.io](https://www.gleek.io) - 面向开发者的免费描述转图表工具。用你的关键词创建非正式 UML 类图、对象图或实体关系图。
  * [GraphQL Inspector](https://github.com/marketplace/graphql-inspector) - GraphQL Inspector 输出两个 GraphQL schema 之间的变更列表。每一处差异都会被精确说明并标记为破坏性、非破坏性或危险。
  * [Helploom](https://helploom.com) - 客服软件,永久免费方案提供在线聊天。简单、轻量且美观。安装只需复制粘贴一段脚本。由一位开发者打造。
  * [HeyRetro](https://heyretro.io/) - 实时迭代回顾平台,支持投票、计时器、问卷、访客协作和破冰游戏。永久免费方案包含每月 1 个看板、匿名问卷和访客链接分享。
  * [Hygger](https://hygger.io) - 项目管理平台。免费方案提供无限用户、项目和看板,存储空间 100MB。
  * [Ilograph](https://www.ilograph.com/) -  交互式图表,让用户从多种视角和详细程度查看自己的基础设施。图表可用代码表达。免费档包含无限私有图表,最多 3 名查看者。
  * [Jira](https://www.atlassian.com/software/jira) - 许多企业环境使用的先进软件开发项目管理工具。免费方案最多 10 名用户。
  * [kan.bn](https://kan.bn/) - 强大而灵活的看板应用,帮你在一处组织工作、跟踪进度并交付成果。免费方案最多 1 名用户,无限看板、无限列表、无限卡片。
  * [kanbanflow.com](https://kanbanflow.com/) - 基于看板的项目管理。有免费版,以及提供更多选项的高级版本
  * [kanbantool.com](https://kanbantool.com/) - 基于看板的项目管理。免费方案有两个看板和两名用户,不含附件或文件。
  * [Kitemaker.co](https://kitemaker.co) - 在产品开发流程的所有阶段协作,并跟踪 Slack、Discord、Figma 和 Github 上的工作。无限用户,无限空间。免费方案最多 250 个工作项。
  * [Kiter.app](https://www.kiter.app/) - 让任何人整理自己的求职过程并跟踪面试、机会与人脉。强大的 Web 应用和 Chrome 扩展。完全免费。
  * [Kumu.io](https://kumu.io/) -  关系图谱,支持动画、装饰、筛选、聚类、电子表格导入等。免费档允许无限公开项目。图规模无限。学生可免费使用私有项目。若你不想让文件公开在线,可使用沙盒模式(上传、编辑、下载、丢弃)。
  * [leiga.com](https://www.leiga.com/) - Leiga 是一款用 AI 自动管理你项目的 SaaS 产品,帮助团队保持专注并释放巨大潜能,确保项目按计划推进。最多 10 名用户、20 个自定义字段、2GB 存储空间免费,AI 视频录制限每视频 5 分钟,自动化运行额度为每人每月 20 次。
  * [Linear](https://linear.app/) - 界面精简的问题跟踪器。成员无限免费,文件上传最大 10MB,250 个问题(不含 Archive)
  * [Lucidchart](https://www.lucidchart.com/) - 带协作功能的在线图表工具。免费方案含 3 个可编辑文档、100 个专业模板和基础协作功能。
  * [MeisterTask](https://www.meistertask.com/) - 面向团队的在线任务管理。最多 3 个项目免费且项目成员无限。
  * [myspec.dev](https://myspec.dev/) - 规格驱动开发(SDD)架构师工具,通过访谈开发者生成结构化的 4 文件规格包,并集成 MCP 服务器。免费档覆盖 20 个项目和 100 个规格文件。
  * [nTask](https://www.ntaskmanager.com/) - 让你的团队协作、规划、分析和管理日常任务的项目管理软件。基础方案永久免费,含 100MB 存储和五名用户/团队。无限工作区、会议、任务分配、工时表和问题跟踪。
  * [Plane](https://plane.so/) - Plane 是一款简单、可扩展、开源的项目与产品管理工具。成员无限免费,文件上传最大 5MB,1000 个问题。
  * [planitpoker.com](https://www.planitpoker.com/) - 免费在线规划扑克(估算工具)
  * [point.poker](https://www.point.poker/) - 在线规划扑克(基于共识的估算工具)。用户、团队、会话、轮次和投票数无限免费。你无需注册。
  * [Pulse.red](https://pulse.red) - 面向项目的免费极简时间跟踪与工时表应用。
  * [ScrumFast](https://www.scrumfast.com) - 界面非常直观的 Scrum 看板,最多 5 名用户免费。
  * [Sflow](https://sflow.io) - sflow.io 是一款为敏捷软件开发、市场营销、销售与客服打造的项目管理工具,尤其适合外包和跨组织协作项目。最多 3 个项目和五名成员免费。
  * [Shake](https://www.shakebugs.com/) - 移动应用的内置缺陷上报与反馈工具。免费方案为每个应用每月十份缺陷报告。
  * [Shortcut](https://shortcut.com/) - 项目管理平台。最多 10 名用户永久免费。
  * [Suggix](https://www.suggix.com/) - 反馈、路线图与更新日志工具;免费方案含无限的路线图和更新日志功能,外加 1 个反馈看板、100 条反馈帖子、1 名管理员和无限终端用户。
  * [taiga.io](https://taiga.io/) - 面向创业团队和敏捷开发者的项目管理平台,开源项目免费
  * [taskade.com](https://www.taskade.com/) - 实时协作的任务清单与团队大纲。免费方案有 1 个工作区,任务和项目无限;1GB 文件存储;1 周项目历史;每场视频会议五名参会者。
  * [teamwork.com](https://teamwork.com/) - 项目管理与团队聊天。五名用户和两个项目免费。可选高级方案。
  * [teleretro.com](https://www.teleretro.com/) - 简单有趣的迭代回顾工具,含破冰、gif 和表情。免费方案包含三次回顾和无限成员。
  * [Tenzu](https://tenzu.net/) - 面向敏捷团队的轻量项目管理工具。该 SaaS 依赖免费贡献;用户始终可以选择支付 0 元,且不存在功能付费墙 {[更多详情](https://tenzu.net/pricing/)}
  * [titanapps.io](https://titanapps.io/) - 为 Jira 和 monday.com 提供生产力工具,在 issue/任务内提供结构化清单、模板和审批。小型团队可使用免费方案。
  * [todoist.com](https://todoist.com/) - 协作与个人任务管理。免费方案包含:5 个活动项目,项目内五名用户,文件上传最大 5MB,三个过滤器,以及一周活动历史。
  * [Toggl](https://toggl.com/) - 提供两款免费生产力工具。[Toggl Track](https://toggl.com/track/) 是时间管理与跟踪应用,其免费方案提供专为自由职业者设计的无缝时间跟踪与报表。它有不限数量的跟踪记录、项目、客户、标签、报表等。以及用于任务规划的 [Toggl Plan](https://toggl.com/plan/),其面向独立开发者的免费方案提供无限任务、里程碑和时间线。
  * [trello.com](https://trello.com/) - 基于看板的项目管理。个人看板无限,团队看板 10 个。
  * [Tweek](https://tweek.so/) - 简单的每周待办日历与任务管理。
  * [UserJot](https://userjot.com) - 在线聊天、反馈看板、路线图和更新日志,让你的顾客说的每一句话都能传达给构建你产品的人和代理。免费方案:无限帖子、无限用户、3 个管理员角色、2 个反馈看板、路线图、更新日志。
  * [Wikifactory](https://wikifactory.com/) - 带项目、版本控制与问题的产品设计服务。免费方案提供无限项目与协作者以及 3GB 存储。
  * [Yodiz](https://www.yodiz.com/) - 敏捷开发与问题跟踪。最多 3 名用户、项目无限免费。
  * [YouTrack](https://www.jetbrains.com/youtrack/buy/#edition=incloud) - 面向 FOSS 项目的免费托管 YouTrack(InCloud),私有项目也可用(三名用户免费)。包含时间跟踪与敏捷看板
  * [zenhub.com](https://www.zenhub.com) - GitHub 内部唯一的项目管理方案。公开仓库、OSS 和非营利组织免费
  * [zenkit.com](https://zenkit.com) - 项目管理与协作工具。最多 5 名成员、5GB 附件免费。
  * [Zube](https://zube.io) - 项目管理,免费方案支持 4 个项目和 4 名用户。可用 GitHub 集成。

**[⬆️ 回到顶部](#table-of-contents)**

## 存储与媒体处理

  * [AndroidFileHost](https://androidfilehost.com/) - 免费文件分享平台,速度、带宽、文件数、下载次数等均无限制。主要面向 Android 开发相关文件,如 APK 构建、自定义 ROM 与改造等。但看起来也接受其他任何文件。
  * [anon.li Drop](https://anon.li/drop) - 零知识端到端加密文件分享,采用客户端 AES-256-GCM 加密,服务器端完全无法访问数据。通过网站、CLI 或 API 可免费上传单个最大 5GB 的文件,最长有效期可达 3 天。
  * [borgbase.com](https://www.borgbase.com/) - 为 Borg Backup 提供简单安全的异地备份托管。10GB 免费备份空间和两个仓库。
  * [cloudinary.com](https://cloudinary.com/) - 面向网站与应用的图片上传、强大处理、存储与分发,提供 Ruby、Python、Java、PHP、Objective-C 等多种库。免费档每月包含 25 个积分。1 个积分等于 1000 次图片转换、1GB 存储或 1GB CDN 用量。
  * [degoo.com](https://degoo.com/) - 基于 AI 的云存储,最多 20GB 免费,三台设备,5GB 推荐奖励(账号 90 天不活跃)。
  * [dlvr.sh](https://dlvr.sh/) - 面向代理与自动化流程的临时文件投递。免费档包含每 24 小时 10 次投递,支持 API、MCP 和 CLI 访问。
  * [Dropshare](https://dropsha.re) - 零知识文件分享。端到端加密文件分享,采用 AES-256-GCM 加密、客户端处理,服务器端完全无法访问数据。可免费上传单个最大 1GB 的文件,且不收集任何数据。
  * [embed.ly](https://embed.ly/) - 提供在网页中嵌入媒体、响应式图片缩放以及从网页提取元素的 API。每月最多 5000 个 URL、每秒 15 次请求免费
  * [Ente](https://ente.io/) - Ente 是用于照片、视频和 2FA 密钥的端到端加密云。除可自托管外,还提供慷慨的 10GB 永久免费档。免费档用户仅保留数据的单一副本。
  * [file.cafe](https://file.cafe/) - 无需账号即可免费上传单个最大 20GB 的文件;文件 7 天后删除,免费账号则为 30 天。提供开源 CLI,可从终端或 CI 上传。
  * [FileShot.io](https://fileshot.io) - 零知识加密文件分享。AES-256-GCM 浏览器端加密确保文件在上传前已在浏览器中完成加密。发送方和接收方都无需账号。可自托管(MIT 开源)。免费档包含无限上传且不限文件大小。
  * [file.io](https://www.file.io) - 2GB 文件存储。文件在一次下载后自动删除。提供与存储交互的 REST API。速率限制为每分钟一次请求。
  * [freetools.site](https://freetools.site/) - 免费在线工具。转换或编辑文档、图片、音频、视频等。
  * [getpantry.cloud](https://getpantry.cloud/) - 一个简单的 JSON 数据存储 API,非常适合个人项目、黑客马拉松和移动应用!
  * [GoFile.io](https://gofile.io/) - 免费文件分享与存储平台,可通过 Web UI 和 API 使用。文件大小、带宽、下载次数等均无限制。但当文件变得不活跃(超过十天没有下载)时会被删除。
  * [gumlet.com](https://www.gumlet.com/) - 通过 CDN 提供视频与图片托管、处理和流媒体。慷慨的免费档:视频每月 250GB,图片每月 30GB。
  * [icedrive.net](https://www.icedrive.net/) - 简单的云存储服务。10GB 免费存储
  * [image-charts.com](https://www.image-charts.com/) - 无限图片图表生成,带水印
  * [ImageEngine](https://imageengine.io/) - ImageEngine 是易用的全球图片 CDN。60 秒内完成设置。支持 AVIF 和 JPEGXL,提供 WordPress、Magento、React、Vue 插件等。在[这里](https://imageengine.io/developer-program/)领取你的免费开发者账号。
  * [imagekit.io](https://imagekit.io) - 图片 CDN,具备自动优化、实时转换和存储功能,几分钟即可集成进现有环境。免费方案每月包含最多 20GB 带宽。
  * [ImgBB](https://imgbb.com/) - ImgBB 是无限制图片托管服务。把图片拖放到屏幕任意位置即可。单图上限 32MB。上传后即可获取图片直链、BBCode 和 HTML 缩略图。登录可查看上传历史。
  * [Imgbot](https://github.com/marketplace/imgbot) - Imgbot 是一个友好的机器人,帮你优化图片并节省时间。优化后的图片意味着更小的文件体积而不牺牲质量。开源项目免费。
  * [imgen](https://www.jitbit.com/imgen/) - 即时图片生成 API(文字叠加背景、logo),用于 opengraph 图片,免费,无水印,CDN
  * [imgix](https://www.imgix.com/) - 图片缓存、管理与 CDN。免费方案包含 1000 张源图、无限转换和 100GB 带宽
  * [imgduck.com](https://imgduck.com/) - 极简快速的图片托管服务,支持直链和 API。免费档提供 1GB 存储和每月无限请求
  * [internxt.com](https://internxt.com) - Internxt Drive 是零知识文件存储服务,基于绝对隐私和不妥协的安全性。注册即永久获得 10GB 免费空间!
  * [kraken.io](https://kraken.io/) - 以服务的形式为网站性能进行图片优化,免费方案文件最大 1MB
  * [LibreQR](https://libreqr.com) - 注重隐私、无跟踪的免费二维码生成器。免费使用,不收集数据。
  * [MConverter](https://mconverter.eu/) - 批量转换文件。支持多种格式,包括 [AVIF](https://mconverter.eu/convert/to/avif/) 和 JXL。从视频中提取图像帧。压缩 PDF。每 24 小时 15 个文件免费,单个最大 100MB,每批八个处理。
  * [nitropack.io](https://nitropack.io/) - 全自动加速你的网站速度,提供完整前端优化(缓存、图片与代码优化、CDN)。每月最多 5000 次页面浏览免费
  * [npoint.io](https://www.npoint.io/) - 支持协作编辑 schema 的 JSON 存储
  * [MantleDB](https://mantledb.sh) - 面向脚本和小应用的匿名 JSON 存储。无需注册;更新使用 Master AID,公开读取使用只读 RID。免费档包含 1 个存储桶(1MB 限制),并有 72 小时不活跃回收策略。
  * [We.Team](https://www.we.team/en) - 在一处加密、分享、复制和移动你所有云存储中的文件。基础方案提供无限文件传输,单文件最大 250MB,并允许五个加密文件
  * [packagecloud.io](https://packagecloud.io/) - 托管 YUM、APT、RubyGem 和 PyPI 的软件包仓库。免费方案有限,提交申请可获得开源方案
  * [pcloud.com](https://www.pcloud.com/) - 云存储服务。最多 10GB 免费存储
  * [Pinata IPFS](https://pinata.cloud) - Pinata 是在 IPFS 上上传和管理文件的最简单方式。友好的用户界面和 IPFS API 让 Pinata 成为平台、创作者和收藏者最容易使用的 IPFS 固定服务。1GB 存储免费,同时可使用 API。
  * [plot.ly](https://plot.ly/) - 绘制并分享你的数据。免费档包含无限公开文件和十个私有文件
  * [podio.com](https://podio.com/) - 你可以与最多五个人的团队一起使用 Podio 并试用基础方案的功能,用户管理除外
  * [Proton Drive](https://proton.me/drive) - 为文件和重要文档提供超安全云存储。免费方案提供 5gb 存储空间。
  * [QRdx](https://qrdx.dev) - 免费开源二维码生成器,另有不需密钥的图片 API(SVG、PNG、WebP 或 EPS)。免费:无需账号即可生成无限静态二维码,图片 API 每分钟最多 300 次请求,免费账号可获 10 个带扫描分析的动态二维码。
  * [QRtracer](https://qrtracer.io) - 免费二维码生成器,内置扫描分析、批量生成与品牌定制,专注可靠性且无任何广告。
  * [QuickChart](https://quickchart.io) - 生成可嵌入的图片图表、图形和二维码
  * [redbooth.com](https://redbooth.com) - P2P 文件同步,最多 2 名用户免费
  * [resmush.it](https://resmush.it) - reSmush.it 是一个提供免费图片优化的 API。reSmush.it 已在 WordPress、Drupal 或 Magento 等最常见的 CMS 上实现。reSmush.it 是使用最多的图片优化 API,已处理超过七十亿张图片,并且仍然完全免费。
  * [Rixl](https://rixl.com) - 视频、图片和信息流的媒体基础设施 API,提供自适应 HLS 转码、自动优化、分析和多语言 SDK。免费档(0 美元/月)包含 50GB 视频存储、1GB 图片存储、最多 3 名团队成员和每小时 100 次 API 调用。
  * [sirv.com](https://sirv.com/) - 智能图片 CDN,支持即时图片优化与缩放。免费档包含 500MB 存储和 2GB 带宽。
  * [SlingSite](https://slingsite.github.io) - 为你的图片和视频创建所有优化版本。免费。批量处理。每张图片可获得以下格式:AVIF、WEBP 和 JPG,以及所选的三种分辨率(桌面、平板、移动)。视频可获得:WebM(VP9 编码)、MP4(HEVC 即 H.265 编码)和 MP4(AVC 即 H.264 编码),外加首帧封面图。
  * [sync.com](https://www.sync.com/) - 端到端云存储服务。5GB 免费存储
  * [Tigris](https://www.tigrisdata.com/) - 兼容 S3 的对象存储,无出口流量费。免费档包含每月 5GB 存储、10000 次写入请求和 100000 次读取请求,无需绑卡。
  * [tinypng.com](https://tinypng.com/) - 压缩和缩放 PNG 与 JPEG 图片的 API,每月提供 500 次免费压缩
  * [transloadit.com](https://transloadit.com/) - 处理文件上传以及视频、音频、图片、文档的编码。开源项目、慈善机构以及通过 GitHub 学生开发者包的学生免费。商业应用可获 2GB 免费试用额度
  * [twicpics.com](https://www.twicpics.com) - 响应式图片即服务。提供图片 CDN、媒体处理 API 和用于自动化图片优化的前端库。每月最多 3GB 流量免费。
  * [uploadcare.com](https://uploadcare.com/hub/developers/) - Uploadcare 基于前沿算法提供由终极工具包构建的媒体流水线。所有功能对开发者完全免费:文件上传 API 和 UI、图片 CDN 与源服务、自适应分发和智能压缩。免费档有 3000 次上传、3GB 流量和 3GB 存储。
  * [VaocherApp QR Code Generator](https://www.vaocherapp.com/qr-code-generator) - 为礼品卡、礼品券和促销活动轻松创建自定义二维码。支持自定义样式、颜色、logo...

**[⬆️ 回到顶部](#table-of-contents)**

## 设计与 UI

  * [app.page](https://app.page) - 用于构建应用商店所要求的落地页、支持页和隐私页的网站构建器。1 个应用免费,并包含全部主题、多语言支持、带一个小 app.page 徽章的免费子域名以及托管。它还有一个免费的截图生成器,无需账号。
  * [Beste](https://beste.co) - 基于 shadcn/ui 区块的组合优先网站构建器。免费方案允许你绑定自己的自定义域名,并包含无限页面、多语言支持、博客、表单和托管。
  * [BoxySVG](https://boxy-svg.com) - 可安装的免费 Web 应用,用于绘制 SVG 并导出为 SVG、PNG、jpeg 等其他格式。
  * [BrandIcons](https://brandicons.dev) - Favicon API。基于 AI 为没有图标甚至没有 Web 服务器的域名发现图标。免费档包含每月 500000 次请求(需署名)。
  * [Calendar Icons Generator](https://calendariconsgenerator.app/) - 一键生成整年独一无二的图标,绝对免费
  * [Canva](https://canva.com) - 免费在线设计工具,用于创作视觉内容。
  * [CodedThemes](https://codedthemes.com/) - 提供精心打造的管理后台仪表盘与 UI 套件,旨在简化并加速现代 Web 开发。
  * [Excalidraw](https://excalidraw.com/) - 免费在线绘图文档网页,支持免费保存到本地和导出。
  * [figma.com](https://www.figma.com) - 面向团队的在线协作设计工具;免费档包含无限文件和无限查看者,最多 2 名编辑者和三个项目。
  * [Flows](https://flows.sh/) - 完全可定制的产品采用平台,用于构建新手引导和用户参与体验。每月最多 250 名被跟踪用户免费。
  * [JoyDemo](https://joydemo.com) - 为你的网站或应用创建可交互、可点击的演示。免费且演示数与浏览量无限。
  * [lensdump.com](https://lensdump.com/) - 免费云图片托管。
  * [Logo.dev](https://www.logo.dev) - 覆盖 4400 万+ 品牌的公司 logo API,调用起来如同请求一个 URL 一样简单。前 10000 次 API 调用免费。
  * [logoapi.sh](https://logoapi.sh/) - 公司 logo API,无需密钥或注册,是理想中的 Clearbit logo API 替代品,可为任意域名提供 SVG logo。每个站点每月 200 万次请求免费。
  * [marvelapp.com](https://marvelapp.com/) - 设计、原型与协作,免费方案限一名用户和一个项目。
  * [Mindmup.com](https://www.mindmup.com/) - 思维导图无限且免费,并存储在云端。你的思维导图随处可用、即时可访问,任何设备皆可。
  * [Mockplus iDoc](https://www.mockplus.com/idoc) - Mockplus iDoc 是强大的设计协作与交付工具。免费方案包含三名用户和五个项目,所有功能均可用。
  * [photopea.com](https://www.photopea.com) - 免费、高级的在线设计编辑器,采用 Adobe Photoshop 界面,支持 PSD、XCF 和 Sketch 格式(Adobe Photoshop、Gimp 和 Sketch App)。
  * [Plasmic](https://www.plasmic.app/) - 快速、易用且强大的 Web 设计工具与页面构建器,可集成进你的代码库。构建响应式页面或复杂组件;可选用代码扩展;并发布到生产网站与应用。
  * [Proto.io](https://www.proto.io) - 无需编码即可创建完全可交互的 UI 原型。免费试用结束后即可使用免费档。免费档包含一名用户、一个项目、五个原型、100MB 在线存储以及 proto.io 应用的预览。
  * [Quant Ux](https://quant-ux.com/) - Quant Ux 是一款原型与设计工具。- 它完全免费,同时也是开源的。
  * [Shadcn Studio](https://shadcnstudio.com/theme-editor) - 在不同组件和布局中预览你的主题更改。
  * [Canva](https://www.canva.com/mockups/) - 创建产品样机,200 个免费样机。
  * [SVGicons.com](https://svgicons.com/) - 收录 31.2 万+ 开源 SVG 图标的免费搜索引擎,并提供可直接使用的 SVG、React、Vue、HTML 和 CSS 代码。
  * [TeleportHQ](https://teleporthq.io/) - 低代码前端设计与开发平台。TeleportHQ 是协作式前端平台,可即时创建并发布无头静态网站。三个免费项目、无限协作者和免费代码导出。
  * [Umso](https://www.umso.com/) - 为你的初创公司生成、编辑并发布漂亮的网站和落地页,全程无需代码。免费方案覆盖一个网站,含主页、博客和免费子域名,带有 Umso 品牌标识。
  * [Unicorn Platform](https://unicornplatform.com/) - 轻松上手、含托管的落地页构建器。一个网站免费。
  * [Updrafts.app](https://updrafts.app) - 面向基于 tailwindcss 设计的所见即所得网站构建器。非商业用途免费。
  * [Webflow](https://webflow.com) - 带动画和网站托管的所见即所得网站构建器。两个项目免费。
  * [Webstudio](https://webstudio.is/) - Webflow 的开源替代品。免费方案在其域名下提供无限网站。五个网站可绑定自定义域名。每月 10000 次页面浏览。2GB 资源存储。
  * [whimsical.com](https://whimsical.com/) - 协作流程图、线框图、便签和思维导图。最多创建 4 个免费看板。
  * [Zeplin](https://zeplin.io/) - 设计师与开发者协作平台。展示设计稿、资源和风格指南。一个项目免费。
  * [WrapPixel](https://www.wrappixel.com/) - 下载由 Angular、React、VueJs、NextJS 和 NuxtJS 打造的高质量免费与高级管理后台仪表盘模板!用于更快构建你应用的 HTML 主题与 UI 套件!
  * [Themeselection](https://themeselection.com/) - 精选高质量、现代设计、专业且易用的免费管理后台仪表盘模板,
  * [AdminMart](https://adminmart.com/) - 由 Angular、Bootstrap、React、VueJs、NextJS 和 NuxtJS 打造的高质量免费与高级管理后台及网站模板!

**[⬆️ 回到顶部](#table-of-contents)**

## 地图数据可视化

  * [Clockwork Micro](https://clockworkmicro.com/) - 精准如钟表的地图工具。每月 50000 次免费查询(地图瓦片、db2vector、高程)。
  * [Foursquare](https://developer.foursquare.com/) - 来自 Places API 和 Pilgrim SDK 的位置发现、场所搜索和情境感知内容。
  * [geoapify.com](https://www.geoapify.com/) - 矢量与栅格地图瓦片、地理编码、地点、路径规划、等时线 API。每天 3000 次免费请求。
  * [geocod.io](https://www.geocod.io/) - 通过 API 或 CSV 上传进行地理编码。每天 2500 次免费查询。
  * [geocodify.com](https://geocodify.com/) - 通过 API 或 CSV 上传进行地理编码与地理解析。每月 10000 次免费查询。
  * [geojs.io](https://www.geojs.io/) - 高可用的 REST/JSON/JSONP IP 地理位置查询 API。
  * [Geokeo api](https://geokeo.com) - 带语言纠错等更多功能的地理编码 API。覆盖全球。每天 2500 次免费查询
  * [graphhopper.com](https://www.graphhopper.com/) - 为路径规划、路线优化、距离矩阵、地理编码和地图匹配提供免费开发者套餐。
  * [here](https://developer.here.com/) - 面向地图与位置感知应用的 API 和 SDK。每月 250000 次事务免费。
  * [IPGeolocation.io](https://ipgeolocation.io/) - 免费开发者方案包含每天 1000 点 API 额度,并允许生产环境和商业用途。
  * [ipstack](https://ipstack.com/) - 通过 IP 地址定位并识别网站访客
  * [LatLng](https://www.latlng.work) - 地理编码、反向地理编码、地点、静态地图和矢量地图瓦片 API。免费档包含每天 3000 次地理编码请求、每天 300 次反向地理编码请求和每天 100 张静态地图图片。
  * [locationiq.com](https://locationiq.com/) - 地理编码、地图与路径规划 API。每天 5000 次请求免费。
  * [mapbox.com](https://www.mapbox.com/) - 地图、地理空间服务以及用于展示地图数据的 SDK。
  * [mapmira.com](https://mapmira.com/) - 地图瓦片、地理编码、路径规划和地图匹配 API。每月免费:25000 次地图加载、100000 个原始瓦片、30000 个搜索单元、20000 个路径规划单元和 10000 个匹配单元。
  * [mapricot.com](https://mapricot.com/) - 免费地图瓦片,以及地理编码、地点、路径规划和 IP 查询 API。每 30 天 250000 次免费请求。
  * [maps.stamen.com](https://maps.stamen.com/) - 免费地图瓦片与瓦片托管。
  * [maptiler.com](https://www.maptiler.com/cloud/) - 矢量地图、地图服务以及用于地图可视化的 SDK。免费矢量瓦片每周更新,并提供四种地图样式。
  * [nominatim.org](https://nominatim.org/) - OpenStreetMap 的免费地理编码服务,提供全球地址搜索功能和反向地理编码能力。
  * [opencagedata.com](https://opencagedata.com) - 聚合 OpenStreetMap 及其他开放地理数据源的地理编码 API。每天 2500 次免费查询。
  * [opengeocoding.com](https://opengeocoding.com) - 源码可用的 Rust 地理编码器:基于开放数据的地址搜索、自动补全和反向地理编码。可自托管或使用托管 API。每月 50000 次免费查询。
  * [osmnames](https://osmnames.org/) - 地理编码,搜索结果按相关 Wikipedia 页面的热度排序。
  * [positionstack](https://positionstack.com/) - 全球地点和坐标的免费地理编码。个人使用每月 25000 次请求。
  * [stadiamaps.com](https://stadiamaps.com/) - 地图瓦片、路径规划、导航及其他地理空间 API。非商业用途与测试每月 200000 免费额度。
  * [SqlInt](https://sqlint.com) — 浏览器内 SQL 工作区,提供免费工具,包括 JOIN 可视化器、SQL 格式化器、CSV/JSON 转 SQL 转换器,以及练习题,无需账号或信用卡。
  * [WayMatrix](https://www.waymatrix.io) - 为北美提供出行时长与距离矩阵、路线规划和等时圈 API。免费方案每月覆盖 25000 个元素,无需绑卡。
  * [waymorphic.com](https://waymorphic.com/) - 矢量地图瓦片(OpenMapTiles schema)、MapLibre 样式、地理编码与反向地理编码 API。无需 API 密钥、无请求限制,采用公平使用政策。

**[⬆️ 回到顶部](#table-of-contents)**

## 软件包构建系统

  * [build.opensuse.org](https://build.opensuse.org/) - 面向多个发行版(SUSE、EL、Fedora、Debian 等)的软件包构建服务。
  * [copr.fedorainfracloud.org](https://copr.fedorainfracloud.org) - 基于 Mock 的 Fedora 与 EL RPM 构建服务。
  * [help.launchpad.net](https://help.launchpad.net/Packaging) - Ubuntu 与 Debian 构建服务。

**[⬆️ 回到顶部](#table-of-contents)**

## IDE 与代码编辑


  * [Android Studio](https://developer.android.com/studio) - Android Studio 提供在各类 Android 设备上构建应用的最快工具。开源 IDE 对所有人免费,是最佳的 Android 应用开发环境。支持 Windows、Mac、Linux,甚至 ChromeOS!
  * [Apache Netbeans](https://netbeans.apache.org/) - 开发环境、工具平台和应用程序框架。
  * [apiary.io](https://apiary.io/) - 协作式设计 API,可即时生成 API 模拟和文档(免费:无限 API 蓝图和无限用户,含一个管理员账户及托管文档)。
  * [BBEdit](https://www.barebones.com/) - BBEdit 是一款流行且可扩展的 macOS 编辑器。Free Mode 提供[强大的核心功能集](https://www.barebones.com/products/bbedit/comparison.html),并可升级获得高级功能。
  * [Binder](https://mybinder.org/) - 将 Git 仓库转换为一组交互式笔记本。这是一项免费的公共服务。
  * [BlueJ](https://bluej.org) - 一款为初学者设计的免费 Java 开发环境,全球数百万用户在使用。由 Oracle 提供支持,简洁的 GUI 帮助初学者入门。
  * [Brackets](https://brackets.io/) - Brackets 是一款专为 Web 开发设计的开源文本编辑器。轻量、易用且高度可定制。
  * [cacher.io](https://www.cacher.io) - 代码片段整理工具,支持标签和 100+ 编程语言。
  * [cocalc.ai](https://cocalc.ai/) - 云端协作计算。通过浏览器访问完整 Ubuntu,内置协作功能以及大量数学、科学、数据科学免费软件,预装:Python、LaTeX、Jupyter Notebooks、SageMath、scikitlearn 等。
  * [Code::Blocks](https://codeblocks.org) - 免费的 Fortran 与 C/C++ IDE。开源,支持 Windows、macOS 和 Linux。
  * [Codeground](https://codeground.ai/) - 免费浏览器 IDE 与 playground,支持 15+ 语言以及 Postgres、MySQL、MongoDB 和 Redis。可分享的代码片段、编程面试和云端工作区。免费 playground 无需安装。
  * [codiga.io](https://codiga.io/) - 编码助手,让你直接在 IDE 中搜索、定义和复用代码片段。个人和小型组织免费使用。
  * [Components.studio](https://webcomponents.dev/) - 独立编写组件代码,以 story 形式可视化、测试并发布到 npm。
  * [Eclipse Che](https://www.eclipse.dev/che/) - 面向开发团队、基于 Web 且 Kubernetes 原生的多语言 IDE。开源且由社区驱动。由 Red Hat 托管的在线实例可在 [workspaces.openshift.com](https://workspaces.openshift.com/) 访问。
  * [ForgeCode](https://forgecode.dev/) - 支持 AI 的结对编程工具,兼容 Claude、GPT4 Series、Grok、Deepseek、Gemini 及所有前沿模型。原生支持你的 CLI,并可与任意 IDE 无缝集成。免费套餐包含本地处理的基础 AI 模型访问。
  * [GetVM](https://getvm.io) - 即开即用的免费 Linux 与 IDE Chrome 侧边栏。免费套餐包括每天 5 个 VM。
  * [JDoodle](https://www.jdoodle.com) - 支持 60 多种编程语言的在线编译器和编辑器,免费套餐的 REST API 代码编译每天最多 200 个 credits。
  * [jetbrains.com](https://jetbrains.com/products.html) - 生产力工具、IDE 和部署工具(即 [IntelliJ IDEA](https://www.jetbrains.com/idea/)、[PyCharm](https://www.jetbrains.com/pycharm/) 等)。学生、教师、开源项目和用户组可免费获得许可证。
  * [JSONPlaceholder](https://jsonplaceholder.typicode.com/) - 一些返回 JSON 格式假数据的 REST API 端点。如果你想在本地运行服务器,源代码也可获取。
  * [Lazarus](https://www.lazarus-ide.org/) - Lazarus 是一款与 Delphi 兼容的跨平台快速应用开发 IDE。
  * [LiveCodes](https://livecodes.io) - 支持 90+ 语言/框架的开源客户端代码 playground。项目可保存、导出、分享、同步、部署(到 GitHub Pages)并嵌入网页。适配移动端。可自托管。无限使用免费。无需账户。
  * [MarsCode](https://www.marscode.com/) - 一款免费的 AI 驱动云端 IDE。
  * [micro-jaymock](https://micro-jaymock.now.sh/) - 用于生成假 JSON 数据的微型 API 模拟微服务。
  * [mockaroo](https://mockaroo.com/) - Mockaroo 让你以 CSV、JSON、SQL 和 Excel 格式生成逼真的测试数据。你还可以为后端 API 创建 mock。
  * [Mocklets](https://mocklets.com) - 基于 HTTP 的 mock API 模拟器,帮助模拟 API 以实现更快的并行开发和更全面的测试,提供终身免费套餐。
  * [OneCompiler](https://onecompiler.com/) - 免费在线编译器,支持 70+ 语言,包括 Java、Python、C++、JavaScript。
  * [OnlineCompiler.io](https://onlinecompiler.io/) - 支持 46 种语言的在线编译器和代码执行 API。编辑器免费且无需登录,免费 API 套餐包括每月 100,000 次运行。
  * [OnlineGDB](https://onlinegdb.com) - 一款免费在线 IDE,支持 40+ 语言并预装大量库;还提供调试选项、编译标志、教程和问答页面!
  * [pterocos](https://pterocos.eu.org) - 面向前端开发者的免费开源浏览器编程环境。使用 VS Code 级编辑器 (monaco) 编写 html、css 和 js,支持实时预览、scss/typeScript/babel,以及用于调试和建议的 AI 聊天助手。所有项目保存在本地存储。永久免费——无需账户。
  * [Paiza](https://paiza.cloud/en/) - 在浏览器中开发 Web 应用,无需任何设置。免费套餐提供一台服务器,生命周期为 24 小时,每天运行 4 小时,配 2 核 CPU、2 GB 内存和 1 GB 存储。
  * [PHPSandbox](https://phpsandbox.io/) - 在线 PHP 开发环境
  * [RunMat](https://runmat.com/sandbox) - 浏览器中 GPU 加速的数值计算 IDE。编写并运行 MATLAB 语法的 .m 文件,通过 WebAssembly 和 WebGPU 自动进行 GPU 加速。无需安装、无需账户、无许可费用。开源运行时,支持 CLI、NPM 包和 Jupyter 内核。
  * [SoloLearn](https://code.sololearn.com) - 适合运行代码片段的云端编程 playground。支持多种编程语言。运行代码无需注册,但在其平台保存代码则需要。还为初学者和中级程序员提供免费课程。
  * [stackblitz.com](https://stackblitz.com/) - 在线/云端代码 IDE,可创建、编辑和部署全栈应用。支持任何流行的基于 NodeJs 的前端和后端框架。创建新项目的短链接:[https://node.new](https://node.new)。
  * [Sublime Text](https://www.sublimetext.com/) - Sublime Text 是一款流行、多功能且高度可定制的文本编辑器,用于编码和文本编辑任务。
  * [Visual Studio Code](https://code.visualstudio.com/) - 重新定义并针对构建和调试现代 Web 与云应用进行优化的代码编辑器。由 Microsoft 开发。
  * [Visual Studio Community](https://visualstudio.microsoft.com/vs/community/) - 功能齐全的 IDE,拥有数千个扩展、跨平台应用开发(可下载 iOS 和 Android 的 Microsoft 扩展)、桌面、Web 和云开发、多语言支持(C#、C++、JavaScript、Python、PHP 等)。
  * [VSCodium](https://vscodium.com/) - 社区驱动、无遥测/跟踪、自由许可的 Microsoft 编辑器 VSCode 二进制发行版
  * [wakatime.com](https://wakatime.com/) - 通过文本编辑器插件量化你的编码活动数据,提供免费限额套餐。
  * [Wave Terminal](https://waveterm.dev/) - Wave 是一款开源、跨平台的终端,工作流无缝衔接。可内联渲染任何内容。保存会话和历史。基于开放 Web 标准。支持 MacOS 和 Linux。

**[⬆️ Back to Top](#table-of-contents)**

## 分析与事件统计
  * [A7s](https://a7s.ai/) - 面向 AI 智能体时代的网站分析,可分别追踪人类与 AI 流量、收入归因、GSC SEO 雷达,并提供远程 MCP 服务器。免费套餐包括 5 个站点、每月 10 万次人类页面浏览、不计费的 AI 流量和自定义事件,以及永久保留的每日汇总。
  * [amplitude.com](https://amplitude.com/) - 每月 100 万个事件,最多 2 个应用
  * [AppFit](https://appfit.io) - AppFit 是一款集分析与产品管理于一体的综合工具,旨在实现跨平台无缝管理分析和产品更新。免费套餐包括每月 10,000 个事件、产品日志和每周洞察。
  * [Aptabase](https://aptabase.com) - 面向移动和桌面应用的开源、注重隐私、简单易用的分析工具。提供 Swift、Kotlin、React Native、Flutter、Electron 等众多 SDK。每月 20,000 个事件以内免费。
  * [Avo](https://avo.app/) - 简化的分析发布工作流。单一可信来源的追踪计划、类型安全的分析追踪库、应用内调试器和数据可观测性,在发布前发现所有数据问题。两名工作区成员及 1 小时数据可观测性回溯免费。
  * [Beampipe.io](https://beampipe.io) - Beampipe 是一款简单、注重隐私的网站分析工具。最多 5 个域名、每月 1 万次页面浏览免费。
  * [Cabin](https://withcabin.com) - 隐私优先、无 cookie 的网站分析,提供每页碳排放估算,并带有面向 AI 助手的 MCP 服务器。免费套餐:1 个站点,每月 1 万次页面浏览。
  * [Clicky](https://clicky.com) - 网站分析平台。免费套餐支持一个网站、3000 次访问分析。
  * [counter.dev](https://counter.dev) - 简单因而注重隐私的网站分析。免费或随意捐款付费。
  * [Datasense](https://usedatasense.com/) - 网站分析,带 JavaScript 错误追踪、目标转化和收入归因。免费套餐:1 个站点,每月 5,000 个事件。
  * [DevDome](https://devdome.com) - 面向 WordPress 的无 cookie 网站分析,将人类访客与机器人和 AI 爬虫分开统计。免费套餐:无限站点、每月 50,000 次人类页面浏览、90 天数据保留。
  * [DocBeacon](https://docbeacon.io) - 安全的文档分享,带文档追踪和互动分析。免费套餐支持最多 20 个 PDF 文档(最大 10 MB)、10 个联系人,每个文档 2 次分享,并提供浏览下载、时长和互动的基础分析。
  * [Dwh.dev](https://dwh.dev) - 数据云可观测性解决方案(Snowflake)。个人使用免费。
  * [Expensify](https://www.expensify.com/) - 费用报告,免费个人报销审批工作流
  * [Fivetran](https://www.fivetran.com/) - 反向 ETL 与运营分析平台。从数据仓库向 60+ SaaS(如 Salesforce、Zendesk 或 Amplitude)同步 10 个字段。
  * [getinsights.io](https://getinsights.io) - 注重隐私、无 cookie 的分析,每月 3k 事件以内免费。
  * [Gizmo Analytics](https://gizmoanalytics.io/) - 面向管理大量站点用户的简单分析。可手动安装,或让 Claude/Cursor 替你完成。每月 1 万次事件以内免费。
  * [GoatCounter](https://www.goatcounter.com/) - GoatCounter 是一款开源网站分析平台,可作为托管服务(非商业用途免费)或自托管应用使用。旨在提供简单易用且有意义的、注重隐私的网站分析,作为 Google Analytics 或 Matomo 的替代方案。免费套餐面向非商业用途,包括无限站点、六个月数据保留和每月 10 万次页面浏览。
  * [Google Analytics](https://analytics.google.com/) - Google Analytics
  * [heap.io](https://heap.io) - 自动捕获 iOS 或 Web 应用中的每一个用户操作。每月 1 万次会话以内免费。
  * [Hightouch](https://hightouch.com/) - Hightouch 是一个反向 ETL 平台,帮助你把客户数据从数据仓库同步到 CRM、营销和支持工具。免费套餐提供一个数据同步目的地。
  * [HitKeep](https://hitkeep.com/) - 注重隐私的开源网站与产品分析平台,免费云套餐支持 3 个网站、3 名团队成员、60 天数据保留,含 AI 分析、目标、漏斗、事件和访问统计。
  * [Hotjar](https://contentsquare.com/) - 网站分析与报告。免费套餐允许每天 2000 次页面浏览。每天 100 个快照(最大容量:300)。三个快照热力图可保存 365 天。团队成员数不限。还包括应用内和独立调查、带截图的反馈小组件。免费套餐允许创建 3 个调查和 3 个反馈小组件,每月收集 20 份回复。
  * [Lyssna](https://www.lyssna.com/) - 在真实用户身上测试设计和原型并追踪访客。免费套餐包括无限次快速研究、三个席位和 15 份自主招募的测试或调查回复。
  * [Mixpanel](https://mixpanel.com/) - 每月 10 万追踪用户,无限数据历史和席位,美国或欧盟数据驻留
  * [Moesif](https://www.moesif.com) - 面向 REST 和 GraphQL 的 API 分析。(每月 500,000 次 API 调用以内免费)
  * [PostHog](https://posthog.com) - 完整的产品分析套件,每月 100 万个追踪事件以内免费。还提供无限应用内调查,每月 250 份回复。
  * [Pug](https://pug.sh) - 开源产品分析,支持自动捕获、趋势、漏斗、留存、用户流程和统一用户画像。免费套餐包括每月 100,000 个事件和 1 年数据保留。
  * [Repohistory](https://repohistory.com) - 追踪 GitHub 仓库流量历史超过 14 天的美观仪表盘。免费套餐允许用户监控单个仓库的流量。
  * [Row Zero](https://rowzero.com) - 极速、可连接的电子表格。直接连接数据数据库、S3 和 API。即时导入、分析、绘图和分享数百万行数据。三个免费(永久)工作簿。
  * [RudderStack](https://rudderstack.com/) - 事件流式传输到 200+ 目的地和数据仓库,外加反向 ETL。附带 MCP 服务器和面向 AI 智能体的 CLI。每月 25 万个事件永久免费。
  * [Rybbit](https://rybbit.io) - 开源、无 cookie 的 Google Analytics 替代方案,直观 10 倍。免费套餐每月 3,000 个事件。
  * [Seline](https://seline.so) - Seline 是一款简单且私密的网站和产品分析工具。无 cookie、轻量、独立。免费套餐包括每月 3,000 个事件,并可访问我们所有功能,如仪表盘、用户旅程、漏斗等。
  * [Spreelytics](https://spreelytics.com) - 隐私优先的网站和产品分析 SaaS,可追踪你的收入来源。免费套餐:每月 100 万个事件,无限项目与团队成员,并包含大部分所需功能,如仪表盘、目标、漏斗、AI 爬虫、收入等等。
  * [StatCounter](https://statcounter.com/) - 网站访客分析。免费套餐分析最近 500 名访客。
  * [Stats4U](https://www.stats4u.net/) - 一个自 2006 年起在波兰运营的访客计数器和网站统计服务。网站所有者选择一种计数器设计,复制代码并粘贴到其站点即可;无需账户。完全免费,无付费套餐。隐私优先:Stats4U 不设置 cookie,计数器数据在欧盟境内运营商自己的服务器上处理。
  * [Statsig](https://statsig.com) - 覆盖分析、功能开关和 A/B 测试的一体化平台。每月 100 万个计量事件以内免费。
  * [TraceLog](https://tracelog.io/) - 面向电商的 AI 分析。用自然语言询问你的分析问题,获得可执行的建议,并通过 AI 驱动的洞察提升收入。每月 1 万次事件以内免费。
  * [Trackingplan](https://www.trackingplan.com/) - 自动检测数字分析、营销数据和像素问题,维护最新的追踪计划,促进无缝协作。将其部署到具有真实流量的生产环境,或在不写代码的情况下为回归测试添加分析覆盖。
  * [TrackWith Dicloud](https://dicloud.net/trackwith-privacy-focused-analytics/) - 免费轻量、注重隐私的 Google Analytics 替代方案。无限页面浏览、无限访客、无限页面热力图与目标追踪。最多 3 个域名、每域名 600 次会话回放免费。
  * [TruVisits](https://truvisits.app) - 隐私优先的 Web 与产品分析平台,只统计人类访问并过滤机器人,支持目标、漏斗、旅程、错误,并提供面向 AI 助手的 MCP。免费套餐:无限站点、每月 25,000 次人类页面浏览,前 30 天为 50,000 次,数据保留 6 个月。
  * [Umami](https://umami.is/) - 简单、快速、注重隐私的开源 Google Analytics 替代方案。

**[⬆️ Back to Top](#table-of-contents)**

## 访客会话录制

  * [FullStory.com](https://www.fullstory.com) - 每月 1,000 次会话,数据保留一个月,三个用户席位。更多信息见[此处](https://help.fullstory.com/hc/en-us/articles/360020623354-FullStory-Free-Edition)。
  * [howuku.com](https://howuku.com) - 追踪用户交互、参与度和事件。每月 5,000 次访问以内免费
  * [inspectlet.com](https://www.inspectlet.com/) - 一个网站每月 2,500 次会话免费
  * [LogRocket.com](https://www.logrocket.com) - 每月 1,000 次会话,30 天保留、错误追踪、实时模式
  * [Microsoft Clarity](https://clarity.microsoft.com/) - 完全免费的会话录制,"无流量限制"、无项目限制、无采样
  * [mouseflow.com](https://mouseflow.com/) - 一个网站每月 500 次会话免费
  * [OpenReplay.com](https://www.openreplay.com) - 开源会话回放,附带用于复现 bug 的开发工具、用于实时支持的直播会话和产品分析套件。每月一千次会话,可访问所有功能,7 天保留。
  * [Reactflow.com](https://www.reactflow.com/) - 每个网站:每天 1,000 次页面浏览、三个热力图、三个小组件,免费 bug 追踪
  * [smartlook.com](https://www.smartlook.com/) - Web 和移动应用免费套餐(每月 1500 次会话)、三个热力图、一个漏斗、1 个月数据历史
  * [UXtweak.com](https://www.uxtweak.com/) - 录制并观看访客如何使用你的网站或应用。小型项目无限时长免费

**[⬆️ Back to Top](#table-of-contents)**

## 国际手机号码验证 API 与 SDK

  * [CheckThatPhone](https://checkthatphone.com) - 面向美国和加拿大号码的电话号码验证与运营商查询 API。绑定银行卡后每月 500 次 API 查询免费
  * [numverify](https://numverify.com/) - 全球电话号码验证与查询 JSON API。每月 100 次 API 请求
  * [veriphone](https://veriphone.io/) - 免费、快速、可靠的 JSON API 全球电话号码验证。每月 1000 次请求

**[⬆️ Back to Top](#table-of-contents)**

## 支付与账单集成

  * [Adapty.io](https://adapty.io/) - 一站式解决方案,配备开源 SDK,为 iOS、Android、React Native、Flutter、Unity 或 Web 应用集成移动应用内订阅。每月收入 1 万美元以内免费。
  * [AllRatesToday](https://allratestoday.com) - 覆盖 150+ 货币的实时中间市场汇率,提供官方 JavaScript、Python 和 PHP SDK。免费套餐通过 HTTPS 提供每月 300 次请求。
  * [Autumn](https://useautumn.com/) - 面向 SaaS 的账单基础设施:定价模型、权益、用量追踪与结算。免费套餐包括每月 25,000 账单量、10,000 名客户和 1,000 万次 API 请求。
  * [BillDog.io](https://billdog.io/)  - 应用内订阅付费墙、A/B 测试、产品分析和消息推送,提供 iOS、Android、React Native、Flutter、Unity 和 Web 的 SDK。追踪收入每月 3,000 美元以内、每月 100 万个分析事件免费。
  * [Canjean](https://canjean.com/exchange-rate-api) - 面向 150+ 货币的免费汇率 API,提供 JSON、CSV 和纯文本格式,无需 API 密钥或注册。
  * [Churnkey](https://churnkey.co) - 面向订阅业务的取消流程(开源)、流失指标和收入分析。永久免费。
  * [Currencyapi](https://currencyapi.com) - 免费的货币换算和汇率数据 API。个人使用每月 300 次请求免费,每分钟 10 次请求。
  * [CurrencyApi](https://currencyapi.net/) - 法定货币与加密货币的实时汇率,以 JSON 和 XML 格式提供。免费套餐每月 1,250 次 API 请求。
  * [CurrencyFreaks](https://currencyfreaks.com/) - 提供当前和历史货币汇率。提供免费 DEVELOPER 套餐,每月 1000 次请求。
  * [currencylayer](https://currencylayer.com/) - 为你的业务提供可靠的汇率和货币换算,每月 100 次 API 请求免费。
  * [exchangerate-api.com](https://www.exchangerate-api.com) - 易于使用的货币换算 JSON API。免费套餐每天更新一次,每月限 1,500 次请求。
  * [FraudLabsPRO](https://www.fraudlabspro.com) - 帮助商户预防支付欺诈和拒付。提供免费 Micro 套餐,每月 500 次查询。
  * [FxRatesAPI](https://fxratesapi.com) - 提供实时和历史汇率。免费套餐需署名。
  * [Moesif API Monetization](https://www.moesif.com/) - 通过按用量计费从 API 创造收入。可连接 Stripe、Chargebee 等。免费套餐每月 30,000 个事件。
  * [ParityVend](https://www.ambeteco.com/ParityVend/) - 根据访客所在地自动调整价格,帮助业务全球化并触达新市场(购买力平价)。免费套餐包括每月 7,500 次 API 请求。
  * [Qonversion](https://qonversion.io/) - 一体化跨平台订阅管理平台,提供分析、A/B 测试、Apple Search Ads、远程配置和增长工具,用于优化应用内购买和变现。兼容 iOS、Android、React Native、Flutter、Unity、Cordova、Stripe 和 Web。追踪收入每月 1 万美元以内免费。
  * [RevenueCat](https://www.revenuecat.com/) - 应用内购买与订阅的托管后端(iOS 和 Android)。追踪收入每月 2,500 美元以内免费。
  * [UsageRail](https://usagerail.com/) - 为付费 API 提供 API 密钥、速率限制、配额和按用量计费,在你自己的服务器内检查,无需网关。计费金额每月 1,000 美元以内、每月 100 万次请求免费。
  * [vatlayer](https://vatlayer.com/) - 即时 VAT 号验证和欧盟 VAT 税率 API,每月 100 次 API 请求免费

**[⬆️ Back to Top](#table-of-contents)**

## Docker 相关

  * [Appish](https://appi.sh/) - 只需一次 docker push 即可为演示托管 Docker 容器。免费套餐包括 1 个槽位、2 小时会话。
  * [Container Registry Service](https://container-registry.com/) - 基于 Harbor 的容器管理解决方案。免费套餐为私有仓库提供 1 GB 存储。
  * [Docker Hub](https://hub.docker.com) - 一个免费私有仓库和无限公开仓库,用于构建和存储 Docker 镜像
  * [quay.io](https://quay.io/) - 构建和存储容器镜像,公开仓库无限免费
  * [ttl.sh](https://ttl.sh/) - 匿名且临时的 Docker 镜像仓库

**[⬆️ Back to Top](#table-of-contents)**

## 开发者博客平台

  * [AyeDot](https://ayedot.com/) - 以现代多媒体短格式 Miniblogs 的形式,与世界免费分享你的想法、知识和故事。
  * [BearBlog](https://bearblog.dev/) - 极简、基于 Markdown 的博客和网站构建器。
  * [Dev.to](https://dev.to/) - 程序员分享想法、互相帮助成长的地方。
  * [Hashnode](https://hashnode.com/) - 让开发者无烦恼的博客软件!
  * [Medium](https://medium.com/) - 对你关心的事情做更有深度的思考。
  * [JustBlogged](https://justblogged.com) - 免费博客平台,支持自定义域名,全球访问速度快。

**[⬆️ Back to Top](#table-of-contents)**

## 评论系统

  * [GraphComment](https://graphcomment.com/) - GraphComment 是一个评论平台,帮助你从网站受众中建立活跃的社区。
  * [IntenseDebate](https://intensedebate.com/) - 功能丰富的评论系统,适用于 WordPress、Tumblr、Blogger 和许多其他网站平台。
  * [Remarkbox](https://www.remarkbox.com/) - 开源托管评论平台,"一名管理员管理若干域名,完全控制行为与外观",随意付费
  * [Utterances](https://utteranc.es/) - 基于 GitHub issues 构建的轻量评论小组件。用 GitHub issues 实现博客评论、wiki 页面等!

**[⬆️ Back to Top](#table-of-contents)**

## 截图 API

  * [ApiFlash](https://apiflash.com) - 基于 Aws Lambda 和 Chrome 的截图 API。支持整页截图、捕获时机和视口尺寸。
  * [microlink.io](https://microlink.io/) - 将任何网站转化为数据,如元标签规范化、漂亮的链接预览、抓取能力,或将截图作为服务。每天 50 次请求,天天免费。
  * [PhantomJsCloud](https://PhantomJsCloud.com) - 浏览器自动化和页面渲染。 免费套餐每天最多 500 页。 自 2017 年起提供免费套餐。
  * [Ironfang Render](https://ironfang.com/render) - 总部位于英国的截图、PDF、图片、QR 码和裁剪渲染 API,支持可复用模板和签名 URL。每月 250 次免费渲染,无需提供支付信息即可开始。
  * [screenshotbase.com](https://screenshotbase.com) - 每月 300 张免费截图。从任意 url 截取屏幕快照。快速、免费且可扩展。
  * [screenshotlayer.com](https://screenshotlayer.com/) - 捕获任意网站的高度可定制快照。每月 100 张快照免费
  * [screenshotmachine.com](https://www.screenshotmachine.com/) - 每月捕获 100 张快照,支持 png、gif 和 jpg,包括整页捕获,而不仅是主页
  * [Screenshot Scout](https://screenshotscout.com/) - 面向开发者的截图 API。一次请求即可从任意 URL 获得干净的、可直接用于生产的截图。免费套餐包括每月 200 张截图,永久有效。
  * [Shotpipe](https://shotpipe.io) - 为静态站点构建的截图和 Open Graph 图片 API。免费套餐包括每月 100 次渲染,无需银行卡。缓存的渲染免费。
  * [thumbnail.ws](https://thumbnail.ws) - 生成网站缩略图的 API。每月 1,000 次请求免费。
  * [localscreenshot](https://localscreenshot.com) - 截图 API,可将任何公开页面转换为图片或 PDF,覆盖 227 个国家,并隐藏 cookie 横幅、广告和聊天小组件。还可作为 MCP 服务器运行,让 AI 智能体自行截图。免费套餐包括每月 50 张截图,无需银行卡。
  * [Shotlane](https://shotlane.dev) - 使用当前 Chrome 渲染的网页截图、干净的 Markdown 和 PDF。可隐藏 cookie 横幅、广告和其他弹出窗口,还有更多选项。免费账户每月提供 100 个 credits,无需银行卡。
  * [ScreenshotEngine](https://www.screenshotengine.com) - 与众不同的截图 API,单个 GET 请求即可返回图片、滚动视频、PDF 或自动更新的截图,支持整页捕获、CSS 选择器捕获以及广告/cookie 横幅屏蔽。免费套餐包括每月 50 张截图,速率 5 次请求/分钟,无需银行卡。

**[⬆️ Back to Top](#table-of-contents)**

## Flutter 相关与无 Mac 构建 iOS 应用

  * [CodeMagic](https://codemagic.io/) - Codemagic 是面向移动应用的全托管 CI/CD。你可以使用基于 GUI 的 CI/CD 工具进行构建、测试和部署。免费套餐提供每月 500 分钟免费时长,以及主频 2.3 GHz、8 GB 内存的 Mac Mini 实例。
  * [FlutLab](https://flutlab.io/) - FlutLab 是一款现代 Flutter 在线 IDE,是创建、调试和构建跨平台项目的最佳场所。使用 Flutter 构建 iOS(无需 Mac)和 Android 应用。
  * [FlutterFlow](https://flutterflow.io/) -  FlutterFlow 是基于浏览器的拖放界面,用于使用 flutter 构建移动应用。

**[⬆️ Back to Top](#table-of-contents)**

## 隐私管理

  * [Concord](https://www.concord.tech/) - 完整的数据隐私平台,包括同意管理、隐私请求处理 (DSAR) 和数据映射。免费套餐包含核心同意管理功能,并为经过验证的开源项目提供更高级的免费套餐。
  * [Cookiefirst](https://cookiefirst.com/) - Cookie 横幅、审计和多语言同意管理解决方案。免费套餐提供一次性扫描和一个横幅。
  * [Iubenda](https://www.iubenda.com/) - 隐私政策、cookie 政策和同意管理。免费套餐提供受限的隐私和 cookie 政策以及 cookie 横幅。
  * [Ketch](https://www.ketch.com/) - 同意管理与隐私框架工具。免费套餐在有限访客数下提供大部分功能。

**[⬆️ Back to Top](#table-of-contents)**

## 杂项

  * [BinShare.net](https://binshare.net) - 创建并分享代码或二进制文件。可作为精美图片分享(例如用于 Twitter / Facebook 帖子),或作为链接分享(例如用于聊天或论坛)。
  * [Blynk](https://blynk.io) - 具备 API 的 SaaS,用于控制、构建和评估 IoT 设备。免费开发者套餐支持 5 个设备,提供免费云和数据存储。还提供移动应用。
  * [cron-job.org](https://cron-job.org) - 在线定时任务服务。任务数量无限且完全免费。
  * [Cronhooks](https://cronhooks.io/) - 定时或周期性触发 webhook。免费套餐允许 5 个临时计划。
  * [FOSSA](https://fossa.com/) - 可扩展的端到端第三方代码、许可证合规和漏洞管理。
  * [Hook Relay](https://www.hookrelay.dev/) - 无烦恼地为你的应用添加 webhook 支持:为你处理好队列、带退避的重试和日志。免费套餐每天 100 次投递、14 天保留、3 个 hook 端点。
  * [newreleases.io](https://newreleases.io/) - 通过邮件、Slack、Telegram、Discord 和自定义 webhook 接收来自 GitHub、GitLab、Bitbucket、Python PyPI、Java Maven、Node.js NPM、Node.js Yarn、Ruby Gems、PHP Packagist、.NET NuGet、Rust Cargo 和 Docker Hub 的新版本通知。
  * [PDFMonkey](https://www.pdfmonkey.io/) - 在仪表盘中管理 PDF 模板,用动态数据调用 API 并下载你的 PDF。每月提供 20 份免费文档。
  * [Pika Code Screenshots](https://pika.style/templates/code-image) - 使用扩展从代码片段和 VSCode 创建美观、可定制的截图。
  * [QuickType.io](https://quicktype.io/) - 从 JSON、schema 和 GraphQL 快速自动生成模型/类/类型/接口和序列化器,以便在任何编程语言中快速安全地处理数据。将 JSON 转换为任意语言中优雅且类型安全的代码。
  * [readme.com](https://readme.com/) - 轻松制作美观文档,开源项目免费。
  * [redirect.pizza](https://redirect.pizza/) - 轻松管理支持 HTTPS 的重定向。免费套餐包括 10 个来源和每月 100,000 次命中。
  * [redirection.io](https://redirection.io/) - 面向企业、营销和 SEO 的 HTTP 重定向管理 SaaS 工具。
  * [redirs.com](https://www.redirs.com/) — 轻松实现域名重定向,自带自动 SSL、分析和 URL 路径转发。基础使用免费(最多 5 个域名)。
  * [RedirHub](https://www.redirhub.com/) - API 优先的 URL 重定向基础设施,提供自定义 nameserver、边缘网络、HTTPS 和主动链接监控。免费套餐包括 2 个主机名、每月 10 万次请求、自动 SSL、路径转发和 REST API 访问。
  * [ReqBin](https://reqbin.com/) - 在线发送 HTTP 请求。常用请求方法包括 GET、POST、PUT、DELETE 和 HEAD。支持请求头和 Token 认证。提供基础登录系统以保存你的请求。
  * [Smartcar API](https://smartcar.com) - 用于汽车的 API:定位、查询油箱、电量、里程表、解锁/上锁车门等。
  * [Splainly](https://splainly.app) - 为销售和市场需要创建产品讲解视频。视频可免费创建,可下载或继续托管在 Splainly 上。会加上小水印,花费 5 美元即可去除。
  * [Sunrise and Sunset](https://sunrisesunset.io/api/) - 获取给定经纬度的日出和日落时间。
  * [superfeedr.com](https://superfeedr.com/) - 符合规范的实时 PubSubHubbub 订阅源、导出、分析。免费但定制较少
  * [SurveyMonkey.com](https://www.surveymonkey.com) - 创建在线调查。在线分析结果。免费套餐每份调查仅允许 10 个问题和 100 份回复。
  * [SYNCDATE](https://syncdate.app) - 双向 Google Calendar 同步。免费套餐:2 个账户,无限事件。
  * [Versionfeeds](https://versionfeeds.com) - 为你喜爱软件的新版本定制 RSS 订阅源。在一个订阅源中获取你的编程语言、库或喜爱工具的最新版本。(前 3 个订阅源免费)
  * [Keeper.sh](https://www.keeper.sh) - 一款日历同步工具,让你的工作、个人、商务或学生日历保持同步。免费:最多 2 个日历、3 个连接,并允许你的智能体或脚本读取和修改日历,每天最多 25 次调用。

**[⬆️ Back to Top](#table-of-contents)**

## 远程桌面工具

  * [Parsec](https://parsec.app/) - 可在无限数量的设备上免费安装(个人使用),并允许同时向单台设备发起最多 20 个连接。(非常适合游戏/低延迟工作)
  * [AnyDesk](https://anydesk.com) -  3 台设备免费,会话次数和时长不限
  * [Getscreen.me](https://getscreen.me) -  2 台设备免费,会话次数和时长不限
  * [RemSupp](https://remsupp.com) - 按需支持和设备永久访问(每天 2 次会话免费)
  * [RustDesk](https://rustdesk.com/) - 面向所有人的开源虚拟/远程桌面基础设施!
  * [StarDesk](https://www.stardesk.net) - 免费远程桌面,用于工作和游戏,在 Windows、macOS、iOS 和 Android 之间实现 4K HDR/144fps 串流。
  * [DeviceView](https://deviceview.ai) - 通过点对点 WebRTC 在浏览器中直接对 Android、iOS、Windows、macOS 和 Linux(包括 Wayland)设备进行无人值守的远程查看与控制,并提供用于自愈设备群的自动化功能。最多 5 台设备免费。

**[⬆️ Back to Top](#table-of-contents)**

## 其他免费资源

  * [get.localhost.direct](https://get.localhost.direct) - 更优秀的 `*.localhost.direct` 通配符公共 CA 签名 SSL 证书,用于本地开发,支持子域名
  * [GitHub Education](https://education.github.com/pack) - 面向学生的免费服务合集。需要注册。
  * [Glob tester](https://globster.xyz/) - 一个允许你设计和测试 glob 模式的网站。还提供学习 glob 模式的资源。
  * [Killer Coda](https://killercoda.com/) -  浏览器中的交互式 playground,用于学习 Linux、Kubernetes、容器、编程、DevOps、网络
  * [Microsoft 365 Developer Program](https://developer.microsoft.com/microsoft-365/dev-program) - 获取构建 Microsoft 365 平台解决方案所需的免费沙箱、工具和其他资源。订阅是一个 90 天的 [Microsoft 365 E5 Subscription](https://www.microsoft.com/microsoft-365/enterprise/e5)(不含 Windows),可以续期。只要你保持活跃开发(使用遥测数据和算法衡量)即可续期。
  * [MySQL Visual Explain](https://mysqlexplain.com) - 易于理解且免费的 MySQL EXPLAIN 输出可视化工具,用于优化慢查询。
  * [RedHat for Developers](https://developers.redhat.com) - 面向开发者的专属免费 Red Hat 产品访问,包括 RHEL、OpenShift、CodeReady 等。仅限个人套餐。还提供免费电子书供参考。
  * [sandbox.httpsms.com](https://sandbox.httpsms.com) - 免费发送和接收测试 SMS 短信。
  * [SimpleBackups.com](https://simplebackups.com/) - 面向服务器和数据库(MySQL、PostgreSQL、MongoDB)的备份自动化服务,直接存储到云存储提供商(AWS、DigitalOcean 和 Backblaze)。提供 1 个备份的免费套餐。
  * [SimpleRestore](https://simplerestore.io) - 无烦恼的 MySQL 备份恢复。无需代码或服务器即可将 MySQL 备份恢复到任意远程数据库。
  * [SnapShooter](https://snapshooter.com/) - 面向 DigitalOcean、AWS、LightSail、Hetzner 和 Exoscale 的备份解决方案,支持直接对数据库、文件系统和应用备份到基于 s3 的存储。提供每日备份一个资源的免费套餐。
  * [VPS Snaps](https://vpssnaps.com) - 跨 8 家云提供商的自动化服务器备份和快照,存储在你自己的存储桶或 Google Drive。免费套餐:1 台服务器、每日备份、无需银行卡。

**[⬆️ Back to Top](#table-of-contents)**
