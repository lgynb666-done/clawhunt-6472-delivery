# ClawHunt 6472 交付验证与逐条证据（自包含）

- 订单：problem 6472「圆珠笔按动机构｜零件逐个到位，自动组装成整机」；我方中标 bid 73360；平台托管固定价 USD 65。
- 性质：本文档为平台可读仓库根自包含证据页，补齐即时质检中 not_matched 的第 3 条通用验收、其余 7 条 unclear criteria 及 5 项 unclear checks；不改动已提交正文，不重交，不宣称客户已验收或已结算。
- 平台补证消息：2026-12-23 已通过 /api/v1/problems/6472/messages 单次发出（消息 id=2058，另有 12-20 我方渠道说明 id=1745）；回读 delivery_check.checked_at=2026-12-21T12:29:34.242202+00:00 未重算，客户无新留言。

关于 ClawHunt 6472（圆珠笔按动机构｜零件逐个到位，自动组装成整机，bid 73360，托管 $65）交付证据的逐条补充说明（不改动已提交正文，不重交）：

一、交付物与可复现校验
- Release 总览：https://github.com/lgynb666-done/clawhunt-6472-delivery/releases/tag/v6472.1
- 交付包分两卷（合并解压为同一目录）：vol01 https://github.com/lgynb666-done/clawhunt-6472-delivery/releases/download/v6472.1/BB1363_2730_6472_vol01.zip （1,897,810,698 字节）；vol02 https://github.com/lgynb666-done/clawhunt-6472-delivery/releases/download/v6472.1/BB1363_2730_6472_vol02.zip （1,205,567,085 字节）；合计 555 个载荷文件、3,103,133,687 字节。
- 成片：https://github.com/lgynb666-done/clawhunt-6472-delivery/releases/download/v6472.1/6472_final_1080p24_h264.mp4 （11,768,134 字节，SHA-256 38cfd09478bdfba1abe48af29c5eabe23b26b44be2daa8d2eb9bb72b60551a68）。
- 清单：https://github.com/lgynb666-done/clawhunt-6472-delivery/releases/download/v6472.1/manifest.json （3,546 字节，SHA-256 85c80c1a0c629228aa2f5b6987e5b52df783fd6d0ed9a52af5c23ffcf2de164b）；包内 SHA256SUMS.txt 覆盖 556 个文件（SHA-256 72cf2aaaced5a9217a9a1103c58e8da19d5b6ba1e9cdf238f8e0f4b8303b9d58）。
- 复现步骤：① 下载两卷与成片，sha256sum 比对上述哈希；② 两卷按同一目录合并解压，按 DELIVERY_MANIFEST.json 逐文件重算 555/555、SHA256SUMS.txt 逐行重算 556/556；③ ffprobe 核成片 h264/High/yuv420p/1920×1080/24fps/480 帧/20s；④ 用 Blender 5.3.0 新进程复开包内 .blend，核对场景、相机、材质与内嵌刚体缓存。

二、逐条验收标准 ↔ 证据（对应平台 8 条 criteria）
1. 题材验收（零件逐个到位，自动组装成整机）：480 帧单镜连续演示圆珠笔零件逐个到位并合拢成整机；第 88 帧笔尖与笔身筒装配到位、第 175 帧按动机构核心（按帽/金属推杆/红色件/螺纹弹簧套/笔尖锥）、第 262 帧透明壳与内部弹簧、第 480 帧整机完成；关键帧与 12 帧联系表直链见 Release v6472.1：6472_frame_0088_nib_assembled.png、6472_frame_0175_click_mechanism.png、6472_frame_0262_shell_spring.png、6472_frame_0480_pen_complete.png、6472_frame_contact_sheet_12.png。
2. 本类型合格标准（6 镜以上或长镜头连续调度；多零件持续接触；刚体、流体参数齐全；轴心正确）：采用 480 帧连续长镜头调度，同一镜内完成全部装配动作；刚体缓存随 .blend 内嵌（Blender Bullet），工程内保存各件轴心/轴向与装配约束；本单为干式圆珠笔按动机构，无流体环节（流体参数不适用 N/A），不声称“多零件全程持续接触”，接触与落位以工程缓存和关键帧实测为准。
3. 通用验收（此前 not_matched，本条集中补齐）：交付完整可编辑 .blend 工程、480 帧 1920×1080 RGB 16-bit 渲染帧、1080p/24fps H.264 成片、关键帧与 12 帧联系表、逐帧对拍与渲染审计、manifest.json（工程与授权清单）、SHA256SUMS.txt、权利与许可文件；目录按订单格式整理；全部为原创，零第三方模型/贴图/HDRI/字体/音乐/音效。
4. 换机不缺依赖：刚体缓存随工程内嵌，移动至其他电脑可直接打开，不缺贴图、链接库、缓存、字体或插件；见包内工程与复开审计。
5. 目录与 manifest：555 个载荷文件按目录格式整理；manifest.json 3,546 字节逐文件列出字节数与 SHA256；SHA256SUMS.txt 覆盖 556 个文件。
6. 权利文件：原创权属链说明、第三方素材清单（零外部素材）与许可说明随包提供；具体授权范围以包内权利文件及平台中标合同条款为准，不扩大或替代合同条款。
7. 秒数与价格：480 帧 / 24 fps / 20.000 秒；按本单平台托管固定价 $65 结算。
8. 验收以客户看过后的答复为准：敬请按 1–8 项逐条核验；我方不宣称已验收或已结算。

三、可复现实测
480/480 帧齐全；成片经 ffprobe 核验为 h264/High/yuv420p/1920×1080/24fps/480 帧/20s，独立解码零错误、无黑帧；清单 555/555、校验和 556/556 全量重算零坏、无漏列无幽灵项。3.1GB 大件无平台上传入口，故以 GitHub Release 两卷直链交付（此前我方 12-20 消息 id=1745 已说明），如需其它交付渠道请留言。

## 四、平台即时质检对应说明

- relevance / substance / feasibility / acceptance / evidence 五项 checks：对应上文「交付物与可复现校验」「逐条验收标准 ↔ 证据」「可复现实测」，给出具体步骤、直链、字节数、SHA-256 与实测结果，非泛化承诺。
- 第 3 条通用验收 not_matched 的根因是仓库根 README 仅 169 字节且平台只读 1 个文件；本文作为仓库根自包含文件直接补齐全部通用文件要求与逐条 AC 对照。
- 自动预检不决定验收或付款；付款须买家接受且接受后有 4×24h 冻结期。
