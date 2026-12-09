# GitHub 第三方修改版与第三方软件社会调查

**中国原版与中文服务｜国外／国际原版｜全年龄、18+ 与版权争议生态｜修订版**

**201 个去重仓库 · 238 条原版—项目关系 · 93 个分组**

> **时间记录有冲突：**时间与快照的重要限制：会话提供的日期为 2026-12-03 UTC，而本次 GitHub API 响应的 Date 及执行环境时钟记录为 2026-12-09 UTC，两者不一致。由于无法独立消除这一时钟冲突，本报告不把 2026-12-09 断言为确定的实际采集日，也不能将含有后续提交的样本当作截至 2026-12-03 的历史截面。项目内容以文内固定 commit 为准；星标与归档字段是接口观察值，不是对 12-03 状态的重建。文件名含 2026-12-03 的旧地址仅为兼容链接，不能据此推断数据截止日期。

## 一、研究范围、方法和局限

这是公开资料的桌面研究，不是已完成的受访者调查：没有实施问卷、访谈或软件运行测试。人工甄别出 201 个去重仓库，形成 238 条“原版／生态—第三方项目”关系，覆盖 93 个原版或跨站生态分组。一个项目可对应多个原版，因此关系数大于仓库数。

中国版块有 31 个分组、87 条关系和 78 个去重仓库；国外／国际版块有 62 个分组、151 条关系和 129 个去重仓库；两版块共有 6 个重叠仓库。去重公式为 78 + 129 − 6 = 201。

“中国”依据原版产品或中文服务生态归组；哔咔、JM、91Porn 等服务的实际运营主体和所在地未逐一确认，不可将此分类理解为开发者国籍或公司的法定所在地。“国外”包含国际产品和跨站生态；TikTok 按国际产品生态归组。

研究从 GitHub 仓库搜索、仓库元数据、完整 README 和少量随仓文档入手，检索示例包括 WeChat、QQNT、bilibili、YouTube、Spotify、Morphe、Discord、Kindle、DRM、Steam、Z-Library、Sci-Hub 和成人漫画客户端。按与原版的关系和可核查性人工选样，不设统一星标门槛。关键词、搜索排序、私有及删除仓库、其他语言和平台外分发均造成盲区；未收录不意味着不存在，也不能代表行业规模或市场占有率。

201 份所采 README 均固定到完整 commit，逐份按 Git blob 算法核对采集文件，201/201 一致；这是内容一致性检查，不是程序安全鉴定。大部分固定到该次接口观察的默认分支提交；XHS-Downloader 在两次读取之间更新，故保留与实际核验内容一致的较早提交，并在该条明确标注。历史功能与结束公告分开引用；个别历史 README 来自确认具有相应父仓库的 fork，仅证明该 fork 留存了对应历史内容，不声称该提交属于现今默认分支。

GitHub 元数据观察中有 29 个去重仓库标记为归档（对应 32 条关系）；其余“未标记归档”不等于项目仍维护、可用或安全。星标只表示接口采样时的仓库星数，不是用户数、下载量、营收或市场份额。元数据和 README 是不同请求采集，非原子性的统一时点快照。

项目功能以作者文档或代码声明为依据，未逐项运行、审计源码、验证发布包、测试账号兼容或确认版权授权。开源、星标多、仓库未归档、可公开下载或出现于本报告，均不构成安全、合法或持续可用的保证。成人内容与版权侵权是不同维度；BT 客户端、资源索引、播放器和独立替代软件也不应一概视为盗版。

内容包含成人生态和存在版权、授权争议的工具，仅以非露骨文字研究；部分外部仓库或链接可能出现成人图像，应限制未成年人访问。不要向第三方工具提供密码、Cookie、私钥或管理员权限，除非已独立核验并明确了解风险。

覆盖缺口：支付宝、高德、美团等未纳入足以支撑逐项分析的具体项目；爱奇艺国际版和 WeTV 的字幕工具不证明适配大陆版；Adobe Photoshop 组以独立替代和 GIMP 补丁为例，并非破解样本；JetBrains 激活类样本可信度较低。这些缺口反映本次取样范围，不证明相关项目不存在。

修订说明：旧版关键词草稿曾将无关项目或通用技术误归类，例如把 Magisk 归为 Windows 激活、把 OBS 直接视为盗版工具，并把搜索命中噪声当作有效项目数量；上述判断及未经证实的中外分发比例已撤回。新版按仓库逐项核对并扩写，旧路径文件已同步覆盖。

排除案例：候选 regression498/genp-universal-patcher 的仓库描述指向 Adobe patcher，但固定 README 介绍的是 GMGN，并提示从 About 处的站外地址取得二进制。关联无法可靠确认，故不纳入样本；研究没有访问或执行该站外文件，不能据此认定其恶意。另一个收录的闲鱼项目文档建议从站外取源码或执行远程部署脚本，研究同样未访问或执行，详情及风险见其项目条目。 [固定 README](https://github.com/regression498/genp-universal-patcher/blob/df6327f732674d2572644ac34d1644e6fee82cbb/README.md)

## 二、样本速览

- **先区分类型：**原客户端补丁直接改变已安装应用，如 RevokeMsgPatcher、Morphe；NewPipe、LibreOffice 与 Immich 是独立客户端或替代品；导出器、索引和模拟器又各有不同作用。把它们全称为“破解版”会误导。
- **数据留存与迁移：**微信／QQ 导出、微信读书笔记同步和相册自托管提供值得访谈的线索：用户可能重视可携带和可备份的数据。聊天涉及双方隐私，某些同步会覆盖现有内容。
- **界面与访问控制：**B 站网页增强、YouTube 补丁和 Discord 主题反映出界面、片段跳过和功能选择方面的具体项目设计；它们不能证明这些诉求在全部用户中有多普遍。
- **多源音乐的差异：**Spotify 组中 SpotX 修改桌面客户端；spotDL 使用 Spotify 元数据匹配其他音源；Spotube 的历史版本与 Spotify 相关，而所采新版本为插件式平台，不能保证现版仍支持 Spotify。
- **授权与供应链：**Windows／Office 激活、电子书 DRM 和游戏 DLC 工具展示了许可争议，但显示“已激活”不等于取得合法许可。SmartTube 作者披露过开发环境感染事件；公开源码不等于每个构建安全。
- **停更不是删除记忆：**BiliRoaming、BBDown、NapCatQQ、Tubular 等项目的历史功能与所采公告分别提供证据；GitHub 归档字段只是接口观察，历史星标无法证明项目现在仍可用。

## 三、分组目录

**中国版块（31 组 / 87 条关系）：**微信、QQ/TIM、哔哩哔哩、网易云音乐、QQ音乐、抖音、小红书、快手、百度网盘、阿里云盘、微博、知乎、豆瓣、微信读书、钉钉、12306、斗鱼、闲鱼、优酷、爱奇艺、腾讯视频、原神、崩坏：星穹铁道、绝区零、哔咔 / PicACG（18+）、禁漫天堂 / JM（18+）、91Porn（18+）、跨站影视 / 动漫资源（非单一原版）、WPS Office、淘宝、速卖通 / AliExpress。

**国外版块（62 组 / 151 条关系）：**YouTube、YouTube Music、Spotify、Reddit、Twitter / X、Instagram、TikTok、Facebook、Snapchat、WhatsApp、Telegram、Discord、Twitch、Netflix、Apple Music、Windows、Microsoft Office、Microsoft Teams、macOS、Adobe Photoshop、JetBrains IDE 激活、VS Code、Google Chrome、Mozilla Firefox、Postman、ChatGPT / OpenAI API、Minecraft、Steam、GameCube / Wii、Google Photos、Google Drive、Android、Google Play 服务、Pixiv（部分内容18+）、E-Hentai（18+）、NHentai（18+）、Kemono / Coomer（18+及版权风险）、成人媒体库（18+，非单一原版）、跨站盗版目录 / 资源生态（非单一原版）、跨站漫画 / 动漫资源（非单一原版）、游戏通用模组框架（非单一原版）、Z-Library 电子书服务、Anna’s Archive 资源索引、Library Genesis 资源索引、Sci-Hub 学术论文服务、Zotero、MovieBox 影视服务、Amazon 购物、Disney+、Amazon Prime Video、Apple TV+、Deezer、Amazon Kindle、Adobe Digital Editions、Kobo、Calibre、GTA V、荒野大镖客 2、过山车大亨 2、上古卷轴 3：晨风、PlayStation 2、PlayStation 3。

## 四、中国原版与中文服务生态

### 1. 微信

#### 1. [LC044/WeChatMsg](https://github.com/LC044/WeChatMsg)

**项目类型：**聊天数据留存与年度回顾 ｜ **接口星标：**42,382 ｜ **归档字段：**未标记归档

**项目定位与功能：**项目围绕个人微信数据留存，并在现存首页展示年度聊天报告相关资料。

**具体能力与工作方式：**2023 年历史文档记载：它读取 Windows 微信本地数据库，重现文字、图片和表情等聊天界面，可导出 SQLite、HTML、CSV、TXT，并生成可视化聊天年报。历史说明特别指出不能找回已经删除的记录；这些是旧版本能力，不保证现版可用。

**相对原版的区别：**它关注把日常聊天转为可回顾的个人记录，而不是替换微信聊天功能。

**边界与风险：**首页明确称项目长期不再更新，当前代码和具体导出格式未能从现存 README 核实，不应据此保证兼容新微信。

**来源：**[所采 README 固定版本](https://github.com/LC044/WeChatMsg/blob/5d6d094d8a77c9837d0b7479f79dc6a6c8c677b2/readme.md) ｜ [历史功能 fork 留存 README（2023）](https://github.com/amtech/tool-WeChatMsg/blob/18648638859d73d039cd0a79c552ed6fbe09081c/readme.md)

#### 2. [BlueMatthew/WechatExporter](https://github.com/BlueMatthew/WechatExporter)

**项目类型：**聊天备份导出器 ｜ **接口星标：**8,694 ｜ **归档字段：**未标记归档

**项目定位与功能：**从本地 iTunes 备份中读取微信聊天记录，支持 Text、HTML、PDF、消息类型解析和增量导出。

**具体能力与工作方式：**导出的 HTML 可选择一次加载或分批加载，并可添加会话过滤；PDF 实际通过浏览器将 HTML 转换而成。增量导出可把后续备份中的新消息接续到原有会话，macOS 界面还支持按联系人或群名筛选。

**相对原版的区别：**把记录变成可以离线检索和长期保存的独立文件，便于迁移和留档。

**边界与风险：**主要面向 iPhone/iPad 备份；作者提示旧版本异步加载曾有缺页问题，应核对导出结果。

**来源：**[所采 README 固定版本](https://github.com/BlueMatthew/WechatExporter/blob/278f8077a78b24789b20a63e7e1588b63781bf58/README.md)

#### 3. [huiyadanli/RevokeMsgPatcher](https://github.com/huiyadanli/RevokeMsgPatcher)

**项目类型：**Windows 客户端补丁 ｜ **接口星标：**39,585 ｜ **归档字段：**未标记归档

**项目定位与功能：**对微信、QQ、TIM 提供防撤回补丁；微信部分还提供多开选项。

**具体能力与工作方式：**它针对 Windows 客户端而非移动版，README 分别提供微信、QQ、TIM 的支持版本和原理文档；微信另有可选多开。其核心是在原有客户端处理消息撤回，不是从服务器恢复此前已经消失的聊天记录。

**相对原版的区别：**在原有桌面客户端上保留撤回前收到的消息，并可并行打开多个微信实例。

**边界与风险：**修改客户端文件会随原版更新失效；涉及发件人的撤回意愿和隐私。

**来源：**[所采 README 固定版本](https://github.com/huiyadanli/RevokeMsgPatcher/blob/b34c243a46b5445d65538ca64e3f754e0918438b/README.md)

#### 4. [MustangYM/WeChatExtension-ForMac](https://github.com/MustangYM/WeChatExtension-ForMac)

**项目类型：**macOS 微信插件 ｜ **接口星标：**22,480 ｜ **归档字段：**已归档

**项目定位与功能：**针对 Mac 微信的功能扩展，文档介绍拦截撤回、消息处理等功能。

**具体能力与工作方式：**历史文档还列出文字和图片撤回消息同步、单聊消息转发、自动回复、界面皮肤与多开。消息转发当时只支持文字，旧版声明中的限制不能推定已被修复。

**相对原版的区别：**原版界面内扩展聊天管理，省去另开独立聊天客户端。

**边界与风险：**仓库已归档；作者提醒旧版本可能导致账号风险，不等于仍兼容新版微信。

**来源：**[所采 README 固定版本](https://github.com/MustangYM/WeChatExtension-ForMac/blob/92639f83ae8b45c8d97ad5bf425e30c8e1a3fa42/README.md)

#### 5. [sunnyyoung/WeChatTweak](https://github.com/sunnyyoung/WeChatTweak)

**项目类型：**macOS 微信补丁 ｜ **接口星标：**13,833 ｜ **归档字段：**未标记归档

**项目定位与功能：**命令行项目，提供拦截撤回、阻止自动更新与客户端多开。

**具体能力与工作方式：**三个核心开关分别针对撤回、自动更新与多开，工具以 macOS 命令行方式调整已安装客户端。它不像综合聊天助手那样宣称带有完整的消息导出和内容聚合能力。

**相对原版的区别：**它只集中处理几项微信桌面功能，而不是提供完整替代客户端。

**边界与风险：**需适配具体微信/macOS 版本；多开和防撤回存在账号与隐私风险。

**来源：**[所采 README 固定版本](https://github.com/sunnyyoung/WeChatTweak/blob/0c5004c8b3451df08e8fa7b9ad3e8f3e028d1ef8/README.md)

#### 6. [Gh0u1L5/WechatSpellbook](https://github.com/Gh0u1L5/WechatSpellbook)

**项目类型：**Android 微信插件框架 ｜ **接口星标：**1,729 ｜ **归档字段：**未标记归档

**项目定位与功能：**基于 Xposed 或 VirtualXposed 的 Kotlin 微信插件框架，提供事件和 Hook 接口。

**具体能力与工作方式：**框架用 EventCenter 提供较高层的消息事件接口，并用 HookerProvider 暴露更灵活的底层 Hook；开发者可用 Java、Kotlin 等 JVM 语言编写插件。README 的版本兼容讨论主要停留在较早微信时期。

**相对原版的区别：**它方便开发者编写微信扩展，而不是一个装上就拥有全部魔改功能的成品。

**边界与风险：**适配依赖微信版本与底层 Hook 环境，README 的兼容说明较旧。

**来源：**[所采 README 固定版本](https://github.com/Gh0u1L5/WechatSpellbook/blob/590abbdbc340308643d3b976afe1fcec002e106d/README.md)

#### 7. [itenfay/WeChat_tweak](https://github.com/itenfay/WeChat_tweak)

**项目类型：**iOS 微信插件 ｜ **接口星标：**1,083 ｜ **归档字段：**未标记归档

**项目定位与功能：**项目介绍自动抢红包、屏蔽消息、防撤回和朋友圈等位置伪装。

**具体能力与工作方式：**设置嵌入微信界面；历史说明列出了红包延迟、指定群过滤、朋友圈位置伪装及屏蔽消息等选项。它改变的是本机客户端行为，位置与撤回功能可能影响他人知情和隐私。

**相对原版的区别：**把多项自定义功能嵌入微信界面，相比原版可增加行为控制。

**边界与风险：**依赖 iOS 注入或签名环境；项目对“最新版”的宣传不代表现已实测兼容。

**来源：**[所采 README 固定版本](https://github.com/itenfay/WeChat_tweak/blob/fe81b96d778639b4afe8b9a094958c3f80898a3d/README.md)

#### 8. [mofan6/Moect](https://github.com/mofan6/Moect)

**项目类型：**Windows 聊天导出器 ｜ **接口星标：**1,597 ｜ **归档字段：**未标记归档

**项目定位与功能：**读取微信 4.x 的会话、朋友圈、收藏和表情等，导出离线 HTML、JSON 等资料。

**具体能力与工作方式：**除 HTML、JSON 外，文档列出 JSONL、TXT、CSV 和 Markdown 导出，也可按需跳过媒体。朋友圈内容依赖本机已有缓存，语音在本地转为 WAV；远端失效或未缓存的附件不保证找回。

**相对原版的区别：**可按会话和时间检索、批量归档，并把图片等附件与文字一起保存。

**边界与风险：**项目页面称暂停更新；保存和分享聊天记录应取得相关人员同意。

**来源：**[所采 README 固定版本](https://github.com/mofan6/Moect/blob/6c658e07575b1d5ae6001a9f7406b24b0cf0cc7d/README.md)

### 2. QQ/TIM

#### 9. [huiyadanli/RevokeMsgPatcher](https://github.com/huiyadanli/RevokeMsgPatcher)

**项目类型：**Windows 客户端补丁 ｜ **接口星标：**39,585 ｜ **归档字段：**未标记归档

**项目定位与功能：**同一工具也支持 Windows 版 QQ 与 TIM 的消息防撤回。

**具体能力与工作方式：**它针对 Windows 客户端而非移动版，README 分别提供微信、QQ、TIM 的支持版本和原理文档；微信另有可选多开。其核心是在原有客户端处理消息撤回，不是从服务器恢复此前已经消失的聊天记录。

**相对原版的区别：**直接扩展原有客户端的消息显示，不是独立替代 QQ 的应用。

**边界与风险：**不同 QQ/TIM 版本的补丁支持情况会变化，且可能影响对方的撤回隐私。

**来源：**[所采 README 固定版本](https://github.com/huiyadanli/RevokeMsgPatcher/blob/b34c243a46b5445d65538ca64e3f754e0918438b/README.md)

#### 10. [LiteLoaderQQNT/LiteLoaderQQNT](https://github.com/LiteLoaderQQNT/LiteLoaderQQNT)

**项目类型：**QQNT 插件加载器 ｜ **接口星标：**7,018 ｜ **归档字段：**已归档

**项目定位与功能：**为桌面 QQNT 加载第三方插件，用于自定义主题和增加功能。

**具体能力与工作方式：**它是桌面 QQNT 的插件加载层，主题和具体功能由另行选择的插件提供。文档提示特定版本还依赖文件校验相关组件，不能把加载器本身等同于已经安装全部插件。

**相对原版的区别：**它提供可组合的插件生态，而不是由一个程序固定所有功能。

**边界与风险：**仓库已归档；README 明确提示可能被安全中心识别、导致下线或封号。

**来源：**[所采 README 固定版本](https://github.com/LiteLoaderQQNT/LiteLoaderQQNT/blob/1a8c9707c3673e0491445a1d6d7a86f0a1aa8000/README.md)

#### 11. [cinit/QAuxiliary](https://github.com/cinit/QAuxiliary)

**项目类型：**Android QQ/TIM Xposed 模块 ｜ **接口星标：**5,844 ｜ **归档字段：**未标记归档

**项目定位与功能：**基于 QNotified 的开源模块，在 QQ/TIM 的设置中提供增强功能入口。

**具体能力与工作方式：**模块激活后在 QQ/TIM 自带设置中出现配置入口，README 给出了 Android、QQ 和 TIM 的历史最低版本。项目以可选择的增强功能为目标，并声明可能移除被滥用的功能。

**相对原版的区别：**相对原版提供由用户选择启用的功能项，适合研究 QQ 插件生态。

**边界与风险：**依赖兼容的 Hook 环境和具体版本；项目明确提示功能和维护状态可能改变。

**来源：**[所采 README 固定版本](https://github.com/cinit/QAuxiliary/blob/a8a661eb9e5b55e779e5939d2e05800311caa1e1/README.md)

#### 12. [ferredoxin/QNotified](https://github.com/ferredoxin/QNotified)

**项目类型：**Android QQ/TIM Xposed 模块 ｜ **接口星标：**3,448 ｜ **归档字段：**已归档

**项目定位与功能：**历史功能包括隐藏部分入口、防撤回、转发语音、界面精简和消息提示调整。

**具体能力与工作方式：**历史功能表列出隐藏消息列表小程序入口、取消回复自动 @、转发语音，以及按图片打开部分消息等选项。各项在客户端设置中分别启用，已经归档的版本未证明兼容现在的 QQ。

**相对原版的区别：**把原版没有集中提供的许多界面和消息选项放在一个模块中。

**边界与风险：**仓库已归档；不代表旧功能仍适用新版 QQ。

**来源：**[所采 README 固定版本](https://github.com/ferredoxin/QNotified/blob/c07d34caef5a9e383d49e204cf66ddd9c5755568/README.md)

#### 13. [shuakami/qq-chat-exporter](https://github.com/shuakami/qq-chat-exporter)

**项目类型：**聊天备份导出器 ｜ **接口星标：**6,459 ｜ **归档字段：**未标记归档

**项目定位与功能：**读取本地 QQ/NT QQ 聊天记录，导出 HTML、JSON、TXT、Excel 和可用的媒体附件。

**具体能力与工作方式：**除文本记录外，项目还声称能保存可取得的图片、视频与表情；提供 Windows、Linux 和 macOS 等运行方式。作者称解析在本机进行，但备份本身仍包含双方敏感信息。

**相对原版的区别：**便于离线查阅、迁移和整理会话，而不仅是在原客户端内浏览。

**边界与风险：**作者称解析在本地进行；账号授权和导出内容仍应保护隐私。

**来源：**[所采 README 固定版本](https://github.com/shuakami/qq-chat-exporter/blob/07113d8ebb2be829db9b9c58865a43629cad1a57/README.md)

#### 14. [Icalingua-plus-plus/Icalingua-plus-plus](https://github.com/Icalingua-plus-plus/Icalingua-plus-plus)

**项目类型：**第三方聊天客户端 ｜ **接口星标：**3,378 ｜ **归档字段：**未标记归档

**项目定位与功能：**Electron 会话前端，通过适配器连接 QQ 相关后端，也支持仅读取已有本地记录。

**具体能力与工作方式：**它通过配置选择 oicq、只读本地记录或 Socket.IO 桥接等适配方式；只读模式不连接服务器，适合离线浏览已有记录。第三方登录依赖的签名服务可能接触消息，须区分不同后端。

**相对原版的区别：**面向 Linux 等多平台，提供与官方界面不同的聊天和历史记录体验。

**边界与风险：**登录依赖第三方接口；README 明确警告不可信签名 API 可能泄露消息。

**来源：**[所采 README 固定版本](https://github.com/Icalingua-plus-plus/Icalingua-plus-plus/blob/63c56856767e631d6c8c96469287d6a2e6bd7d77/README.md)

#### 15. [LiteLoaderQQNT/QQNTFileVerifyPatch](https://github.com/LiteLoaderQQNT/QQNTFileVerifyPatch)

**项目类型：**QQNT 兼容补丁 ｜ **接口星标：**696 ｜ **归档字段：**未标记归档

**项目定位与功能：**项目用于处理 QQNT 对被修改文件的校验，使相应插件加载方案能够工作。

**具体能力与工作方式：**说明书列出对 QQNT 某些旧版本的测试，并称修补时会生成备份。它只解决客户端文件校验与插件加载之间的兼容问题，具体插件功能和适配范围需要分别核查。

**相对原版的区别：**它解决插件生态的安装兼容问题，而不提供完整 QQ 客户端。

**边界与风险：**仅对文档列出的旧版本有测试记录；改变校验可能带来安全和封号风险。

**来源：**[所采 README 固定版本](https://github.com/LiteLoaderQQNT/QQNTFileVerifyPatch/blob/f62c9bc7bc50cb0655d9a0bd6a4db0d21fc2d8d4/README.md)

#### 16. [NapNeko/NapCatQQ](https://github.com/NapNeko/NapCatQQ)

**项目类型：**历史 QQ 协议与机器人框架 ｜ **接口星标：**12,969 ｜ **归档字段：**未标记归档

**项目定位与功能：**历史文档称它基于 NTQQ 提供机器人协议实现及一组标准接口，供其他程序处理消息和自动化任务。

**具体能力与工作方式：**历史 README 将其定义为基于 NTQQ 的 Bot 协议端实现，面向程序提供多种标准接口，并以低内存运行和自动化对接为目标。当前首页只写项目告一段落；这是历史样本，不代表项目仍发布可用实现。

**相对原版的区别：**它面向开发者构建 QQ 机器人，而不是供普通用户直接替换 QQ 界面的完整客户端。

**边界与风险：**当前首页仅显示结束说明，仓库当时只剩 README；不能把历史功能当成现行服务或保证账号安全。

**来源：**[所采 README 固定版本](https://github.com/NapNeko/NapCatQQ/blob/105f38e3ecb1428c147e0f9165f65f854233d988/README.md) ｜ [历史功能 fork 留存 README（2026）](https://github.com/MingTianSang/NapCatQQ/blob/c405b6d0a45b01958e9184586976a62f5671b89d/README.md)

### 3. 哔哩哔哩

#### 17. [the1812/Bilibili-Evolved](https://github.com/the1812/Bilibili-Evolved)

**项目类型：**网页增强脚本 ｜ **接口星标：**31,344 ｜ **归档字段：**未标记归档

**项目定位与功能：**在 B 站网页上加载可选组件和插件，通过设置面板定制页面与功能。

**具体能力与工作方式：**这是需浏览器脚本管理器运行的综合网页增强框架：用户先安装脚本，再挑选组件与插件。作者特别说明初次安装并不预装所有组件、对性能可能有影响，未登录状态也不默认适配。

**相对原版的区别：**用户按需安装组件，而不必接受原网页固定的界面布局。

**边界与风险：**项目说明全新安装不默认附带全部组件；浏览器和站点更新可能破坏兼容。

**来源：**[所采 README 固定版本](https://github.com/the1812/Bilibili-Evolved/blob/5015359f58a994d83083f80c6e5c9dab9c17bbfd/README.md)

#### 18. [hanydd/BilibiliSponsorBlock](https://github.com/hanydd/BilibiliSponsorBlock)

**项目类型：**历史浏览器片段跳过插件 ｜ **接口星标：**6,672 ｜ **归档字段：**未标记归档

**项目定位与功能：**历史文档称浏览器插件使用用户提交的片段标记，自动跳过赞助、片头片尾及其他可选择片段。

**具体能力与工作方式：**旧版说明称它借鉴 SponsorBlock，并通过用户提交的时间段跳过赞助、开场、结尾或互动提示；用户也可参与标注。现存公告称配套服务已停止、源码及发布包已清理，不能把历史标注服务视作可用。

**相对原版的区别：**相对原网页观看流程，特色是由社区共同标注，再由插件按类别跳转播放位置。

**边界与风险：**仓库公告称项目停止维护、配套服务终止且源码和发布包已清理；作者请求勿二次分发，历史功能不代表现在可用。

**来源：**[所采 README 固定版本](https://github.com/hanydd/BilibiliSponsorBlock/blob/660e19b13079ba7cab0648856632acd30f9aed02/README.md) ｜ [历史功能 fork 留存 README（2025）](https://github.com/ZaeXT/BilibiliSponsorBlock/blob/ca2e35b0a73bae2451573b728f89571f5a31861b/README.md)

#### 19. [guozhigq/pilipala](https://github.com/guozhigq/pilipala)

**项目类型：**移动端第三方客户端 ｜ **接口星标：**13,680 ｜ **归档字段：**已归档

**项目定位与功能：**Flutter 客户端提供视频、直播、弹幕、收藏、播放手势及主题等功能。

**具体能力与工作方式：**功能清单包含热门直播、稍后再看、动态和评论、亮度音量手势、弹幕及字幕。文档把离线缓存列为未完成，并说明开发重点是移动设备而不是桌面或平板。

**相对原版的区别：**以不同的移动界面和黑名单过滤方式访问 B 站内容。

**边界与风险：**仓库已归档；README 将离线缓存列为未完成，不能把它写成已有功能。

**来源：**[所采 README 固定版本](https://github.com/guozhigq/pilipala/blob/06f23f67ca61f22db42ebabd9b979b2c2f4fa808/README.md)

#### 20. [bggRGjQaUbCoE/PiliPlus](https://github.com/bggRGjQaUbCoE/PiliPlus)

**项目类型：**多平台第三方客户端 ｜ **接口星标：**21,923 ｜ **归档字段：**未标记归档

**项目定位与功能：**Flutter 客户端提供离线缓存、投屏、动态管理、多账号及设置备份等功能。

**具体能力与工作方式：**README 还列出弹幕点击操作、音频播放、番剧片头片尾跳过、动态富文本与多平台登录等。与 PiliPala 已归档版本不同，它的能力应按各客户端版本和账号权限分别核实。

**相对原版的区别：**支持移动端和桌面端，并把播放、过滤和跨设备设置集中在一个界面。

**边界与风险：**功能依赖 B 站接口、账号权限及适配版本，不能据此认定会员内容免费。

**来源：**[所采 README 固定版本](https://github.com/bggRGjQaUbCoE/PiliPlus/blob/217fb54f51f6764176319bbdedab2a7522d75401/README.md)

#### 21. [xiaye13579/BBLL](https://github.com/xiaye13579/BBLL)

**项目类型：**大屏第三方客户端 ｜ **接口星标：**17,515 ｜ **归档字段：**未标记归档

**项目定位与功能：**面向 Android 设备的第三方 B 站客户端，支持遥控器等大屏播放操作。

**具体能力与工作方式：**可以用遥控器方向键或屏幕手势控制进度，面向电视盒子浏览。项目依赖设备硬件解码，作者提醒部分设备可能播放失败；高画质权限仍由 B 站账号决定。

**相对原版的区别：**相比手机优先的交互，它更注重电视和盒子的导航体验。

**边界与风险：**作者表示基于 B 站接口且不提供破解；部分功能仍需要官方会员。

**来源：**[所采 README 固定版本](https://github.com/xiaye13579/BBLL/blob/d4f911610bb792eb2a57e4d78556b4264b56ec87/README.md)

#### 22. [BiliRoamingX/BiliRoamingX](https://github.com/BiliRoamingX/BiliRoamingX)

**项目类型：**Android 原客户端补丁 ｜ **接口星标：**3,965 ｜ **归档字段：**未标记归档

**项目定位与功能：**基于 ReVanced 的 B 站补丁，列出页面组件移除、字幕样式、播放控制和区域限制相关功能。

**具体能力与工作方式：**补丁功能表还包括默认清晰度、倍速、字幕翻译和导入、信息复制、分享链接净化与推荐过滤。其设置集成在原 Android 客户端内，文档列出粉版、Play 版和 HD 版等适配目标。

**相对原版的区别：**在原客户端内扩展布局与播放设置，并支持调用外部下载器。

**边界与风险：**区域和版权限制相关功能存在服务条款及法律风险，实际效果取决于版本和服务。

**来源：**[所采 README 固定版本](https://github.com/BiliRoamingX/BiliRoamingX/blob/ae58109f3acdd53ec2d2b3fb439c2a2ef1886221/README.md)

#### 23. [yujincheng08/BiliRoaming](https://github.com/yujincheng08/BiliRoaming)

**项目类型：**历史 Xposed 模块 ｜ **接口星标：**11,509 ｜ **归档字段：**已归档

**项目定位与功能：**历史 Xposed 模块曾提供番剧区域限制相关处理、缓存、自定义主题色和评论区楼层显示。

**具体能力与工作方式：**2023 年历史文档列出缓存番剧、自定义主题色、显示评论楼层和提取封面等功能，以及地区限制相关功能。当前仓库已转为法律告知和归档状态，引用旧说明仅为研究历史功能。

**相对原版的区别：**它嵌入官方 Android 客户端增加控制项，而不是另写一套播放器；证据为旧版文档。

**边界与风险：**仓库已归档，现存首页为权利方告知函；函件是当事方主张而非法院结论，历史功能不代表现在仍可用。

**来源：**[所采 README 固定版本](https://github.com/yujincheng08/BiliRoaming/blob/5653b061cd2a2d3a8c60e480f978d8152f97c505/README.md) ｜ [历史功能 fork 留存 README（2023）](https://github.com/KimmyXYC/BiliRoaming/blob/978bb1b9ce162258ed747eddbb1884c8e86f1428/README.md)

#### 24. [nilaoda/BBDown](https://github.com/nilaoda/BBDown)

**项目类型：**历史视频下载器 ｜ **接口星标：**13,814 ｜ **归档字段：**已归档

**项目定位与功能：**历史 README 记载其作为命令行 B 站下载器，可解析视频信息、选择画质并调用外部工具混流。

**具体能力与工作方式：**历史版可按视频地址或编号解析，选择编码和清晰度，也可仅显示信息；合并音视频依赖 ffmpeg 或 MP4Box 等外部程序。此描述来自固定历史提交，现今接口兼容性没有实测。

**相对原版的区别：**与只在线浏览相比，它把选流、音视频下载及整理交给终端工作流，适合归档研究。

**边界与风险：**默认分支现在仅有归档公告，项目不再维护；历史功能和参数不能当作当前服务仍可用的证明。

**来源：**[所采 README 固定版本](https://github.com/nilaoda/BBDown/blob/1b2fbd4372d0b9840d28072f7914ae9887508e5d/README.md) ｜ [历史功能 README（2025）](https://github.com/nilaoda/BBDown/blob/db26c5426ae48452598f8e9f896b67f522620be3/README.md)

### 4. 网易云音乐

#### 25. [nondanee/UnblockNeteaseMusic](https://github.com/nondanee/UnblockNeteaseMusic)

**项目类型：**音源替换代理 ｜ **接口星标：**17,313 ｜ **归档字段：**未标记归档

**项目定位与功能：**项目尝试用其他音乐来源替换网易云客户端变灰歌曲的链接，并提供代理功能。

**具体能力与工作方式：**项目通过代理匹配其他来源的歌曲链接，历史清单列出多个外部音源，并支持 HTTP/HTTPS 代理和 PAC。README 警告不要轻信公开代理；某些客户端还涉及自行处理证书与加密流量。

**相对原版的区别：**保留原客户端界面，同时尝试改善部分歌曲不可播放的问题。

**边界与风险：**不是保证获得官方会员权益；第三方音源授权、代理和证书均有风险。

**来源：**[所采 README 固定版本](https://github.com/nondanee/UnblockNeteaseMusic/blob/b8d5f4b4fe59cef9c021b99f3cf2606d99fa4790/README.md)

#### 26. [UnblockNeteaseMusic/server](https://github.com/UnblockNeteaseMusic/server)

**项目类型：**音源替换代理 ｜ **接口星标：**7,890 ｜ **归档字段：**未标记归档

**项目定位与功能：**这是 UnblockNeteaseMusic 的重构增强版本，提供多音源匹配及代理。

**具体能力与工作方式：**这是前述代理项目的重构增强分支，文档列出可替换音源、代理和多种运行方式，并描述发布文件的签名及校验信息。替换音源不意味着获得网易云官方会员权限。

**相对原版的区别：**与原客户端结合，尝试在一套界面中访问其他来源的对应歌曲。

**边界与风险：**不同音源和账号权限变化会影响结果；版权状态须逐项确认。

**来源：**[所采 README 固定版本](https://github.com/UnblockNeteaseMusic/server/blob/911aa6886a0105ad02aa028c612b308460372668/README.md)

#### 27. [taurusxin/ncmdump](https://github.com/taurusxin/ncmdump)

**项目类型：**本地文件转换器 ｜ **接口星标：**5,042 ｜ **归档字段：**未标记归档

**项目定位与功能：**把已有的网易云 NCM 缓存转换成 MP3 或 FLAC，支持批量处理。

**具体能力与工作方式：**命令行可处理单个文件、目录和递归子目录，并可指定输出位置；项目还提供供其他语言调用的构建。README 提醒某些新版 NCM 文件可能不含专辑封面，转换器本身不会自动补齐。

**相对原版的区别：**为用户整理本地音频提供跨平台格式转换，而不是播放服务本身。

**边界与风险：**不提供歌曲来源或购买授权；文件转换是否允许取决于许可和所在地法律。

**来源：**[所采 README 固定版本](https://github.com/taurusxin/ncmdump/blob/4ede4cee1bad35bbf28a7b5524feeca0422a4feb/README.md)

#### 28. [gmg137/netease-cloud-music-gtk](https://github.com/gmg137/netease-cloud-music-gtk)

**项目类型：**Linux 第三方客户端 ｜ **接口星标：**2,426 ｜ **归档字段：**未标记归档

**项目定位与功能：**使用 Rust 和 GTK4 构建的网易云音乐播放器，提供歌单、搜索、歌词和登录。

**具体能力与工作方式：**其已列出发现页、排行榜、歌单、搜索、扫码或验证码登录、播放列表和歌词，并支持 MPRIS 桌面媒体控制。桌面歌词依赖外部组件；开发者对性能优势的宣传未作独立测试。

**相对原版的区别：**采用 GNOME 风格和 Linux 桌面集成，界面较原版有不同取向。

**边界与风险：**作者的性能和稳定性表述未经独立测试；可访问内容仍受服务限制。

**来源：**[所采 README 固定版本](https://github.com/gmg137/netease-cloud-music-gtk/blob/b2b258b6e4d8dd6fcac746ffa5eb4320992279e1/README.md)

#### 29. [Binaryify/NeteaseCloudMusicApi](https://github.com/Binaryify/NeteaseCloudMusicApi)

**项目类型：**历史接口服务 ｜ **接口星标：**30,214 ｜ **归档字段：**已归档

**项目定位与功能：**历史 README 记载这是基于 Node.js 的网易云音乐接口服务，包含搜索、歌单、登录及用户资料等接口。

**具体能力与工作方式：**2023 年历史 README 的接口列表覆盖歌曲搜索、歌单、用户信息、评论和登录等场景，既可运行服务也可从 Node.js 调用。该清单只证明曾经设计过这些接口，不证明现在仍能调用。

**相对原版的区别：**它不是官方播放器，而是给其他程序提供查询与账号数据的接口层。

**边界与风险：**仓库已归档，现存首页仅有停止维护公告；历史接口是否仍可用及涉及授权状态没有测试。

**来源：**[所采 README 固定版本](https://github.com/Binaryify/NeteaseCloudMusicApi/blob/b976e68cc3a068342a87f921f9bf086a611aaea0/README.MD) ｜ [历史接口 fork 留存 README（2023）](https://github.com/lvzhenbo/NeteaseCloudMusicApi/blob/caf2ae1c5ff93563df687940f840db38deda859b/README.MD)

#### 30. [Moriafly/DsoMusic](https://github.com/Moriafly/DsoMusic)

**项目类型：**多音源第三方播放器 ｜ **接口星标：**1,462 ｜ **归档字段：**已归档

**项目定位与功能：**安卓音乐应用，README 列出网易云和 QQ 音乐等音源及歌单相关功能。

**具体能力与工作方式：**项目采用 Kotlin/Android 技术，历史说明列出不同音源与音质支持情况，并明确不提供歌曲下载。它聚合的是试听界面，来源和歌曲权限仍取决于外部服务。

**相对原版的区别：**将多个服务的在线试听放进同一界面，适合研究跨平台聚合。

**边界与风险：**仓库已归档；作者明确不提供歌曲下载，也不宣称支持 VIP 音乐。

**来源：**[所采 README 固定版本](https://github.com/Moriafly/DsoMusic/blob/6f62f857dcf329b0cd50732ed589a3219bc1fcab/README.md)

### 5. QQ音乐

#### 31. [Moriafly/DsoMusic](https://github.com/Moriafly/DsoMusic)

**项目类型：**多音源第三方播放器 ｜ **接口星标：**1,462 ｜ **归档字段：**已归档

**项目定位与功能：**同一安卓播放器也列出了 QQ 音乐音源，支持歌曲试听和部分列表功能。

**具体能力与工作方式：**项目采用 Kotlin/Android 技术，历史说明列出不同音源与音质支持情况，并明确不提供歌曲下载。它聚合的是试听界面，来源和歌曲权限仍取决于外部服务。

**相对原版的区别：**把 QQ 音乐与其他音源整合到统一界面。

**边界与风险：**已归档，作者说明不提供歌曲下载，不能等同于会员破解。

**来源：**[所采 README 固定版本](https://github.com/Moriafly/DsoMusic/blob/6f62f857dcf329b0cd50732ed589a3219bc1fcab/README.md)

#### 32. [jsososo/QQMusicApi](https://github.com/jsososo/QQMusicApi)

**项目类型：**第三方接口服务 ｜ **接口星标：**1,637 ｜ **归档字段：**未标记归档

**项目定位与功能：**基于 Node.js 的 QQ 音乐 API 接口封装，提供接口文档与服务程序。

**具体能力与工作方式：**README 分别描述以 Node 服务、Docker 或 npm 包方式使用接口，并列出 Cookie 获取相关方法。它更像供其他程序使用的服务层，是否能取得某首歌由服务端权限控制。

**相对原版的区别：**帮助其他开发者构建搜索或音乐应用，而非修改 QQ 音乐原客户端。

**边界与风险：**接口依赖 QQ 音乐服务与账号权限，无法保证长期可用。

**来源：**[所采 README 固定版本](https://github.com/jsososo/QQMusicApi/blob/13b08afd3180cc74d76fff208956b77a560abd22/README.md)

#### 33. [putyy/res-downloader](https://github.com/putyy/res-downloader)

**项目类型：**跨站资源下载器 ｜ **接口星标：**21,825 ｜ **归档字段：**未标记归档

**项目定位与功能：**项目列出 QQ 音乐及多个视频平台的音视频资源获取功能。

**具体能力与工作方式：**基于 Go 与 Wails，面向 Windows、macOS、Linux，支持视频、音频、图片、m3u8 和直播流等多类资源。README 提及代理抓包；应特别保护代理、证书与账号信息。

**相对原版的区别：**提供统一桌面界面，集中整理多种来源的媒体文件。

**边界与风险：**涉及代理和证书，隐私与版权风险较高；不是 QQ 音乐会员解锁器。

**来源：**[所采 README 固定版本](https://github.com/putyy/res-downloader/blob/f8ac4d9c85baf28322106e40ea3fdea9867e2f74/README.md)

### 6. 抖音

#### 34. [Evil0ctal/Douyin_TikTok_Download_API](https://github.com/Evil0ctal/Douyin_TikTok_Download_API)

**项目类型：**自托管 API 与下载工具 ｜ **接口星标：**21,816 ｜ **归档字段：**未标记归档

**项目定位与功能：**获取抖音和 TikTok 的作品、作者及评论数据，支持下载无水印源视频和图集。

**具体能力与工作方式：**提供 REST API、命令行、Web 控制台和面向自动化调用的接口，覆盖作品、用户、评论及媒体归档等场景。下载依赖平台可返回的资源与身份状态，不保证突破内容权限。

**相对原版的区别：**为研究人员和应用开发者提供自托管数据接口，便于归档和分析。

**边界与风险：**项目说选择平台现有清晰流，并非消除所有水印；采集需注意隐私、授权和接口规则。

**来源：**[所采 README 固定版本](https://github.com/Evil0ctal/Douyin_TikTok_Download_API/blob/f8333fe68d088d99df334adf1153df94c632d892/README.md)

#### 35. [JoeanAmier/TikTokDownloader](https://github.com/JoeanAmier/TikTokDownloader)

**项目类型：**作品采集与下载器 ｜ **接口星标：**17,986 ｜ **归档字段：**未标记归档

**项目定位与功能：**支持抖音与 TikTok 视频、图集、账号作品的批量采集，并可保存作品数据。

**具体能力与工作方式：**可按作品链接、账号及不同作品类别批量处理，并使用 CSV、XLSX 或 SQLite 保存采集信息；文档列出跳过已下载作品与封面保存。新版界面仍属重构计划，不能当成现有成熟 GUI。

**相对原版的区别：**比逐个查看更便于整理公开样本、去重和导出统计数据。

**边界与风险：**部分功能依赖登录或 Cookie；README 对 Web 界面重构状态有单独说明。

**来源：**[所采 README 固定版本](https://github.com/JoeanAmier/TikTokDownloader/blob/4782d7faf63040004c3b6abd44adeb4abbbc0445/README.md)

#### 36. [jiji262/douyin-downloader](https://github.com/jiji262/douyin-downloader)

**项目类型：**作品采集与下载器 ｜ **接口星标：**12,798 ｜ **归档字段：**未标记归档

**项目定位与功能：**支持抖音单条和账号作品的下载、增量去重及按日期筛选。

**具体能力与工作方式：**项目提供命令行批量任务和面向自动化代理的版本；文档描述进度、失败重试、SQLite 去重及需要时的浏览器回退。可配置采集范围，但 Cookie 和被收集者的数据应妥善保护。

**相对原版的区别：**适合对获得授权的作品做批量归档，不必每条手工保存。

**边界与风险：**平台接口与权限可能变化；不得推断其取得了内容再分发授权。

**来源：**[所采 README 固定版本](https://github.com/jiji262/douyin-downloader/blob/8f8f55dc673a96f678d6328c3d3866489db3a678/README.md)

#### 37. [putyy/res-downloader](https://github.com/putyy/res-downloader)

**项目类型：**跨站资源下载器 ｜ **接口星标：**21,825 ｜ **归档字段：**未标记归档

**项目定位与功能：**桌面工具支持嗅探抖音、微信视频号等多种视频和音频资源。

**具体能力与工作方式：**基于 Go 与 Wails，面向 Windows、macOS、Linux，支持视频、音频、图片、m3u8 和直播流等多类资源。README 提及代理抓包；应特别保护代理、证书与账号信息。

**相对原版的区别：**一套界面处理多个平台，而不是分别使用每个平台的客户端。

**边界与风险：**需谨慎评估其代理证书对设备流量的权限。

**来源：**[所采 README 固定版本](https://github.com/putyy/res-downloader/blob/f8ac4d9c85baf28322106e40ea3fdea9867e2f74/README.md)

### 7. 小红书

#### 38. [JoeanAmier/XHS-Downloader](https://github.com/JoeanAmier/XHS-Downloader)

**项目类型：**作品采集与下载器 ｜ **接口星标：**13,574 ｜ **归档字段：**未标记归档

**项目定位与功能：**采集小红书作品信息，下载图文、视频封面及 Live Photo 等内容。

**具体能力与工作方式：**项目区分图文、视频封面和 Live Photo，并可记录作品 ID、按作品分目录、定制文件名及保存作品信息。它面向批量整理流程，不代表拥有二次传播权。

**相对原版的区别：**支持批量归档、文件命名和数据持久化，便于研究样本整理。

**边界与风险：**部分访问可能需要 Cookie；下载和传播需尊重隐私与作品权利。

**快照备注：**两次读取之间项目已更新，这里引用的是与实际核验文件一致的较早 README，不代表其最新首页。

**来源：**[所采 README 固定版本](https://github.com/JoeanAmier/XHS-Downloader/blob/1bfab502478f8fb771770602ab3c66521e4c0378/README.md)

#### 39. [putyy/res-downloader](https://github.com/putyy/res-downloader)

**项目类型：**跨站资源下载器 ｜ **接口星标：**21,825 ｜ **归档字段：**未标记归档

**项目定位与功能：**项目把小红书列为支持的资源类型之一，并提供桌面图形界面。

**具体能力与工作方式：**基于 Go 与 Wails，面向 Windows、macOS、Linux，支持视频、音频、图片、m3u8 和直播流等多类资源。README 提及代理抓包；应特别保护代理、证书与账号信息。

**相对原版的区别：**与专门的小红书采集器相比，同一工具可同时处理多个平台。

**边界与风险：**依赖资源类型、页面及版本；不等于能下载所有受保护内容。

**来源：**[所采 README 固定版本](https://github.com/putyy/res-downloader/blob/f8ac4d9c85baf28322106e40ea3fdea9867e2f74/README.md)

### 8. 快手

#### 40. [JoeanAmier/KS-Downloader](https://github.com/JoeanAmier/KS-Downloader)

**项目类型：**作品下载器 ｜ **接口星标：**914 ｜ **归档字段：**未标记归档

**项目定位与功能：**下载快手视频和图片，可保存作品信息并跳过已下载的文件。

**具体能力与工作方式：**说明书列出断点续传、作品 ID 去重、按作者归档和自定义文件名；部分附加能力仍是规划项。项目把账号批量下载写在注释中，不应视为已实现。

**相对原版的区别：**有助于对获得授权的作品建立本地归档，而非只能在 App 中浏览。

**边界与风险：**批量账号下载在 README 中并未作为已完成项，不应夸大。

**来源：**[所采 README 固定版本](https://github.com/JoeanAmier/KS-Downloader/blob/b8ecf66d46358c013df1637d46d0194a42d525e3/README.md)

#### 41. [putyy/res-downloader](https://github.com/putyy/res-downloader)

**项目类型：**跨站资源下载器 ｜ **接口星标：**21,825 ｜ **归档字段：**未标记归档

**项目定位与功能：**该项目也列出快手资源，支持音视频和直播流等多种类型。

**具体能力与工作方式：**基于 Go 与 Wails，面向 Windows、macOS、Linux，支持视频、音频、图片、m3u8 和直播流等多类资源。README 提及代理抓包；应特别保护代理、证书与账号信息。

**相对原版的区别：**可与其他平台的下载工作共用一套桌面界面。

**边界与风险：**代理证书和版权授权需要单独评估。

**来源：**[所采 README 固定版本](https://github.com/putyy/res-downloader/blob/f8ac4d9c85baf28322106e40ea3fdea9867e2f74/README.md)

### 9. 百度网盘

#### 42. [CodeTips/BaiduNetdiskPlugin-macOS](https://github.com/CodeTips/BaiduNetdiskPlugin-macOS)

**项目类型：**历史 macOS 客户端补丁 ｜ **接口星标：**8,902 ｜ **归档字段：**已归档

**项目定位与功能：**旧补丁修改本地 SVIP 图标和下载限制相关逻辑。

**具体能力与工作方式：**历史说明明确本地 SVIP 图标仅是显示效果，并称服务器仍可能限速、下载令牌会过期。作者要求旧版网盘 2.2.2；因此不能把本地补丁等同于真正的会员账户或持续高速下载。

**相对原版的区别：**它针对原客户端的展示及下载限制，而不是独立网盘客户端。

**边界与风险：**已归档；作者说明服务端仍限速且仅支持很旧的网盘版本，不能声称目前有效。

**来源：**[所采 README 固定版本](https://github.com/CodeTips/BaiduNetdiskPlugin-macOS/blob/4f76434354ec3127c9b6a80695b036dd6acccf0c/README.md)

#### 43. [houtianze/bypy](https://github.com/houtianze/bypy)

**项目类型：**命令行第三方客户端 ｜ **接口星标：**8,587 ｜ **归档字段：**未标记归档

**项目定位与功能：**Python 客户端支持文件上传、下载、列表、比较和同步。

**具体能力与工作方式：**可递归上传下载、比较目录并做向上或向下同步，支持重试和多进程；主要针对命令行环境。由于百度 API 权限，其可访问范围通常限制在云端指定应用目录。

**相对原版的区别：**适合 Linux、树莓派等无图形界面场景，以脚本方式管理网盘。

**边界与风险：**README 指出 API 权限通常限制访问指定应用目录；项目处于维护模式。

**来源：**[所采 README 固定版本](https://github.com/houtianze/bypy/blob/d5a0a75d9d2a7df0041e4bf5ce5035e54f6ea6c3/README.md)

#### 44. [yuantuo666/baiduwp-php](https://github.com/yuantuo666/baiduwp-php)

**项目类型：**分享链接解析服务 ｜ **接口星标：**6,322 ｜ **归档字段：**已归档

**项目定位与功能：**PHP 应用使用 SVIP 账号的 Cookie 获取网盘分享文件信息和下载链接。

**具体能力与工作方式：**项目以 PHP 网页服务包装分享文件信息和链接，作者明确其使用高级会员账号的 BDUSS Cookie 获取下载地址。账号 Cookie 是高敏凭证，转交未知服务会带来严重账户风险。

**相对原版的区别：**将链接解析包装成网页服务，方便对分享资源进行管理。

**边界与风险：**已归档；依赖有效账号且会接触高敏感 Cookie，不等于无条件免费提速。

**来源：**[所采 README 固定版本](https://github.com/yuantuo666/baiduwp-php/blob/73106353dfe221494c50a28b96ebba364c74e94c/README.md)

#### 45. [qjfoidnh/BaiduPCS-Go](https://github.com/qjfoidnh/BaiduPCS-Go)

**项目类型：**命令行第三方客户端 ｜ **接口星标：**6,077 ｜ **归档字段：**未标记归档

**项目定位与功能：**在 BaiduPCS-Go 基础上增加分享链接转存，支持多账号、同步及文件操作。

**具体能力与工作方式：**在原 BaiduPCS-Go 基础上加入分享与转存等功能，命令形式接近 Linux shell，可用于跨平台文件操作。作者明确说明本工具不提供高于官方客户端的下载速度。

**相对原版的区别：**面向终端和跨平台批量文件管理，提供与原版不同的工作流。

**边界与风险：**作者明确表示不提供超出官方客户端的下载提速。

**来源：**[所采 README 固定版本](https://github.com/qjfoidnh/BaiduPCS-Go/blob/1b9131817aaf8ca7dee24bc00e33ebc4c7a5cc73/README.md)

### 10. 阿里云盘

#### 46. [messense/aliyundrive-webdav](https://github.com/messense/aliyundrive-webdav)

**项目类型：**WebDAV 兼容层 ｜ **接口星标：**9,682 ｜ **归档字段：**已归档

**项目定位与功能：**把阿里云盘连接到支持 WebDAV 的第三方播放器和文件管理器。

**具体能力与工作方式：**可让支持 WebDAV 的播放器访问云盘，项目称播放可由客户端直接获取文件；它也有上传能力，但作者表示测试不充分。V2 改用开放平台接口，旧版网页或 App 的 refresh token 不再适用。

**相对原版的区别：**可在不同播放器中访问云盘文件，不必始终使用原客户端。

**边界与风险：**仓库已归档；新版接口、第三方应用权益和上传功能有局限。

**来源：**[所采 README 固定版本](https://github.com/messense/aliyundrive-webdav/blob/00caff62b55ae53327f1c8824b19b1c9532cc174/README.md)

#### 47. [tickstep/aliyunpan](https://github.com/tickstep/aliyunpan)

**项目类型：**命令行第三方客户端 ｜ **接口星标：**5,149 ｜ **归档字段：**未标记归档

**项目定位与功能：**提供阿里云盘文件管理、同步备份、相册下载和 JavaScript 插件。

**具体能力与工作方式：**功能包括多用户、备份盘与资源库切换、断点续传、上传排除规则、双向同步和共享相册下载；也能以 JavaScript 插件定制处理。某些加速需官方第三方应用权益包。

**相对原版的区别：**适合 NAS 或自动化场景，可在本地与云端之间同步。

**边界与风险：**作者提示某些加速能力需要官方第三方应用权益包，并非默认免费提速。

**来源：**[所采 README 固定版本](https://github.com/tickstep/aliyunpan/blob/f5bfbfa11d521730a55dccadc6708b72d7f5b1d2/README.md)

### 11. 微博

#### 48. [dataabc/weiboSpider](https://github.com/dataabc/weiboSpider)

**项目类型：**内容采集与导出器 ｜ **接口星标：**9,769 ｜ **归档字段：**未标记归档

**项目定位与功能：**采集一个或多个微博用户的公开资料及微博内容，支持 CSV、JSON、数据库与媒体下载。

**具体能力与工作方式：**按一个或多个用户采集资料与微博信息，可选择 TXT、CSV、JSON、数据库以及图片和视频；项目也区分需 Cookie 和免 Cookie 的版本。研究人员应控制采样范围和数据保存期限。

**相对原版的区别：**适合在许可范围内做长期数据归档和社会研究。

**边界与风险：**Cookie 与个人信息敏感；可采集不代表可以无限制收集或公开。

**来源：**[所采 README 固定版本](https://github.com/dataabc/weiboSpider/blob/720d52a58aeff3bdafdc552b90443842ebb94ba7/README.md)

#### 49. [dataabc/weibo-crawler](https://github.com/dataabc/weibo-crawler)

**项目类型：**内容采集与导出器 ｜ **接口星标：**4,733 ｜ **归档字段：**未标记归档

**项目定位与功能：**将微博用户资料、正文和互动数据保存到文件，并提供媒体存档功能。

**具体能力与工作方式：**可围绕用户和时间范围整理正文、互动字段与媒体，并提供存档、报告和评论处理流程。README 提醒新版重构可能造成破坏性更新，文档中还有需要真实环境验证的功能。

**相对原版的区别：**相较手工浏览，便于结构化整理多个时间点的样本。

**边界与风险：**作者提示新版重构存在兼容性问题，部分数据库等功能未完成真实服务验证。

**来源：**[所采 README 固定版本](https://github.com/dataabc/weibo-crawler/blob/110cdba65f7e8085f181d88b43cb917bcd388a87/README.md)

### 12. 知乎

#### 50. [zly2006/zhihu-plus-plus](https://github.com/zly2006/zhihu-plus-plus)

**项目类型：**第三方知乎客户端 ｜ **接口星标：**4,757 ｜ **归档字段：**未标记归档

**项目定位与功能：**提供去推广信息、本地推荐、关键词屏蔽和可定制阅读界面。

**具体能力与工作方式：**项目描述本地推荐权重、关键词和用户屏蔽、沉浸阅读、搜索筛选及可选 AI 辅助过滤。Android 被作者列为稳定版本，桌面与其他系统的成熟程度不同。

**相对原版的区别：**强调本地控制推荐和过滤，而不是直接沿用原版推荐方式。

**边界与风险：**作者标注不同平台处于稳定、Beta 或 Alpha；不应把所有平台视为同等成熟。

**来源：**[所采 README 固定版本](https://github.com/zly2006/zhihu-plus-plus/blob/421d186ce10136749f8916a9f0f32a7f9cbc88b7/README.md)

### 13. 豆瓣

#### 51. [zhanghai/Douya](https://github.com/zhanghai/Douya)

**项目类型：**历史第三方客户端 ｜ **接口星标：**4,532 ｜ **归档字段：**已归档

**项目定位与功能：**Material Design 豆瓣客户端，突出友邻广播、平板多列布局与界面动画。

**具体能力与工作方式：**历史版本以 Material Design 呈现友邻广播，支持旋转、平板多列和自定义标签页打开网页。它展示当时的界面设计差异，已归档并不能说明旧接口仍可使用。

**相对原版的区别：**相较当时官方 App，它更重视围绕友邻和人的内容发现。

**边界与风险：**仓库已归档，旧 API 与登录能力可能不再可用。

**来源：**[所采 README 固定版本](https://github.com/zhanghai/Douya/blob/14d2f3e6760ba4659db0d1c602159719e2c8b78b/README.md)

### 14. 微信读书

#### 52. [drunkdream/weread-exporter](https://github.com/drunkdream/weread-exporter)

**项目类型：**书籍导出工具 ｜ **接口星标：**2,418 ｜ **归档字段：**未标记归档

**项目定位与功能：**从微信读书网页渲染内容生成本地 EPUB、PDF 或 MOBI 文件。

**具体能力与工作方式：**文档解释其从网页 Canvas 的绘制文本和样式形成 Markdown，再转换为 EPUB/PDF；MOBI 则由 EPUB 经外部工具转换。读取范围仍取决于账号与具体页面，整书复制需核实授权。

**相对原版的区别：**可把网页阅读内容整理成适合电子阅读器或电脑阅读的格式。

**边界与风险：**导出整本书可能涉及版权、平台规则和账号权限，README 未保证当前版本有效。

**来源：**[所采 README 固定版本](https://github.com/drunkdream/weread-exporter/blob/80a9ccb01647951cfac70f4554eb7741089f0263/README.md)

#### 53. [malinkang/weread2notion](https://github.com/malinkang/weread2notion)

**项目类型：**笔记同步工具 ｜ **接口星标：**2,950 ｜ **归档字段：**未标记归档

**项目定位与功能：**把书籍、划线和笔记同步至 Notion，支持定时同步。

**具体能力与工作方式：**项目通过微信读书 API Key 读取书籍、划线及笔记，再用 GitHub Actions 定时同步至 Notion。更新时会删除并重建同步页面，因此不要把唯一一份个人笔记放在该页面中。

**相对原版的区别：**把微信读书内容接入个人知识管理工作流，而不是替代阅读器。

**边界与风险：**作者警告同步会重写目标页面，手工添加的重要内容可能丢失。

**来源：**[所采 README 固定版本](https://github.com/malinkang/weread2notion/blob/aa49202d214b956407e4efb358e02267c870d955/README.md)

#### 54. [zhaohongxuan/obsidian-weread-plugin](https://github.com/zhaohongxuan/obsidian-weread-plugin)

**项目类型：**笔记同步插件 ｜ **接口星标：**2,342 ｜ **归档字段：**未标记归档

**项目定位与功能：**将微信读书的划线、想法与书评同步到 Obsidian，并展示书架和阅读统计。

**具体能力与工作方式：**在 Obsidian 中提供书架、回顾、日历、统计和收藏画布；同步方向是微信读书到本地知识库。项目提醒书籍笔记正文可能重新生成，个人永久笔记宜单独保存。

**相对原版的区别：**方便在本地知识库中搜索与连接阅读记录。

**边界与风险：**需要使用者授权并管理自己的阅读数据，不负责提供免费书籍。

**来源：**[所采 README 固定版本](https://github.com/zhaohongxuan/obsidian-weread-plugin/blob/b485dd3d5b917cedf920ca93a106d2e8dde5dbe9/README.md)

### 15. 钉钉

#### 55. [nashaofu/dingtalk](https://github.com/nashaofu/dingtalk)

**项目类型：**历史第三方桌面客户端 ｜ **接口星标：**2,797 ｜ **归档字段：**已归档

**项目定位与功能：**基于钉钉网页版的 Electron 客户端，曾提供 Linux、macOS 和 Windows 桌面集成。

**具体能力与工作方式：**历史功能包括桌面通知与多显示器截图，借助 Electron 包装网页版以支持 Linux、Windows 和 macOS。网页服务下线使整条运行链断裂，因此这些只作历史记录。

**相对原版的区别：**历史上为 Linux 等桌面用户提供截图与独立窗口体验。

**边界与风险：**已归档，作者明确说明网页版下线后该项目已不可使用。

**来源：**[所采 README 固定版本](https://github.com/nashaofu/dingtalk/blob/92ca12a3f56cc2532d92043a68f545e770be38f5/README.md)

#### 56. [flydoos/DingTalkRevokeMsgPatcher](https://github.com/flydoos/DingTalkRevokeMsgPatcher)

**项目类型：**Windows 钉钉补丁 ｜ **接口星标：**807 ｜ **归档字段：**未标记归档

**项目定位与功能：**项目称支持消息防撤回、多开、未读状态控制和去除水印等。

**具体能力与工作方式：**项目声称处理文字、图片、文件、富文本及部分语音撤回，另列出消息撤回提示和多开。不同消息类型的实际效果以及企业安全软件兼容性未由本研究验证。

**相对原版的区别：**对原版 PC 客户端的消息和显示行为做可选修改。

**边界与风险：**需管理员权限并修改应用；涉及隐私、企业信息保护及版本兼容风险。

**来源：**[所采 README 固定版本](https://github.com/flydoos/DingTalkRevokeMsgPatcher/blob/73e1c7a57a995c71ebb00f448d38d3a40ad15212/README.md)

#### 57. [mohuihui/DingTalk_Assistant](https://github.com/mohuihui/DingTalk_Assistant)

**项目类型：**Windows 钉钉补丁 ｜ **接口星标：**252 ｜ **归档字段：**未标记归档

**项目定位与功能：**提供防撤回、多开和屏蔽频繁更新等功能，并提供撤销补丁选项。

**具体能力与工作方式：**三个主要功能分别是防撤回、多开和阻止频繁升级；工具还提供恢复原状态的选项。由于会修改钉钉二进制，项目关于安全性的自述不能替代独立代码或安全审计。

**相对原版的区别：**将几项办公场景下的客户端自定义合在一个工具中。

**边界与风险：**修改二进制文件；不能因为作者声明“无毒”就认定安全。

**来源：**[所采 README 固定版本](https://github.com/mohuihui/DingTalk_Assistant/blob/41bcc3bb786ca6cf62f3c0e2c28f770917168f62/README.md)

### 16. 12306

#### 58. [testerSunshine/12306](https://github.com/testerSunshine/12306)

**项目类型：**购票自动化助手 ｜ **接口星标：**33,977 ｜ **归档字段：**已归档

**项目定位与功能：**历史工具提供余票查询、登录、候补与通知等自动化功能。

**具体能力与工作方式：**历史功能表包含自动登录、余票监测、准点预售、候补和邮件等通知，并依赖当时的验证码识别方案。仓库归档和接口变化使其当前效果未知。

**相对原版的区别：**将频繁手工刷新转化为规则化查询和提醒。

**边界与风险：**仓库已归档，使用旧版 Python 及历史接口；当前购票能力未验证。

**来源：**[所采 README 固定版本](https://github.com/testerSunshine/12306/blob/a495af88346a0d794493c6030f6a6207debb5824/README.md)

#### 59. [pjialin/py12306](https://github.com/pjialin/py12306)

**项目类型：**购票自动化助手 ｜ **接口星标：**14,972 ｜ **归档字段：**未标记归档

**项目定位与功能：**提供多账号、多日期、多任务查询与通知，并可使用 Web 管理界面。

**具体能力与工作方式：**文档列出多日期、多站点和多账号任务、邮件或微信通知、Web 管理以及分布式运行。代理池在清单中仍是未完成项，不能当作已经支持。

**相对原版的区别：**面向需要集中查看多个候选行程的研究样本。

**边界与风险：**依赖账号和外部服务，自动化行为应遵守铁路平台规则。

**来源：**[所采 README 固定版本](https://github.com/pjialin/py12306/blob/52ccae8b206b828624f185bf8178e1057c6b5fb9/README.md)

### 17. 斗鱼

#### 60. [qianjiachun/douyuEx](https://github.com/qianjiachun/douyuEx)

**项目类型：**直播网页增强脚本 ｜ **接口星标：**5,407 ｜ **归档字段：**未标记归档

**项目定位与功能：**油猴脚本为斗鱼网页直播间提供界面与操作增强。

**具体能力与工作方式：**它原先通过 Tampermonkey 把功能栏嵌入斗鱼网页，并以简化直播间操作为目标。仓库明确说应平台要求无限期停止更新与发布并关闭下载，现存文档未充分列出具体功能。

**相对原版的区别：**把多端直播操作整合到网页，减少重复点击。

**边界与风险：**README 已声明停止更新与发布；保留为历史研究样本而非可用性保证。

**来源：**[所采 README 固定版本](https://github.com/qianjiachun/douyuEx/blob/9b441a30b2ae9352d4e911be54688496359864a7/README.md)

### 18. 闲鱼

#### 61. [shaxiu/XianyuAutoAgent](https://github.com/shaxiu/XianyuAutoAgent)

**项目类型：**卖家客服辅助工具 ｜ **接口星标：**9,993 ｜ **归档字段：**未标记归档

**项目定位与功能：**围绕闲鱼消息构建 AI 自动回复、上下文管理和议价路由。

**具体能力与工作方式：**项目用会话历史作为模型上下文，并按议价、技术支持和普通客服路由到不同提示词；已列出阶梯议价和日志。市场比价、RAG 与 Web 管理界面在清单中仍是规划，非现成功能。

**相对原版的区别：**相对手工客服，强调批量回复和不同商品咨询场景的自动分流。

**边界与风险：**项目可能接触聊天与账号数据；自动回复和交易行为受平台规则约束。

**来源：**[所采 README 固定版本](https://github.com/shaxiu/XianyuAutoAgent/blob/540bbc26cf02ee6348d997843942776a9be9460b/README.md)

#### 62. [zhinianboke/xianyu-auto-reply](https://github.com/zhinianboke/xianyu-auto-reply)

**项目类型：**卖家运营辅助工具 ｜ **接口星标：**8,581 ｜ **归档字段：**未标记归档

**项目定位与功能：**提供多账号消息管理、关键词或 AI 回复、商品发布及自动发货等功能。

**具体能力与工作方式：**README 描述多账号 Cookie 管理、文本或图片关键词回复、虚拟商品发货、订单及通知；另有 React 管理界面与 Android 客户端说明。该类系统会接触交易和会话数据，默认凭证及外部下载尤其需要审查。

**相对原版的区别：**将原版中分散的卖家工作流集中到一个管理后台。

**边界与风险：**README 同时引导使用外部源码渠道；未对下载内容、密钥安全或交易合规性作独立验证。

**来源：**[所采 README 固定版本](https://github.com/zhinianboke/xianyu-auto-reply/blob/42113b3cec670aca58021a246eb521527d636af2/README.md)

### 19. 优酷

#### 63. [uku/Unblock-Youku](https://github.com/uku/Unblock-Youku)

**项目类型：**浏览器扩展 ｜ **接口星标：**3,151 ｜ **归档字段：**未标记归档

**项目定位与功能：**项目描述为帮助在中国大陆以外访问相关网页服务的 Chrome 扩展。

**具体能力与工作方式：**项目是 Chrome 浏览器扩展，面向境外访问相关网页服务；配置目录保存服务器和规则信息。README 没有承诺任何付费内容自动解锁，也未验证现时地区访问效果。

**相对原版的区别：**针对地区访问限制提供历史性浏览器方案，而不是替代视频平台。

**边界与风险：**没有证据证明当前仍有效，也不能据此认定所有付费内容可看。

**来源：**[所采 README 固定版本](https://github.com/uku/Unblock-Youku/blob/83168886d064229dd00c6d45ed7f6a204907298f/README.md)

### 20. 爱奇艺

#### 64. [ZSAIm/iqiyi-parser](https://github.com/ZSAIm/iqiyi-parser)

**项目类型：**历史视频解析下载器 ｜ **接口星标：**970 ｜ **归档字段：**未标记归档

**项目定位与功能：**仓库称支持爱奇艺、B 站及部分腾讯视频的解析下载，会员内容需导入会员 Cookie。

**具体能力与工作方式：**历史界面将解析算法放到独立核心，并列出 Cookie 导入、分片下载与断点续传。作者称某些采用 SAMPLE-AES-CTR 的加密影片不能直接下载，且整个项目已停止维护。

**相对原版的区别：**将网页播放转换为本地归档流程，并尝试分离可更新的解析核心。

**边界与风险：**作者已停止维护，并明确部分加密影片不能下载；不等于破解任意会员内容。

**来源：**[所采 README 固定版本](https://github.com/ZSAIm/iqiyi-parser/blob/147f506b11d7dfc358a2c5c408337b46bca6676d/README.md)

#### 65. [wayneclub/Subtitle-Downloader](https://github.com/wayneclub/Subtitle-Downloader)

**项目类型：**跨流媒体字幕工具 ｜ **接口星标：**431 ｜ **归档字段：**未标记归档

**项目定位与功能：**命令行工具列出爱奇艺国际版 iq.com 的字幕获取，以及语言和字幕格式选择。

**具体能力与工作方式：**Python 命令行项目列出多家流媒体、字幕语言选择和 SRT/ASS 格式；不同服务可能要求各自的账户或 Cookie。它只处理字幕而非获得影片播放权，历史说明不能保证现今接口仍有效。

**相对原版的区别：**将可访问影片的字幕整理到本地，适合语言学习及无障碍研究。

**边界与风险：**说明针对国际版，不保证适配中国大陆版本；需要相应权限且 Cookie、账号及字幕版权需谨慎保护。

**来源：**[所采 README 固定版本](https://github.com/wayneclub/Subtitle-Downloader/blob/00804b4e017c1c8f8adc7e914514d73e774816b9/README.md)

### 21. 腾讯视频

#### 66. [ZSAIm/iqiyi-parser](https://github.com/ZSAIm/iqiyi-parser)

**项目类型：**历史视频解析下载器 ｜ **接口星标：**970 ｜ **归档字段：**未标记归档

**项目定位与功能：**仓库称支持爱奇艺、B 站及部分腾讯视频的解析下载，会员内容需导入会员 Cookie。

**具体能力与工作方式：**历史界面将解析算法放到独立核心，并列出 Cookie 导入、分片下载与断点续传。作者称某些采用 SAMPLE-AES-CTR 的加密影片不能直接下载，且整个项目已停止维护。

**相对原版的区别：**将网页播放转换为本地归档流程，并尝试分离可更新的解析核心。

**边界与风险：**作者已停止维护，并明确部分加密影片不能下载；不等于破解任意会员内容。

**来源：**[所采 README 固定版本](https://github.com/ZSAIm/iqiyi-parser/blob/147f506b11d7dfc358a2c5c408337b46bca6676d/README.md)

#### 67. [wayneclub/Subtitle-Downloader](https://github.com/wayneclub/Subtitle-Downloader)

**项目类型：**跨流媒体字幕工具 ｜ **接口星标：**431 ｜ **归档字段：**未标记归档

**项目定位与功能：**同一工具列出腾讯国际视频服务 WeTV 的字幕获取及字幕格式选择。

**具体能力与工作方式：**Python 命令行项目列出多家流媒体、字幕语言选择和 SRT/ASS 格式；不同服务可能要求各自的账户或 Cookie。它只处理字幕而非获得影片播放权，历史说明不能保证现今接口仍有效。

**相对原版的区别：**为可访问内容提供跨平台字幕整理，而非修改腾讯视频播放器。

**边界与风险：**文档针对 WeTV 国际版，不能认定适用中国大陆腾讯视频；账号、地区与字幕版权均有限制。

**来源：**[所采 README 固定版本](https://github.com/wayneclub/Subtitle-Downloader/blob/00804b4e017c1c8f8adc7e914514d73e774816b9/README.md)

### 22. 原神

#### 68. [Grasscutters/Grasscutter](https://github.com/Grasscutters/Grasscutter)

**项目类型：**非官方游戏服务端实现 ｜ **接口星标：**16,805 ｜ **归档字段：**未标记归档

**项目定位与功能：**项目重新实现特定游戏的部分服务端逻辑，历史功能包括登录、战斗、背包和传送。

**具体能力与工作方式：**历史功能表列出登录、战斗、好友、传送、背包和部分联机，另有管理控制台；这是对游戏服务端行为的再实现。客户端版本、内容资源与实际可玩性均须单独核实。

**相对原版的区别：**用于研究独立环境和与官方服务器不同的游戏体验。

**边界与风险：**不是官方服务；作者说明维护有限且仅兼容较旧客户端，账号与版权风险需注意。

**来源：**[所采 README 固定版本](https://github.com/Grasscutters/Grasscutter/blob/f373827a83d3e688fd3c6afb1e1c3759ca1d61c9/README.md)

#### 69. [yaagl/yet-another-anime-game-launcher](https://github.com/yaagl/yet-another-anime-game-launcher)

**项目类型：**非官方游戏启动器 ｜ **接口星标：**1,748 ｜ **归档字段：**未标记归档

**项目定位与功能：**为多款米哈游游戏提供非官方 macOS 启动环境，README 列出支持的游戏版本。

**具体能力与工作方式：**同一启动器的文档分别列出原神、崩坏：星穹铁道与绝区零的支持版本；其作用是在 macOS 提供非官方运行环境，而不附送游戏版权或账号权益。作者明确要求使用者自行承担风险。

**相对原版的区别：**为原本不直接面向该平台的游戏提供另一种运行方式。

**边界与风险：**需要合法游戏资源及适配环境；项目明确提示自行承担账号风险。

**来源：**[所采 README 固定版本](https://github.com/yaagl/yet-another-anime-game-launcher/blob/f821594b56af50ebd740c954e6a54152623574f4/README.md)

### 23. 崩坏：星穹铁道

#### 70. [yaagl/yet-another-anime-game-launcher](https://github.com/yaagl/yet-another-anime-game-launcher)

**项目类型：**非官方游戏启动器 ｜ **接口星标：**1,748 ｜ **归档字段：**未标记归档

**项目定位与功能：**同一非官方启动器的 README 将崩坏：星穹铁道列为支持的游戏之一，主要面向 macOS 环境。

**具体能力与工作方式：**同一启动器的文档分别列出原神、崩坏：星穹铁道与绝区零的支持版本；其作用是在 macOS 提供非官方运行环境，而不附送游戏版权或账号权益。作者明确要求使用者自行承担风险。

**相对原版的区别：**为希望在该系统运行该游戏的玩家提供不同于官方启动器的选择。

**边界与风险：**需要合法游戏资源及适配环境；项目明确提示自行承担账号风险。

**来源：**[所采 README 固定版本](https://github.com/yaagl/yet-another-anime-game-launcher/blob/f821594b56af50ebd740c954e6a54152623574f4/README.md)

### 24. 绝区零

#### 71. [yaagl/yet-another-anime-game-launcher](https://github.com/yaagl/yet-another-anime-game-launcher)

**项目类型：**非官方游戏启动器 ｜ **接口星标：**1,748 ｜ **归档字段：**未标记归档

**项目定位与功能：**同一非官方启动器的 README 将绝区零列为支持的游戏之一，主要面向 macOS 环境。

**具体能力与工作方式：**同一启动器的文档分别列出原神、崩坏：星穹铁道与绝区零的支持版本；其作用是在 macOS 提供非官方运行环境，而不附送游戏版权或账号权益。作者明确要求使用者自行承担风险。

**相对原版的区别：**为希望在该系统运行该游戏的玩家提供不同于官方启动器的选择。

**边界与风险：**需要合法游戏资源及适配环境；项目明确提示自行承担账号风险。

**来源：**[所采 README 固定版本](https://github.com/yaagl/yet-another-anime-game-launcher/blob/f821594b56af50ebd740c954e6a54152623574f4/README.md)

### 25. 哔咔 / PicACG（18+）

#### 72. [ComicSparks/pikapika](https://github.com/ComicSparks/pikapika)

**项目类型：**多平台成人漫画客户端 ｜ **接口星标：**8,509 ｜ **归档字段：**未标记归档

**项目定位与功能：**为哔咔漫画提供 Android、iOS 和桌面阅读、搜索、下载及导入导出。

**具体能力与工作方式：**支持多种移动与桌面平台，提供分类、搜索、阅读、下载以及将已完成内容导出为 ZIP 后跨设备导入。内容和站点均可能包含成人材料，研究展示时应限制未成年人访问。

**相对原版的区别：**将原服务的阅读体验带到多种终端，并支持已下载内容整理。

**边界与风险：**服务与内容可能涉及成人限制和版权问题；来源归属未独立核实，按中文使用生态归组。

**来源：**[所采 README 固定版本](https://github.com/ComicSparks/pikapika/blob/fed323594cc68df3eb3ac763603a8d6aa8cc6463/README.md)

#### 73. [tonquer/picacg-qt](https://github.com/tonquer/picacg-qt)

**项目类型：**桌面成人漫画客户端 ｜ **接口星标：**5,424 ｜ **归档字段：**未标记归档

**项目定位与功能：**Qt 桌面端支持哔咔漫画的搜索、查看和下载。

**具体能力与工作方式：**它用 Qt 实现桌面阅读界面，面向 Windows、Linux 和 macOS；文档将查看与下载列为核心能力。项目并非内容源本身，也未证明平台上的所有作品均已授权。

**相对原版的区别：**为 Windows、macOS 与 Linux 用户提供大屏阅读方式。

**边界与风险：**访问和再分发应遵守当地成人内容与版权规定，平台可用性可能变化。

**来源：**[所采 README 固定版本](https://github.com/tonquer/picacg-qt/blob/e5202c8a9eb096490810b47acf114e5f1eb7fc41/README.md)

#### 74. [wgh136/PicaComic](https://github.com/wgh136/PicaComic)

**项目类型：**历史多源漫画客户端 ｜ **接口星标：**8,658 ｜ **归档字段：**已归档

**项目定位与功能：**最初是哔咔客户端，后来加入 E-Hentai、JM 等多个漫画来源与本地收藏。

**具体能力与工作方式：**历史上从哔咔客户端发展为多源阅读器；说明列出 PicACG、E-Hentai、JM 和 NHentai 等来源，并提供本地与网络收藏、阅读历史和 WebDAV 同步。项目已归档，后继项目需另行核查。

**相对原版的区别：**把多个服务和下载阅读组合到一个应用中。

**边界与风险：**仓库已归档并建议关注后续项目；多源支持不代表来源均获授权。

**来源：**[所采 README 固定版本](https://github.com/wgh136/PicaComic/blob/155cf0c6d7018f9521f8c375b142bafd85e47a4d/README.md)

### 26. 禁漫天堂 / JM（18+）

#### 75. [ComicSparks/jasmine](https://github.com/ComicSparks/jasmine)

**项目类型：**多平台成人漫画客户端 ｜ **接口星标：**5,690 ｜ **归档字段：**未标记归档

**项目定位与功能：**提供漫画分类、搜索、阅读、收藏、缓存和评论等功能。

**具体能力与工作方式：**功能清单包括分类、搜索、收藏、历史、缓存、登录和评论；支持 Android、iOS 以及桌面系统。清单把游戏列为未完成，不能算作已经具备的功能。

**相对原版的区别：**支持手机及桌面不同界面，便于跨设备使用同一服务。

**边界与风险：**存在成人内容；内容权利与跨平台可用性未独立核实。

**来源：**[所采 README 固定版本](https://github.com/ComicSparks/jasmine/blob/88e0fe6b6e1f233ac77c97898641b9032563eacc/README.md)

#### 76. [tonquer/JMComic-qt](https://github.com/tonquer/JMComic-qt)

**项目类型：**桌面成人漫画客户端 ｜ **接口星标：**4,296 ｜ **归档字段：**未标记归档

**项目定位与功能：**针对 JM 的 Qt 客户端，提供漫画搜索、查看与下载。

**具体能力与工作方式：**项目以 Qt 编写桌面客户端，说明同时列出 Windows、Linux 和 macOS，重点是浏览图片与下载。其服务对象含成人内容，复制和传播须另行核查版权与当地规定。

**相对原版的区别：**相比仅在网页或手机端浏览，提供桌面端本地阅读工作流。

**边界与风险：**内容和传播受到年龄、版权及当地法律限制。

**来源：**[所采 README 固定版本](https://github.com/tonquer/JMComic-qt/blob/8a056f166379e5a4f4f2dd6769e574f7f27fc38b/README.md)

#### 77. [hect0x7/JMComic-Crawler-Python](https://github.com/hect0x7/JMComic-Crawler-Python)

**项目类型：**成人漫画接口与下载器 ｜ **接口星标：**8,421 ｜ **归档字段：**未标记归档

**项目定位与功能：**封装 JM 网页和移动端接口，可搜索、读取收藏夹并下载图片。

**具体能力与工作方式：**Python 接口覆盖站内登录、搜索、分类、评论、章节详情、图片处理与收藏夹；还提供用于批量下载的扩展框架。它是编程接口而非完整图形客户端，不能推断拥有作品授权。

**相对原版的区别：**面向批量整理与程序化归档，不是普通图形阅读器。

**边界与风险：**研究用途不自动获得作品复制许可；账号与采集频率需谨慎。

**来源：**[所采 README 固定版本](https://github.com/hect0x7/JMComic-Crawler-Python/blob/e8fab362c7299f8db080330394d56caa86b30fef/README.md)

### 27. 91Porn（18+）

#### 78. [zhaoxianjin/91porn](https://github.com/zhaoxianjin/91porn)

**项目类型：**Android 成人视频客户端 ｜ **接口星标：**1,336 ｜ **归档字段：**未标记归档

**项目定位与功能：**项目列出分类浏览、视频播放、下载和本地收藏，作者称可处理游客观看次数限制。

**具体能力与工作方式：**Android 历史功能包括分类页、播放器、视频下载和仅存储在本机的收藏，并可导出收藏链接。作者将与原站账号系统深度集成列为未来计划，而非现成能力。

**相对原版的区别：**与普通网页浏览相比，提供移动端本地收藏与下载管理。

**边界与风险：**功能是作者历史描述，未测试是否仍有效；成人内容和传播权利风险较高。

**来源：**[所采 README 固定版本](https://github.com/zhaoxianjin/91porn/blob/a891c64c37e2b0e2ea1d4f22ddbdc97afcbd3cc1/README.md)

### 28. 跨站影视 / 动漫资源（非单一原版）

#### 79. [Predidit/Kazumi](https://github.com/Predidit/Kazumi)

**项目类型：**规则式聚合播放器 ｜ **接口星标：**45,576 ｜ **归档字段：**未标记归档

**项目定位与功能：**使用用户可配置规则寻找番剧源，提供追番、字幕、播放、下载与投屏。

**具体能力与工作方式：**使用可导入或分享的 XPath 规则定义视频源，提供分集、弹幕、跨设备同步、DLNA 投屏和 Anime4K 超分辨率。规则来源与内容权利需分开审查，源站广告不由播放器自动背书。

**相对原版的区别：**将多个来源集中为统一界面，并允许自定义采集规则。

**边界与风险：**项目本身不等于某个盗版网站；具体来源可能未经授权，README 亦提醒源站广告风险。

**来源：**[所采 README 固定版本](https://github.com/Predidit/Kazumi/blob/6905a86011ca14799b31fe3bd0d213635153203b/README.md)

#### 80. [open-ani/animeko](https://github.com/open-ani/animeko)

**项目类型：**多源动漫播放器 ｜ **接口星标：**22,433 ｜ **归档字段：**未标记归档

**项目定位与功能：**整合动漫目录、云同步观看记录、多数据源、缓存和弹幕。

**具体能力与工作方式：**可从 Bangumi 查看番剧信息并同步观看进度，聚合多种来源和弹幕，支持缓存与 BitTorrent 等来源。它统一的是追番流程，内容是否获授权取决于具体来源。

**相对原版的区别：**把追番、找资源和播放集中于一处，可与单一平台作产品体验比较。

**边界与风险：**既可接触授权也可能接触未授权来源，不能仅凭播放器推断所有内容合法或盗版。

**来源：**[所采 README 固定版本](https://github.com/open-ani/animeko/blob/5bc9006ba4aea2b4ebc9e25899755bc51153fdc0/README.md)

#### 81. [FongMi/TV](https://github.com/FongMi/TV)

**项目类型：**电视媒体聚合客户端 ｜ **接口星标：**11,030 ｜ **归档字段：**未标记归档

**项目定位与功能：**支持本地文件和网址播放，提供跨站搜索、直播频道、字幕及遥控器操作。

**具体能力与工作方式：**文档列出分类、跨站搜索、收藏、播放历史、字幕弹幕、直播节目表和线路切换，还支持电视遥控、DLNA 和后台音频。平台来源和实际资源由配置决定。

**相对原版的区别：**针对电视盒子与多源媒体提供统一导航，而非某个视频平台的修改版。

**边界与风险：**实际内容取决于用户配置的来源；来源权利需单独核实。

**来源：**[所采 README 固定版本](https://github.com/FongMi/TV/blob/cdc311120b03c310f8b475ae89108b6e178a052d/README.md)

#### 82. [youhunwl/TVAPP](https://github.com/youhunwl/TVAPP)

**项目类型：**电视软件与资源目录 ｜ **接口星标：**30,625 ｜ **归档字段：**未标记归档

**项目定位与功能：**整理 TV 应用、点播接口和直播源等，并提供不同软件版本的信息。

**具体能力与工作方式：**仓库按电视影视、直播、游戏和工具等分类收录应用及接口源，供研究不同家庭影音入口。它主要是外链和软件目录，不是统一运营的视频资源库，也未独立验证其中二进制。

**相对原版的区别：**它是资源和软件的目录集合，不是单一视频 App。

**边界与风险：**目录可能包含未授权来源及第三方二进制，仓库收录不等于安全或合法。

**来源：**[所采 README 固定版本](https://github.com/youhunwl/TVAPP/blob/ba6a45c67bf99c2a6f0262f69dfdd8fec1c1a3da/README.md)

### 29. WPS Office

#### 83. [timxx/pywpsrpc](https://github.com/timxx/pywpsrpc)

**项目类型：**Linux 文档自动化接口 ｜ **接口星标：**305 ｜ **归档字段：**未标记归档

**项目定位与功能：**为 WPS Office Linux 二次开发接口提供 Python 绑定，可调用文字、表格、演示组件处理文档。

**具体能力与工作方式：**文档区分 WPS 文字、表格和演示的 Python 接口，可以打开、编辑、保存及转换文档，也可将 WPS 嵌入自己的程序。它面向 Linux，依赖已有的 WPS 与图形桌面，不附带官方软件。

**相对原版的区别：**把 WPS 接入开发者的自动化程序，而不是另做一个文档编辑器。

**边界与风险：**需要 WPS for Linux 及相应运行环境；项目不提供会员破解，集成模式存在文档所述限制。

**来源：**[所采 README 固定版本](https://github.com/timxx/pywpsrpc/blob/c930c7c19584b51d9d67e452321bbcd8da6f9190/README.md)

#### 84. [Hona-Cao/FlyPPTTimer](https://github.com/Hona-Cao/FlyPPTTimer)

**项目类型：**演示计时辅助工具 ｜ **接口星标：**342 ｜ **归档字段：**未标记归档

**项目定位与功能：**在 Windows 上联动 WPS 演示、PowerPoint 和全屏 PDF，显示演讲计时及提醒。

**具体能力与工作方式：**支持演示开始自动计时、按文件或页码段设置时长、多阶段提醒、多显示器浮层与演讲复盘。作者将浏览器遥控和会场控制列为 Pro 功能，免费与付费范围应分别核对。

**相对原版的区别：**为原有放映流程增加分段计时、讲者和多屏辅助，而不是修改 WPS 文档格式。

**边界与风险：**部分远程控制及会场功能属于付费 Pro；实际兼容性和安全性未独立测试。

**来源：**[所采 README 固定版本](https://github.com/Hona-Cao/FlyPPTTimer/blob/744bac0da2b536f593735df3ca2eaa3baced774a/README.md)

### 30. 淘宝

#### 85. [ouyangjunqiu/TaobaoEx.spider](https://github.com/ouyangjunqiu/TaobaoEx.spider)

**项目类型：**历史浏览器采集插件 ｜ **接口星标：**20 ｜ **归档字段：**未标记归档

**项目定位与功能：**历史 Chrome 插件将淘宝和商家工具快捷入口与搜索、营销报表数据采集组合在一起。

**具体能力与工作方式：**历史功能清单包括淘宝搜索结果、生意参谋及智钻报表采集，以及多个商家后台的跳转入口。它面向网页端和历史业务流程，仓库长期未更新不代表当前仍能登录或读取数据。

**相对原版的区别：**面向商家或研究人员整理网页数据，不是淘宝官方客户端或优惠券服务。

**边界与风险：**README 和仓库更新较旧，现行接口、页面兼容性和账号风险均未验证。

**来源：**[所采 README 固定版本](https://github.com/ouyangjunqiu/TaobaoEx.spider/blob/23c019fde7eb773f95fb91afaeaa04d6be74e194/README.md)

#### 86. [YoungZM339/taobao-crawler-selenium](https://github.com/YoungZM339/taobao-crawler-selenium)

**项目类型：**商品数据采集工具 ｜ **接口星标：**36 ｜ **归档字段：**未标记归档

**项目定位与功能：**使用 Python、Selenium 和 Tkinter 按关键词及页面范围采集淘宝商品信息。

**具体能力与工作方式：**使用浏览器自动化，根据配置的关键词、起始页和终止页执行商品采集；项目界面基于 Tkinter。版本较旧，页面结构、验证码及访问规则变化均可能影响结果。

**相对原版的区别：**提供浏览器自动化和图形界面，便于整理可访问的搜索样本。

**边界与风险：**站点页面与反自动化规则可能变化；采集须遵守隐私、平台规则和访问权限。

**来源：**[所采 README 固定版本](https://github.com/YoungZM339/taobao-crawler-selenium/blob/747560a5f08e9e69764038c50348f2f89d9dcbe8/README.md)

### 31. 速卖通 / AliExpress

#### 87. [Cybrarist/Discount-Bandit](https://github.com/Cybrarist/Discount-Bandit)

**项目类型：**跨商店价格追踪器 ｜ **接口星标：**770 ｜ **归档字段：**未标记归档

**项目定位与功能：**项目描述列出 AliExpress、Amazon 等商店的价格监测和达到条件后的通知。

**具体能力与工作方式：**多用户价格追踪器提供自托管网页界面与达到条件时的通知；仓库描述列出 Amazon 和 AliExpress 等商店，源码中分别有对应适配文件。价格更新与数据采集效果未经过实测。

**相对原版的区别：**把多个购物平台的价格条件整合到自托管界面，而不是替代购物或支付服务。

**边界与风险：**商店支持与价格准确性未实测；可能受地区、抓取限制和部署安全影响。

**来源：**[所采 README 固定版本](https://github.com/Cybrarist/Discount-Bandit/blob/7a58522f431ff22e772cbe76274bb8fe79590770/README.md) ｜ [同提交商店适配代码（Aliexpress.php）](https://github.com/Cybrarist/Discount-Bandit/blob/7a58522f431ff22e772cbe76274bb8fe79590770/app/Classes/Stores/Aliexpress.php)

## 五、国外／国际原版与跨站服务生态

### 1. YouTube

#### 88. [ReVanced/revanced-manager](https://github.com/ReVanced/revanced-manager)

**项目类型：**Android 通用补丁管理器 ｜ **接口星标：**30,371 ｜ **归档字段：**未标记归档

**项目定位与功能：**用于选择和应用第三方补丁，管理应用、签名和补丁设置，可作为 YouTube 等应用的补丁入口。

**具体能力与工作方式：**管理器负责下载目标应用、选择补丁、配置签名和生成修改后的安装包；它本身不定义所有 YouTube 功能。官方补丁仓库在本次检索中返回 451，故不把其不可访问内容当作已核验样本。

**相对原版的区别：**它修改原 Android 应用而不是提供独立播放器，具体功能取决于所选补丁。

**边界与风险：**管理器与补丁包是不同项目；官方 revanced-patches 仓库检索时返回法律原因限制访问。

**来源：**[所采 README 固定版本](https://github.com/ReVanced/revanced-manager/blob/2a88257b71d35c9f141907ffea67c87e51bbb0db/README.md) ｜ [GitHub 公开的 DMCA 通知及平台处理说明](https://github.com/github/dmca/blob/d2c0eaa5c651e06262fbd0bd32a30d19c4188104/2026/03/2026-03-12-morpheapp.md)

#### 89. [MorpheApp/morphe-manager](https://github.com/MorpheApp/morphe-manager)

**项目类型：**Android 补丁管理器 ｜ **接口星标：**11,363 ｜ **归档字段：**未标记归档

**项目定位与功能：**项目说明可在设备上修补 YouTube、YouTube Music 和 Reddit，包含简单模式与高级选项。

**具体能力与工作方式：**项目称在 Android 设备本地修补应用，并区分使用默认配置的简单模式与自行选取补丁的专家模式，通常不要求 Root。具体广告、播放或界面行为要以各目标应用的补丁清单为准。

**相对原版的区别：**保留原 App 界面，同时允许按需选择去广告等修改。

**边界与风险：**补丁依赖指定版本，可能违反平台条款；不是官方 Premium 授权。

**来源：**[所采 README 固定版本](https://github.com/MorpheApp/morphe-manager/blob/6ac2405892c672347d6840a3f6bd8a5de5019d5f/README.md)

#### 90. [MorpheApp/morphe-patches](https://github.com/MorpheApp/morphe-patches)

**项目类型：**Android 原客户端补丁集合 ｜ **接口星标：**5,501 ｜ **归档字段：**未标记归档

**项目定位与功能：**补丁列表包含隐藏广告、修改界面、调整播放与其他 YouTube 功能选项。

**具体能力与工作方式：**补丁表按 YouTube、YouTube Music 和 Reddit 分列受支持版本与可选修改，例如界面控制、广告过滤和播放设置。它是补丁集合，需由兼容管理器应用，并非可单独播放内容的客户端。

**相对原版的区别：**用户可针对原版细分选择功能，而不需要接受全部修改。

**边界与风险：**不同选项和视频权限受版本及服务器限制，不能保证对所有内容生效。

**来源：**[所采 README 固定版本](https://github.com/MorpheApp/morphe-patches/blob/49488bb3cdfca4b87a72edac553f19eec1c5bf82/README.md)

#### 91. [anddea/revanced-patches](https://github.com/anddea/revanced-patches)

**项目类型：**ReVanced Extended 补丁集合 ｜ **接口星标：**1,966 ｜ **归档字段：**未标记归档

**项目定位与功能：**面向 YouTube 与 YouTube Music，提供界面组件调整、SponsorBlock 等补丁。

**具体能力与工作方式：**这是独立维护的 ReVanced Extended 补丁集合，分别列出 YouTube 与 YouTube Music 的目标版本及选项，例如界面组件、外部歌词或 SponsorBlock。具体可用项取决于原应用版本。

**相对原版的区别：**保留官方客户端的基本交互，同时增加片段跳过与界面定制。

**边界与风险：**README 指定受支持的目标版本；不应将其与 ReVanced 官方仓库混同。

**来源：**[所采 README 固定版本](https://github.com/anddea/revanced-patches/blob/d4c3ce4b67155c4ea728aa831f5485bdb3d75934/README.md)

#### 92. [TeamNewPipe/NewPipe](https://github.com/TeamNewPipe/NewPipe)

**项目类型：**Android 第三方客户端 ｜ **接口星标：**41,287 ｜ **归档字段：**未标记归档

**项目定位与功能：**独立播放器支持 YouTube 等多个服务，提供后台音频、悬浮播放、本地订阅和下载。

**具体能力与工作方式：**功能表包含最高 4K 播放、后台音频、悬浮窗口、直播、字幕、本地播放列表和搜索。订阅与部分设置可本地管理，不应把其他分支的 SponsorBlock 当成它默认具备的功能。

**相对原版的区别：**无需 Google Play 服务或登录即可使用部分功能，适合隐私及轻量设备场景。

**边界与风险：**它不是官方 App；不要把 SponsorBlock 写成原版 NewPipe 已内置功能。

**来源：**[所采 README 固定版本](https://github.com/TeamNewPipe/NewPipe/blob/a3e8fdeb0857f5854963a9ece9c3f099d78fc088/README.md)

#### 93. [polymorphicshade/Tubular](https://github.com/polymorphicshade/Tubular)

**项目类型：**历史 NewPipe 分支 ｜ **接口星标：**3,150 ｜ **归档字段：**已归档

**项目定位与功能：**仓库描述称该分支在 NewPipe 基础上整合 SponsorBlock 和 Return YouTube Dislike。

**具体能力与工作方式：**2025 年历史 README 明确称其基于 NewPipe 加入 SponsorBlock 与 Return YouTube Dislike；项目后来宣布停止维护。第三方点踩数据不等于 YouTube 官方公开的完整统计。

**相对原版的区别：**相较原版 NewPipe，增加跳过赞助片段和显示第三方点踩数据的选择。

**边界与风险：**仓库已归档，现存首页声明停止维护；旧文档功能不代表当前仍可使用。

**来源：**[所采 README 固定版本](https://github.com/polymorphicshade/Tubular/blob/e2ca29fa3da00375f7b64891c1aa976a98e8e9f1/README.md) ｜ [历史功能 README（2025）](https://github.com/polymorphicshade/Tubular/blob/a86bc20ed3f6ab15f6fbb324c718da069582a4d1/README.md)

#### 94. [InfinityLoop1308/PipePipe](https://github.com/InfinityLoop1308/PipePipe)

**项目类型：**NewPipe 衍生客户端 ｜ **接口星标：**7,411 ｜ **归档字段：**未标记归档

**项目定位与功能：**在 NewPipe 基础上加入 SponsorBlock、内容过滤、播放手势和批量播放列表下载。

**具体能力与工作方式：**除 SponsorBlock 外，还列出原始标题、直播弹幕样式、AV1/VP9、关键词或频道过滤以及播放控制。部分受限内容需用户本身具有访问权限，不能由客户端自动获得授权。

**相对原版的区别：**通过额外筛选和播放控制提供不同于官方 App 的观看体验。

**边界与风险：**部分登录、限制内容和解码功能依赖具体服务及版本。

**来源：**[所采 README 固定版本](https://github.com/InfinityLoop1308/PipePipe/blob/84ab76c12efab9f3b1bd419619290d1b2948c192/README.md)

#### 95. [yuliskov/SmartTube](https://github.com/yuliskov/SmartTube)

**项目类型：**电视端第三方客户端 ｜ **接口星标：**37,051 ｜ **归档字段：**未标记归档

**项目定位与功能：**面向 Android TV 和电视盒子，支持 SponsorBlock、倍速、HDR 与遥控器定制。

**具体能力与工作方式：**专门面向 Android TV：文档列出遥控器按钮定制、直播聊天、HDR 和高分辨率播放，不支持普通手机和平板。作者另披露开发环境遭恶意软件感染、部分构建和公钥可能受影响；本研究未验证修复。

**相对原版的区别：**用大屏界面提供可选赞助片段跳过及更丰富的播放设置。

**边界与风险：**作者披露开发环境曾被恶意软件感染、部分构建可能受影响；应查看仓库公告并核验发布包。

**来源：**[所采 README 固定版本](https://github.com/yuliskov/SmartTube/blob/af4895196189ebe9e5f32c4a7ee27a51f2e29d58/README.md)

#### 96. [libre-tube/LibreTube](https://github.com/libre-tube/LibreTube)

**项目类型：**Android 第三方客户端 ｜ **接口星标：**13,142 ｜ **归档字段：**未标记归档

**项目定位与功能：**提供订阅、下载、后台播放、SponsorBlock 和可选 Piped 账户同步。

**具体能力与工作方式：**项目列出订阅分组、播放列表、观看与搜索历史、下载、后台播放、SponsorBlock 和第三方点踩服务；Piped 账号用于可选同步。下载和后台播放仍取决于来源及平台响应。

**相对原版的区别：**采用不同界面，并强调少追踪及跨设备同步的选择。

**边界与风险：**Piped 账户是可选功能，不等于可以直接同步原有 Google 账号全部订阅。

**来源：**[所采 README 固定版本](https://github.com/libre-tube/LibreTube/blob/21f35280164c16801e3191e4915ee1b544006c2f/README.md)

#### 97. [TeamPiped/Piped](https://github.com/TeamPiped/Piped)

**项目类型：**网页第三方前端 ｜ **接口星标：**10,343 ｜ **归档字段：**未标记归档

**项目定位与功能：**自托管或公共实例形式的 YouTube 前端，支持播放、播放列表和 SponsorBlock。

**具体能力与工作方式：**网页前端可提供播放列表、订阅动态、音频播放、SponsorBlock 与 Return YouTube Dislike，并可由用户选择公共实例或自行托管。所谓隐私优势依赖实例运营和实际连接路径，不等于完全匿名。

**相对原版的区别：**用户可选择不直接使用官方网页界面，并控制所用实例。

**边界与风险：**实例运营者仍可能接触请求；可用性和内容版权受外部服务影响。

**来源：**[所采 README 固定版本](https://github.com/TeamPiped/Piped/blob/6ac2c283dd92429ca4b2ec6ccf05ea9266b60d0a/README.md)

#### 98. [yt-dlp/yt-dlp](https://github.com/yt-dlp/yt-dlp)

**项目类型：**多站点下载器 ｜ **接口星标：**214,033 ｜ **归档字段：**未标记归档

**项目定位与功能：**命令行工具支持 YouTube 等众多网站的音视频下载和格式处理。

**具体能力与工作方式：**它从 youtube-dl 生态发展而来，支持多个网站、格式与字幕选择、元数据处理及自动化批量任务。不同站点的访问限制和作品授权不能因工具支持而消失。

**相对原版的区别：**面向批量归档、元数据及字幕处理，适合研究内容迁移需求。

**边界与风险：**支持网站不代表有权下载任意作品；网站接口及权限变化会影响结果。

**来源：**[所采 README 固定版本](https://github.com/yt-dlp/yt-dlp/blob/65bef5dc8cfe1776c4d79da35e439dbdbb13a708/README.md)

#### 99. [ytdl-org/youtube-dl](https://github.com/ytdl-org/youtube-dl)

**项目类型：**多站点下载器 ｜ **接口星标：**141,743 ｜ **归档字段：**未标记归档

**项目定位与功能：**历史命令行工具用于下载 YouTube 和其他视频网站内容。

**具体能力与工作方式：**以命令行方式将受支持站点的媒体整理成本地文件，并通过输出模板和格式选项适应脚本化任务。yt-dlp 是后来衍生项目，两者更新节奏和支持范围不应混同。

**相对原版的区别：**相较网页播放，它提供可脚本化的本地保存工作流。

**边界与风险：**与 yt-dlp 是有继承关系但各自独立的项目；旧版本对新网站不一定有效。

**来源：**[所采 README 固定版本](https://github.com/ytdl-org/youtube-dl/blob/41b8560994f9c9a6d1591cd48e0b5d768634b100/README.md)

### 2. YouTube Music

#### 100. [MorpheApp/morphe-manager](https://github.com/MorpheApp/morphe-manager)

**项目类型：**Android 补丁管理器 ｜ **接口星标：**11,363 ｜ **归档字段：**未标记归档

**项目定位与功能：**同一管理器也支持选择 YouTube Music 并应用对应补丁。

**具体能力与工作方式：**项目称在 Android 设备本地修补应用，并区分使用默认配置的简单模式与自行选取补丁的专家模式，通常不要求 Root。具体广告、播放或界面行为要以各目标应用的补丁清单为准。

**相对原版的区别：**在原播放器界面上按需定制功能，而不是安装独立音乐播放器。

**边界与风险：**补丁来源和目标版本必须匹配，不等于合法取得付费会员。

**来源：**[所采 README 固定版本](https://github.com/MorpheApp/morphe-manager/blob/6ac2405892c672347d6840a3f6bd8a5de5019d5f/README.md)

#### 101. [MorpheApp/morphe-patches](https://github.com/MorpheApp/morphe-patches)

**项目类型：**音乐客户端补丁集合 ｜ **接口星标：**5,501 ｜ **归档字段：**未标记归档

**项目定位与功能：**针对 YouTube Music 提供隐藏广告、调整音乐播放和自定义界面等补丁。

**具体能力与工作方式：**补丁表按 YouTube、YouTube Music 和 Reddit 分列受支持版本与可选修改，例如界面控制、广告过滤和播放设置。它是补丁集合，需由兼容管理器应用，并非可单独播放内容的客户端。

**相对原版的区别：**在保留原应用交互的基础上增加控制选项。

**边界与风险：**补丁功能及有效性受应用版本、账户和地区限制。

**来源：**[所采 README 固定版本](https://github.com/MorpheApp/morphe-patches/blob/49488bb3cdfca4b87a72edac553f19eec1c5bf82/README.md)

#### 102. [anddea/revanced-patches](https://github.com/anddea/revanced-patches)

**项目类型：**ReVanced Extended 补丁集合 ｜ **接口星标：**1,966 ｜ **归档字段：**未标记归档

**项目定位与功能：**其音乐补丁列表包括后台播放限制调整、歌词来源和 SponsorBlock。

**具体能力与工作方式：**这是独立维护的 ReVanced Extended 补丁集合，分别列出 YouTube 与 YouTube Music 的目标版本及选项，例如界面组件、外部歌词或 SponsorBlock。具体可用项取决于原应用版本。

**相对原版的区别：**适合研究保留原 App 界面、增加播放与歌词设置的需求。

**边界与风险：**部分功能需要具体版本与外部歌词服务，不能视作官方订阅。

**来源：**[所采 README 固定版本](https://github.com/anddea/revanced-patches/blob/d4c3ce4b67155c4ea728aa831f5485bdb3d75934/README.md)

#### 103. [MetrolistGroup/Metrolist](https://github.com/MetrolistGroup/Metrolist)

**项目类型：**多平台音乐客户端 ｜ **接口星标：**15,972 ｜ **归档字段：**未标记归档

**项目定位与功能：**YouTube Music 第三方客户端，支持音乐播放、账号登录、歌词与投屏等。

**具体能力与工作方式：**支持登录或不登录播放、歌词翻译、歌单导入、Last.fm/ListenBrainz 记录及多种投屏方式；Android、桌面和 iOS 能力有差异。项目提醒访问可能违反 YouTube 条款。

**相对原版的区别：**提供无广告界面和跨设备使用方式，并支持第三方听歌记录服务。

**边界与风险：**作者提醒使用可能违反 YouTube 条款，并受地区和网络条件限制。

**来源：**[所采 README 固定版本](https://github.com/MetrolistGroup/Metrolist/blob/7c37896e2b8549d50c94cc5c0720e2d1cbec4157/README.md)

#### 104. [maxrave-dev/SimpMusic](https://github.com/maxrave-dev/SimpMusic)

**项目类型：**第三方音乐客户端 ｜ **接口星标：**14,459 ｜ **归档字段：**未标记归档

**项目定位与功能：**跨平台客户端提供后台播放、歌词、播放列表、设备间资料同步等。

**具体能力与工作方式：**README 列出播放列表、同步歌词、手机与电脑资料同步、后台播放及 SponsorBlock；部分高音质功能需要相应会员。它是以 YouTube Music 为后端的独立客户端，而非原 App 的补丁。

**相对原版的区别：**把音乐服务与 SponsorBlock、个性化播放器功能组合起来。

**边界与风险：**部分功能依赖外部服务；账号安全与平台兼容未独立测试。

**来源：**[所采 README 固定版本](https://github.com/maxrave-dev/SimpMusic/blob/1a516e2243c024e1180e88de7fe0526bb656a494/README.md)

#### 105. [z-huang/InnerTune](https://github.com/z-huang/InnerTune)

**项目类型：**Android 第三方音乐客户端 ｜ **接口星标：**6,163 ｜ **归档字段：**未标记归档

**项目定位与功能：**提供搜索、后台播放、离线缓存、同步歌词和播放速度等设置。

**具体能力与工作方式：**可搜索歌曲、专辑和播放列表，支持缓存、同步歌词、音量标准化、音高与速度调整以及 Android Auto。登录或离线功能仍受服务端、地区和版权约束。

**相对原版的区别：**针对 Android Material 界面提供比普通网页更丰富的播放控制。

**边界与风险：**项目提示服务有地区限制；下载不自动获得音频版权。

**来源：**[所采 README 固定版本](https://github.com/z-huang/InnerTune/blob/bfba5ecb16795cfc93ecce73d94ca583bcec917c/README.md)

#### 106. [ytmdesktop/ytmdesktop](https://github.com/ytmdesktop/ytmdesktop)

**项目类型：**桌面第三方客户端 ｜ **接口星标：**6,840 ｜ **归档字段：**未标记归档

**项目定位与功能：**将 YouTube Music 封装为跨平台桌面应用并提供操作系统集成。

**具体能力与工作方式：**这是围绕 YouTube Music 的桌面应用项目，仓库列有 Windows、Linux 和 macOS 等构建与发行信息。它改变的是桌面使用入口，原服务账户和内容权限并不会因此消失。

**相对原版的区别：**为 Windows、macOS 和 Linux 用户提供独立桌面窗口与桌面工作流。

**边界与风险：**这不是会员破解工具，能否收听仍由原服务与账户决定。

**来源：**[所采 README 固定版本](https://github.com/ytmdesktop/ytmdesktop/blob/76c2f49e5a0f6784f6535ee41ad35864763b7dbb/README.md)

### 3. Spotify

#### 107. [SpotX-Official/SpotX](https://github.com/SpotX-Official/SpotX)

**项目类型：**Windows Spotify 补丁 ｜ **接口星标：**23,740 ｜ **归档字段：**未标记归档

**项目定位与功能：**修改 Windows 桌面版 Spotify，项目列出屏蔽横幅、视频和音频广告及隐藏部分页面内容。

**具体能力与工作方式：**项目面向 Windows 上的官方桌面安装版，列出横幅、视频和音频广告处理，可选隐藏播客或阻止自动更新。Microsoft Store 版本并非其说明中的目标，且补丁不创造服务器端订阅权益。

**相对原版的区别：**保留原客户端并提供界面净化选项。

**边界与风险：**它不是官方 Premium 账户，也不能据此承诺无损或服务器端会员权益。

**来源：**[所采 README 固定版本](https://github.com/SpotX-Official/SpotX/blob/18823547e4e82d1c1971693973ad481e0895caf5/README.md)

#### 108. [spicetify/cli](https://github.com/spicetify/cli)

**项目类型：**Spotify 桌面自定义工具 ｜ **接口星标：**25,812 ｜ **归档字段：**未标记归档

**项目定位与功能：**通过主题、CSS、扩展和自定义应用修改官方桌面客户端界面。

**具体能力与工作方式：**通过更换界面颜色、注入 CSS、加载扩展及自定义应用，改造现有桌面 Spotify；支持 Windows、macOS 和 Linux。每个扩展具体行为须单独核查，工具本身不提供音乐源。

**相对原版的区别：**突出外观和插件生态，适合研究用户对个性化界面的需求。

**边界与风险：**需与客户端版本兼容；本项目不应直接归类为盗版音乐源。

**来源：**[所采 README 固定版本](https://github.com/spicetify/cli/blob/d981fc30c3ca24b9ce0f34fcdf7011715b3ccad0/README.md)

#### 109. [team-spotube/spotube](https://github.com/team-spotube/spotube)

**项目类型：**第三方多源音乐平台 ｜ **接口星标：**51,235 ｜ **归档字段：**未标记归档

**项目定位与功能：**历史版本使用 Spotify 元数据及其他音源；所采新 README 改为插件式多源平台。

**具体能力与工作方式：**2025 年历史 README 自称使用 Spotify 数据 API，以 YouTube、Piped 或 JioSaavn 等作为音源；所采新 README 转为插件式音乐平台，列出歌词和本地播放控制。不能以历史能力保证现版仍可连接 Spotify。

**相对原版的区别：**它是独立播放器，可将不同服务组合，而非修改原 Spotify 客户端。

**边界与风险：**历史功能不代表现版仍支持 Spotify；音源及可用性取决于插件，不能一概写成直接播放 Spotify 音频。

**来源：**[所采 README 固定版本](https://github.com/team-spotube/spotube/blob/8fbb86ea430c663362832a790f60914e2371fe5b/README.md) ｜ [历史 Spotify 功能 README（2025）](https://github.com/team-spotube/spotube/blob/5567214588ad39b636e314bc64b55f3a7e74cf2f/README.md)

#### 110. [spotDL/spotify-downloader](https://github.com/spotDL/spotify-downloader)

**项目类型：**歌单匹配下载器 ｜ **接口星标：**27,088 ｜ **归档字段：**未标记归档

**项目定位与功能：**根据 Spotify 歌单或歌曲信息，在 YouTube 寻找匹配音源并保存元数据。

**具体能力与工作方式：**以 Spotify 歌曲或歌单元数据搜索 YouTube 匹配项，保存封面、歌词和标签；还提供目录同步与有限的网页界面。匹配有误时可能得到不同版本，不能表述成直接下载 Spotify 音频。

**相对原版的区别：**利用 Spotify 歌单作为索引，便于整理对应的本地音乐文件。

**边界与风险：**它不是直接从 Spotify 下载音频；匹配可能错误，作品权利需另行确认。

**来源：**[所采 README 固定版本](https://github.com/spotDL/spotify-downloader/blob/58ced9af69dce17d33ff280bafbcc917a9dba0aa/README.md)

#### 111. [Shabinder/SpotiFlyer](https://github.com/Shabinder/SpotiFlyer)

**项目类型：**历史多平台音乐下载器 ｜ **接口星标：**11,339 ｜ **归档字段：**未标记归档

**项目定位与功能：**支持 Spotify 歌单及其他平台的歌曲、专辑和播放列表下载工作流。

**具体能力与工作方式：**历史项目以 Kotlin Multiplatform 管理歌曲、专辑和播放列表，列有 Spotify、YouTube、Gaana 等服务相关工作流；桌面和 Web 当时为测试版。作者现称此项目不再更新。

**相对原版的区别：**为跨服务整理音频提供独立工具。

**边界与风险：**README 明确称 SpotiFlyer 不再更新，部分音源可能失效。

**来源：**[所采 README 固定版本](https://github.com/Shabinder/SpotiFlyer/blob/42b2d542e731dfa026beb1dc2b68422ed36573d0/README.md)

#### 112. [master131/BlockTheSpot](https://github.com/master131/BlockTheSpot)

**项目类型：**历史 Spotify 广告补丁 ｜ **接口星标：**1,360 ｜ **归档字段：**已归档

**项目定位与功能：**针对 Windows 桌面 Spotify 的横幅、音频和视频广告做拦截或跳过。

**具体能力与工作方式：**历史说明将其限定为 Windows 桌面版，并列出横幅、音频和视频广告处理以及跳曲功能；Microsoft Store 版不在目标范围。仓库已归档，作者指向后续项目 SpotX。

**相对原版的区别：**它展示早期通过修改原客户端实现去广告的需求。

**边界与风险：**已归档并由 SpotX 继承，文档测试的是旧客户端版本，不宜当作现行方案。

**来源：**[所采 README 固定版本](https://github.com/master131/BlockTheSpot/blob/cd71c4109fa7160b7f4d1d77fbfa2c0d92365678/README.md)

#### 113. [Team-xManager/xManager](https://github.com/Team-xManager/xManager)

**项目类型：**Android 修改版分发管理器 ｜ **接口星标：**12,074 ｜ **归档字段：**已归档

**项目定位与功能：**README 描述管理和安装不同音乐应用版本；代码界面字符串提及修改版及 Spotify。

**具体能力与工作方式：**管理器允许选择音乐应用的不同变体或版本，并提供卸载、打开设置、清缓存和启动等管理操作。作者描述的分发渠道与历史数据库可能变化；安装包真实性和授权未验证。

**相对原版的区别：**将版本选择和安装管理集中在一处，面向对原客户端版本有需求的用户。

**边界与风险：**已归档；来源包的安全、有效和授权状态未验证，不等同于官方 Premium。

**来源：**[所采 README 固定版本](https://github.com/Team-xManager/xManager/blob/7e8476815c840fdabd500aeb9d1f0c2243ffe9f3/README.md) ｜ [同提交应用界面字符串（Spotify / 修改版）](https://github.com/Team-xManager/xManager/blob/7e8476815c840fdabd500aeb9d1f0c2243ffe9f3/app/src/main/res/values/strings.xml)

### 4. Reddit

#### 114. [MorpheApp/morphe-manager](https://github.com/MorpheApp/morphe-manager)

**项目类型：**Android 补丁管理器 ｜ **接口星标：**11,363 ｜ **归档字段：**未标记归档

**项目定位与功能：**该管理器将 Reddit 列为内置支持的目标，用户可选择适用补丁。

**具体能力与工作方式：**项目称在 Android 设备本地修补应用，并区分使用默认配置的简单模式与自行选取补丁的专家模式，通常不要求 Root。具体广告、播放或界面行为要以各目标应用的补丁清单为准。

**相对原版的区别：**可在原 Reddit 应用上定制部分界面，而非另装独立社区客户端。

**边界与风险：**补丁与 App 版本和账号规则有关，具体效果要看补丁列表。

**来源：**[所采 README 固定版本](https://github.com/MorpheApp/morphe-manager/blob/6ac2405892c672347d6840a3f6bd8a5de5019d5f/README.md)

#### 115. [MorpheApp/morphe-patches](https://github.com/MorpheApp/morphe-patches)

**项目类型：**Reddit 原客户端补丁集合 ｜ **接口星标：**5,501 ｜ **归档字段：**未标记归档

**项目定位与功能：**补丁文档列出 Reddit 的隐藏广告和界面选项。

**具体能力与工作方式：**补丁表按 YouTube、YouTube Music 和 Reddit 分列受支持版本与可选修改，例如界面控制、广告过滤和播放设置。它是补丁集合，需由兼容管理器应用，并非可单独播放内容的客户端。

**相对原版的区别：**在保留原客户端操作习惯的同时调整推荐和界面元素。

**边界与风险：**补丁不保证绕过 Reddit API 政策或取得特殊账号权限。

**来源：**[所采 README 固定版本](https://github.com/MorpheApp/morphe-patches/blob/49488bb3cdfca4b87a72edac553f19eec1c5bf82/README.md)

#### 116. [Docile-Alligator/Infinity-For-Reddit](https://github.com/Docile-Alligator/Infinity-For-Reddit)

**项目类型：**第三方 Reddit 客户端 ｜ **接口星标：**5,555 ｜ **归档字段：**未标记归档

**项目定位与功能：**客户端提供帖子、评论浏览与自动滚动等功能，强调无广告界面。

**具体能力与工作方式：**项目列出自动滚动的 Lazy mode、帖子与评论浏览、投票、保存、发帖及未读消息；发行形式包括 Google Play 与其他版本。第三方 API 政策及订阅条件应独立确认。

**相对原版的区别：**不同于官方 App 的布局，面向更连续的阅读体验。

**边界与风险：**访问受到 Reddit API、订阅及版本政策影响。

**来源：**[所采 README 固定版本](https://github.com/Docile-Alligator/Infinity-For-Reddit/blob/026d3fd29da1124cda3be848fd7316b5c31d2ec4/README.md)

#### 117. [QuantumBadger/RedReader](https://github.com/QuantumBadger/RedReader)

**项目类型：**Android 第三方客户端 ｜ **接口星标：**2,749 ｜ **归档字段：**未标记归档

**项目定位与功能：**提供多账号、缓存、可定制滑动操作、主题以及读屏辅助。

**具体能力与工作方式：**支持自定义左右滑动动作、帖子和评论缓存、多账户、平板双栏、媒体预加载和屏幕阅读器优化。它侧重阅读与无障碍，不代表与官方客户端功能完全一致。

**相对原版的区别：**强调无追踪、离线缓存和无障碍支持，适合阅读类研究。

**边界与风险：**平台接口和功能许可会变化；不能保证所有 Reddit 功能一致。

**来源：**[所采 README 固定版本](https://github.com/QuantumBadger/RedReader/blob/3a1ab4f32a763155c49fa233cd1314173abd22d9/README.md)

#### 118. [toolbox-team/reddit-moderator-toolbox](https://github.com/toolbox-team/reddit-moderator-toolbox)

**项目类型：**版主浏览器扩展 ｜ **接口星标：**123 ｜ **归档字段：**已归档

**项目定位与功能：**为 Reddit 社区版主提供一组管理辅助工具，并将设置存储在社区 Wiki。

**具体能力与工作方式：**该浏览器工具面向社区版主，README 称版务设置和部分数据以版本化 JSON 存在 subreddit Wiki 中，以便其他应用对接。仓库已明确不再维护，不能当作持续受支持的版务系统。

**相对原版的区别：**补充官方网页的版主管理工作流，而不是普通用户客户端。

**边界与风险：**仓库已归档且标明不再维护，需以项目公告为准。

**来源：**[所采 README 固定版本](https://github.com/toolbox-team/reddit-moderator-toolbox/blob/e87b919ad507c8f9fae9adf92a53a9fc51ef8616/README.md)

### 5. Twitter / X

#### 119. [crimera/piko](https://github.com/crimera/piko)

**项目类型：**Android X 客户端补丁集合 ｜ **接口星标：**6,248 ｜ **归档字段：**未标记归档

**项目定位与功能：**Piko 的 X 补丁包含过滤推广帖、调整时间线以及媒体下载选项。

**具体能力与工作方式：**Piko 按 X/Twitter 和 Instagram 分别维护 Android 补丁表，列出受支持的 App 版本。版本 3.0 起项目使用 Morphe，具体信息流过滤、媒体或界面选项应按目标 App 查看。

**相对原版的区别：**在原客户端上提供更细粒度的界面和保存控制。

**边界与风险：**与 Morphe 及特定 X 版本配合；账号、隐私和平台条款风险需评估。

**来源：**[所采 README 固定版本](https://github.com/crimera/piko/blob/969c49f4e2b5d5e78e5ff8cf449299c40b620652/README.md)

### 6. Instagram

#### 120. [crimera/piko](https://github.com/crimera/piko)

**项目类型：**Android Instagram 补丁集合 ｜ **接口星标：**6,248 ｜ **归档字段：**未标记归档

**项目定位与功能：**同一项目的 Instagram 补丁列出广告隐藏、界面选项及帖子和短视频媒体保存。

**具体能力与工作方式：**Piko 按 X/Twitter 和 Instagram 分别维护 Android 补丁表，列出受支持的 App 版本。版本 3.0 起项目使用 Morphe，具体信息流过滤、媒体或界面选项应按目标 App 查看。

**相对原版的区别：**在原 App 基础上增加用户可选的界面过滤和素材整理。

**边界与风险：**修改可能影响账号或他人隐私；下载可见内容不等于获得传播授权。

**来源：**[所采 README 固定版本](https://github.com/crimera/piko/blob/969c49f4e2b5d5e78e5ff8cf449299c40b620652/README.md)

#### 121. [instaloader/instaloader](https://github.com/instaloader/instaloader)

**项目类型：**内容归档下载器 ｜ **接口星标：**14,082 ｜ **归档字段：**未标记归档

**项目定位与功能：**用于整理可访问的 Instagram 图片、视频、文字说明和元数据，支持断点续传。

**具体能力与工作方式：**工具可保存可访问账号的图片、视频、说明文字和元数据，并通过已下载记录或时间戳减少重复抓取。登录后仍只能访问该账号依法和依平台规则可见的内容。

**相对原版的区别：**便于把账号内容做本地化归档和结构化研究。

**边界与风险：**私人内容需要相应账户权限；不应描述为可无授权读取所有私密账号。

**来源：**[所采 README 固定版本](https://github.com/instaloader/instaloader/blob/1edcfb49130506d222d53ea283ae94334f99252c/README.rst)

### 7. TikTok

#### 122. [JoeanAmier/TikTokDownloader](https://github.com/JoeanAmier/TikTokDownloader)

**项目类型：**跨站作品采集器 ｜ **接口星标：**17,986 ｜ **归档字段：**未标记归档

**项目定位与功能：**同一采集工具也支持 TikTok 视频、图集、账号作品与基本数据保存。

**具体能力与工作方式：**可按作品链接、账号及不同作品类别批量处理，并使用 CSV、XLSX 或 SQLite 保存采集信息；文档列出跳过已下载作品与封面保存。新版界面仍属重构计划，不能当成现有成熟 GUI。

**相对原版的区别：**将 TikTok 和抖音的素材整理放在一个工作流。

**边界与风险：**访问依赖账号、地区与接口状态，数据收集应遵守隐私规则。

**来源：**[所采 README 固定版本](https://github.com/JoeanAmier/TikTokDownloader/blob/4782d7faf63040004c3b6abd44adeb4abbbc0445/README.md)

#### 123. [Evil0ctal/Douyin_TikTok_Download_API](https://github.com/Evil0ctal/Douyin_TikTok_Download_API)

**项目类型：**自托管接口与下载器 ｜ **接口星标：**21,816 ｜ **归档字段：**未标记归档

**项目定位与功能：**同时处理 TikTok 和抖音作品、作者、评论及无水印视频源。

**具体能力与工作方式：**提供 REST API、命令行、Web 控制台和面向自动化调用的接口，覆盖作品、用户、评论及媒体归档等场景。下载依赖平台可返回的资源与身份状态，不保证突破内容权限。

**相对原版的区别：**研究人员可在自托管环境中统一管理两个服务的可访问样本。

**边界与风险：**无水印来源和可访问范围取决于平台返回结果，不保证全部资源可用。

**来源：**[所采 README 固定版本](https://github.com/Evil0ctal/Douyin_TikTok_Download_API/blob/f8333fe68d088d99df334adf1153df94c632d892/README.md)

#### 124. [Xposed-Modules-Repo/com.tiktok.unlocker](https://github.com/Xposed-Modules-Repo/com.tiktok.unlocker)

**项目类型：**Android 区域环境模块 ｜ **接口星标：**74 ｜ **归档字段：**未标记归档

**项目定位与功能：**GlobalKit 调整 TikTok 可见的 SIM、网络、语言、时区及位置等区域参数。

**具体能力与工作方式：**GlobalKit 针对目标地区调整应用看到的 SIM 和网络国家码、运营商、语言、时区与 GPS 参数，需要相应模块框架。它改变的是设备环境信息而不是内容授权或账户资格。

**相对原版的区别：**提供针对地区兼容性的测试手段，而不是独立视频客户端。

**边界与风险：**项目称效果受设备、账号、网络和 App 版本影响，不能保证解除所有限制。

**来源：**[所采 README 固定版本](https://github.com/Xposed-Modules-Repo/com.tiktok.unlocker/blob/e27884d95317cb39393ca6b47c492e131cc2bd02/README.md)

### 8. Facebook

#### 125. [SysAdminDoc/HushFacebook](https://github.com/SysAdminDoc/HushFacebook)

**项目类型：**Android Facebook 补丁 ｜ **接口星标：**642 ｜ **归档字段：**未标记归档

**项目定位与功能：**Morphe 补丁项目列出隐藏赞助与推荐内容、保存媒体和定制 Reels 页面。

**具体能力与工作方式：**Android 项目把广告、推荐帖、Reels 与媒体保存等功能放进可单独选择的补丁和设置中；修改后的应用需要一致的签名才能覆盖更新。它明确与 Meta 及 Morphe 官方无隶属。

**相对原版的区别：**在原 Facebook 界面内细调信息流，而不必切换客户端。

**边界与风险：**项目与 Meta 无关；修改、媒体保存与账号使用可能受条款和版权限制。

**来源：**[所采 README 固定版本](https://github.com/SysAdminDoc/HushFacebook/blob/add90ec59b749225142933f3d582f0f845952d7a/README.md)

#### 126. [SysAdminDoc/HushFacebookWeb](https://github.com/SysAdminDoc/HushFacebookWeb)

**项目类型：**网页增强脚本与扩展 ｜ **接口星标：**65 ｜ **归档字段：**未标记归档

**项目定位与功能：**针对桌面 Facebook 网页，提供广告及推荐帖过滤、播放控制和媒体保存选项。

**具体能力与工作方式：**网页项目可作为用户脚本或 Chromium 扩展运行，目标是过滤推荐和广告并调整网页交互；不同浏览器的测试覆盖并不相同。它与 Android 版是两个项目，不应混为一个安装包。

**相对原版的区别：**与 Android 补丁对应，为浏览器用户提供不同的界面控制。

**边界与风险：**项目说明仍处于早期，且各浏览器和功能的测试程度不同。

**来源：**[所采 README 固定版本](https://github.com/SysAdminDoc/HushFacebookWeb/blob/a53c53c82588fc866be64bf488eb4d134999f65a/README.md)

### 9. Snapchat

#### 127. [SnapEnhance/web](https://github.com/SnapEnhance/web)

**项目类型：**Snapchat 网页用户脚本 ｜ **接口星标：**92 ｜ **归档字段：**未标记归档

**项目定位与功能：**README 列出媒体保存、隐藏已读或输入提示及截图提示相关修改。

**具体能力与工作方式：**网页脚本的清单包括右键保存媒体、隐藏已读和输入提示、移除失焦模糊及截图提示相关行为。部分功能会改变聊天双方的隐私预期，应事先获得同意。

**相对原版的区别：**让网页端用户对界面和状态提示有更多控制。

**边界与风险：**保存或隐藏对方预期的提示可能侵犯隐私；效果和版本兼容未独立验证。

**来源：**[所采 README 固定版本](https://github.com/SnapEnhance/web/blob/df1077b5c5c6d5a924c47063bce1bf2bc14d9b71/README.md)

### 10. WhatsApp

#### 128. [Waenhancer-Dev/WaEnhancer](https://github.com/Waenhancer-Dev/WaEnhancer)

**项目类型：**Android Xposed 模块 ｜ **接口星标：**1,956 ｜ **归档字段：**未标记归档

**项目定位与功能：**提供隐藏已读、聊天界面调整、状态下载和消息撤回相关功能。

**具体能力与工作方式：**这是 Android 的 Xposed 模块，功能围绕聊天外观、隐私状态、媒体和消息处理。作者强调它不提供付费订阅破解，也不声称破解 WhatsApp 端到端加密。

**相对原版的区别：**在不替换消息应用界面的情况下增加隐私与自定义选项。

**边界与风险：**作者明确提示封号风险，并称项目不破解付费订阅；对他人消息需尊重其隐私。

**来源：**[所采 README 固定版本](https://github.com/Waenhancer-Dev/WaEnhancer/blob/8fcc9d8167c15dc7d759de9129b3ee183ce0851a/docs/README.md)

#### 129. [WhiskeySockets/Baileys](https://github.com/WhiskeySockets/Baileys)

**项目类型：**第三方消息接口库 ｜ **接口星标：**11,911 ｜ **归档字段：**未标记归档

**项目定位与功能：**TypeScript 库通过 WhatsApp Web 协议提供消息交互能力，适用于机器人或集成开发。

**具体能力与工作方式：**项目提供 TypeScript/JavaScript 接口库，而不是供普通用户直接安装的聊天客户端；适合连接机器人或业务系统。README 提醒旧于 7.0.1 的版本存在已披露安全漏洞。

**相对原版的区别：**可把消息接入自有工作流，而不是依赖原网页手动操作。

**边界与风险：**并非 Meta 官方授权；README 提醒旧版本存在安全问题和使用条款风险。

**来源：**[所采 README 固定版本](https://github.com/WhiskeySockets/Baileys/blob/2dbbfdcb307d957d7b212fa20f133924ab34e567/.github/README.md)

### 11. Telegram

#### 130. [AyuGram/AyuGramDesktop](https://github.com/AyuGram/AyuGramDesktop)

**项目类型：**Telegram 桌面客户端分支 ｜ **接口星标：**7,661 ｜ **归档字段：**未标记归档

**项目定位与功能：**提供消息历史、撤回相关显示、字体定制、隐身和界面选项。

**具体能力与工作方式：**功能表包括可配置隐身模式、消息历史、反撤回、翻译、字体和直播展示模式。它的所谓本地 Premium 只是本机客户端功能，不代表服务器承认付费订阅。

**相对原版的区别：**相较标准 Telegram Desktop，增加消息与外观的细粒度控制。

**边界与风险：**本地显示的 Premium 等功能不等于获得 Telegram 服务端付费权益。

**来源：**[所采 README 固定版本](https://github.com/AyuGram/AyuGramDesktop/blob/0f2a31bb420de98f331990432265b131b8d836b5/README.md)

#### 131. [Neet-Nestor/Telegram-Media-Downloader](https://github.com/Neet-Nestor/Telegram-Media-Downloader)

**项目类型：**Telegram Web 下载脚本 ｜ **接口星标：**6,909 ｜ **归档字段：**未标记归档

**项目定位与功能：**在 Telegram 网页端增加图片、音频和视频保存功能，作者称可处理部分受限下载场景。

**具体能力与工作方式：**用户脚本作用于 Telegram Web，说明列出图片、GIF、语音和视频等媒体保存；部分功能只适用于特定 Web 版本。可访问群组不代表有权对其中内容进行复制或传播。

**相对原版的区别：**将聊天媒体整理到本地，不只是在线查看。

**边界与风险：**不代表有权保存私密频道内容；应取得成员和权利人许可。

**来源：**[所采 README 固定版本](https://github.com/Neet-Nestor/Telegram-Media-Downloader/blob/f5d1cf41cd67f3af1ac5b1161e32b7852f76d762/README.md)

### 12. Discord

#### 132. [BetterDiscord/BetterDiscord](https://github.com/BetterDiscord/BetterDiscord)

**项目类型：**桌面客户端修改框架 ｜ **接口星标：**9,357 ｜ **归档字段：**未标记归档

**项目定位与功能：**为 Discord 桌面应用提供插件、主题和自定义扩展能力。

**具体能力与工作方式：**它为桌面 Discord 增加可安装的插件和主题，允许分别扩展行为与外观；项目说明不支持网页版本及某些便携或沙盒安装。附加插件的权限和安全性需逐个核实。

**相对原版的区别：**允许用户自行调整原版客户端的视觉和行为。

**边界与风险：**Discord 客户端修改可能违反服务条款；插件也有账号与代码安全风险。

**来源：**[所采 README 固定版本](https://github.com/BetterDiscord/BetterDiscord/blob/6c74a44ea86c04db06562c158943b1e985112bf3/README.md)

#### 133. [Vendicated/Vencord](https://github.com/Vendicated/Vencord)

**项目类型：**Discord 客户端修改框架 ｜ **接口星标：**14,684 ｜ **归档字段：**未标记归档

**项目定位与功能：**提供内置插件、CSS 主题和跨设备设置同步等功能。

**具体能力与工作方式：**项目包含多个可开关插件、CSS 编辑和主题，还支持浏览器扩展或用户脚本形式及可选设置同步。作者称默认阻止部分分析和崩溃报告，但这不构成完全匿名保证。

**相对原版的区别：**强调插件开关及自定义，并声明默认减少部分分析与崩溃报告。

**边界与风险：**屏蔽遥测不等于完全匿名；平台升级可能造成插件失效。

**来源：**[所采 README 固定版本](https://github.com/Vendicated/Vencord/blob/d2ca11f59747f1c4fb7c10a3fee62c2ef40186f2/README.md)

#### 134. [replugged-org/replugged](https://github.com/replugged-org/replugged)

**项目类型：**Discord 客户端修改框架 ｜ **接口星标：**726 ｜ **归档字段：**未标记归档

**项目定位与功能：**轻量修改框架，提供插件和外观自定义生态。

**具体能力与工作方式：**定位为轻量级 Discord 客户端修改器，提供开发指南和 API 文档以支持社区扩展。其 FAQ 直接承认客户端修改违反 Discord 条款，实际检测和账号后果不能预测。

**相对原版的区别：**提供另一种扩展原客户端的方式，不是独立聊天平台。

**边界与风险：**项目 FAQ 明确表示此类修改违反 Discord 服务条款，账号风险不能排除。

**来源：**[所采 README 固定版本](https://github.com/replugged-org/replugged/blob/cfe39d09f712d23596b1cc206ffde053b768a702/README.md)

#### 135. [Aliucord/Aliucord](https://github.com/Aliucord/Aliucord)

**项目类型：**Android Discord 修改版 ｜ **接口星标：**4,948 ｜ **归档字段：**未标记归档

**项目定位与功能：**基于旧版 Android Discord，提供主题及可启停插件系统。

**具体能力与工作方式：**基于旧版 Android Discord，支持不重新构建即可增删、配置或禁用插件，并提供主题和内置更新器。项目称仅能阻止大部分而非全部跟踪；旧版架构与服务兼容性可能变化。

**相对原版的区别：**把多种社区扩展集成进移动客户端，并允许单独管理插件。

**边界与风险：**基于旧版应用，不保证兼容新版服务；可能违反平台条款。

**来源：**[所采 README 固定版本](https://github.com/Aliucord/Aliucord/blob/2e9a2cc3a8044f53eb0e7117195808c520b462c4/README.md)

### 13. Twitch

#### 136. [pixeltris/TwitchAdSolutions](https://github.com/pixeltris/TwitchAdSolutions)

**项目类型：**历史广告过滤方案目录 ｜ **接口星标：**11,278 ｜ **归档字段：**已归档

**项目定位与功能：**收集 Twitch 广告拦截脚本、代理和相关浏览器方案。

**具体能力与工作方式：**仓库是历史方案汇总，讨论浏览器脚本、代理和不同的直播广告处理方式，并提醒不要叠加多个 Twitch 专用拦截器。它已归档，具体方法现在可能失效。

**相对原版的区别：**把分散的直播广告处理方案集中便于比较与研究。

**边界与风险：**已归档；直播广告技术变化很快，仓库内容不保证现今有效。

**来源：**[所采 README 固定版本](https://github.com/pixeltris/TwitchAdSolutions/blob/c51ef2fe8f667f9dc9216eb550924cf0d732ce27/README.md)

#### 137. [twireapp/Twire](https://github.com/twireapp/Twire)

**项目类型：**Android 第三方客户端 ｜ **接口星标：**1,317 ｜ **归档字段：**未标记归档

**项目定位与功能：**开源 Twitch 客户端支持直播、聊天回放、画中画、账号和自定义表情。

**具体能力与工作方式：**第三方 Android 客户端列出直播回放及聊天重播、BTTV/FFZ/7TV 表情、画中画、自定义界面和账户支持。播放及广告处理依赖 Twitch 后端变化。

**相对原版的区别：**以不同 UI 集成第三方表情及去广告选项。

**边界与风险：**广告屏蔽和 API 访问依赖 Twitch 变化与地区；项目并非 Twitch 官方。

**来源：**[所采 README 固定版本](https://github.com/twireapp/Twire/blob/76a18e27ad73f4f75c41fc77562b86b70fc7d867/README.md)

#### 138. [lay295/TwitchDownloader](https://github.com/lay295/TwitchDownloader)

**项目类型：**回放与聊天归档器 ｜ **接口星标：**4,183 ｜ **归档字段：**未标记归档

**项目定位与功能：**下载 Twitch VOD、剪辑和聊天数据，并可将聊天渲染成视频或文本。

**具体能力与工作方式：**可分别保存 VOD、剪辑及聊天，并把聊天导出为 JSON、HTML 或文本；还可将表情和聊天渲染到视频。Windows 图形界面支持排队处理任务，适合有授权的直播资料归档。

**相对原版的区别：**相比单纯观看回放，更适合研究直播评论与内容的时间对应关系。

**边界与风险：**应遵守主播授权与数据隐私要求；并非解锁付费直播。

**来源：**[所采 README 固定版本](https://github.com/lay295/TwitchDownloader/blob/4d82e292123c394ffe8fa06d7f2164b0c3db634f/README.md)

### 14. Netflix

#### 139. [truedread/netflix-1080p](https://github.com/truedread/netflix-1080p)

**项目类型：**Chrome 播放增强扩展 ｜ **接口星标：**2,737 ｜ **归档字段：**未标记归档

**项目定位与功能：**项目通过修改网页播放器相关行为尝试在 Chrome 中播放 1080p 和 5.1 音频。

**具体能力与工作方式：**它通过浏览器扩展替换网页播放相关脚本，尝试启用更高分辨率与 5.1 音频；作者提醒可能增加 CPU 占用。此为客户端播放适配，不提供 Netflix 账号或订阅。

**相对原版的区别：**目标是改善某些浏览器的播放画质，而不是另建 Netflix 视频源。

**边界与风险：**依赖 Netflix 账号、套餐、DRM 和浏览器版本；不保证现今所有视频有效。

**来源：**[所采 README 固定版本](https://github.com/truedread/netflix-1080p/blob/c62159acaf76747e1a605c2bd196afd6139b76cd/README.md)

#### 140. [vladikoff/netflix-1080p-firefox](https://github.com/vladikoff/netflix-1080p-firefox)

**项目类型：**Firefox 播放增强扩展 ｜ **接口星标：**487 ｜ **归档字段：**未标记归档

**项目定位与功能：**Netflix 1080p 浏览器扩展的 Firefox 相关版本。

**具体能力与工作方式：**项目针对 Firefox 的 Netflix 网页播放，说明中给出了有无扩展的对照，并引用其他 1080p 方案。实际清晰度仍受浏览器、设备、DRM、套餐和片源共同约束。

**相对原版的区别：**针对 Firefox 用户尝试改善播放画质，提供与 Chrome 方案不同的适配。

**边界与风险：**README 资料有限且未提供现行兼容性保证，不表示免订阅观看。

**来源：**[所采 README 固定版本](https://github.com/vladikoff/netflix-1080p-firefox/blob/1142c1641cd0065129d7c42627e5f8daa0cc7d6c/README.md)

#### 141. [SensCritique/browser-extension](https://github.com/SensCritique/browser-extension)

**项目类型：**影视评分浏览器扩展 ｜ **接口星标：**52 ｜ **归档字段：**未标记归档

**项目定位与功能：**同一浏览器扩展也在 Netflix 页面显示 SensCritique 的外部评分。

**具体能力与工作方式：**扩展在流媒体影片页面叠加 SensCritique 观众评分，使用不同颜色区分评分区间，并链接到影评或搜索页；文档列出 Disney+、Netflix 和 Prime Video。它不提供视频、账号或会员权益。

**相对原版的区别：**把第三方观众评价带入原有选片界面，而不是修改播放授权。

**边界与风险：**缺少评分时仅显示查询入口，页面适配和用户数据处理需要另行审查。

**来源：**[所采 README 固定版本](https://github.com/SensCritique/browser-extension/blob/0ba66064f59843dd92190b9f0acbe0125be564fa/README.md)

### 15. Apple Music

#### 142. [ciderapp/Cider](https://github.com/ciderapp/Cider)

**项目类型：**历史第三方桌面客户端 ｜ **接口星标：**7,097 ｜ **归档字段：**已归档

**项目定位与功能：**Cider 1 是使用 Electron 等技术实现的跨平台 Apple Music 客户端。

**具体能力与工作方式：**仓库保存的是 Cider 1.x 的历史源码，采用 Electron、Vue 2 和 Webpack；维护者表示不再为该版本提供官方构建及支持。后续 Cider 版本是另一产品线，不能套用旧仓库状态。

**相对原版的区别：**以独立桌面界面访问原有服务，便于研究平台外客户端需求。

**边界与风险：**仓库已归档且不再提供一方构建或支持；不代表绕过 Apple Music 订阅。

**来源：**[所采 README 固定版本](https://github.com/ciderapp/Cider/blob/953bb5a9e26080bba2bb20438f0ddf38b0a8b260/README.md)

### 16. Windows

#### 143. [massgravel/Microsoft-Activation-Scripts](https://github.com/massgravel/Microsoft-Activation-Scripts)

**项目类型：**灰区激活脚本 ｜ **接口星标：**202,572 ｜ **归档字段：**未标记归档

**项目定位与功能：**MAS 项目自述支持 HWID、Ohook、TSforge 和在线 KMS 等 Windows / Office 激活方式。

**具体能力与工作方式：**项目把多种 Windows 与 Office 激活方式及故障排查整合为菜单式脚本，README 列出 HWID、Ohook、TSforge 和在线 KMS。不同方式适用产品和版本不同；激活状态不等同合法许可。

**相对原版的区别：**它把不同授权状态处理和故障排查集合到开源脚本中，免去分别寻找多个工具。

**边界与风险：**显示“已激活”不等于持有合法授权；未独立验证执行效果，存在安全和许可风险。

**来源：**[所采 README 固定版本](https://github.com/massgravel/Microsoft-Activation-Scripts/blob/6cfd6f455ffb4983ce567231d800f08c44c39f00/README.md)

#### 144. [zbezj/HEU_KMS_Activator](https://github.com/zbezj/HEU_KMS_Activator)

**项目类型：**灰区激活工具 ｜ **接口星标：**44,853 ｜ **归档字段：**未标记归档

**项目定位与功能：**项目附带的使用手册介绍 Windows / Office 智能激活，以及 KMS、数字和 OEM 等模式。

**具体能力与工作方式：**随仓 21 页手册描述图形界面、智能激活、KMS、数字授权、OEM 和日志；其中讨论 HWID、TSForge、KMS38 与 KMS 的选择。采集时仓库仅见 README 和两份 PDF，没有可核验的程序源码或二进制。

**相对原版的区别：**提供中文图形界面和多个激活方式选项，面向不熟悉命令行的用户。

**边界与风险：**当前 README 仅有标题，具体说明引用仓库 PDF 手册；未验证版本、二进制安全或授权合法性。

**来源：**[所采 README 固定版本](https://github.com/zbezj/HEU_KMS_Activator/blob/a41a42e100782d86723c64f2c1610d91ea097176/README.md) ｜ [同提交使用说明手册（PDF）](https://github.com/zbezj/HEU_KMS_Activator/blob/a41a42e100782d86723c64f2c1610d91ea097176/HEU_KMS_Activator%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E%E6%89%8B%E5%86%8C.pdf)

#### 145. [Raphire/Win11Debloat](https://github.com/Raphire/Win11Debloat)

**项目类型：**系统设置与精简脚本 ｜ **接口星标：**64,979 ｜ **归档字段：**未标记归档

**项目定位与功能：**提供移除部分预装应用、调整遥测和自定义 Windows 界面等设置。

**具体能力与工作方式：**PowerShell 脚本把预装应用清理、数据收集设置和界面调整整合为可选项，同时支持 Windows 10/11。修改系统设置可能产生副作用，操作前应有备份和恢复计划。

**相对原版的区别：**将分散的系统设置集中管理，适合研究用户对默认软件与数据收集的态度。

**边界与风险：**可能影响系统功能或更新，不能等同于 Windows 激活工具。

**来源：**[所采 README 固定版本](https://github.com/Raphire/Win11Debloat/blob/a4549167bbae9729d57a49643cfc4dca9f64e009/README.md)

#### 146. [valinet/ExplorerPatcher](https://github.com/valinet/ExplorerPatcher)

**项目类型：**系统界面补丁 ｜ **接口星标：**34,510 ｜ **归档字段：**未标记归档

**项目定位与功能：**调整 Windows 的任务栏、开始菜单和窗口切换器等桌面组件。

**具体能力与工作方式：**该项目增强 Windows 桌面外壳，说明中列出 Windows 10 风格任务栏、设置和更新功能；安装过程会重启 Explorer。系统更新可能改变兼容性，应与授权激活工具区分。

**相对原版的区别：**可以选择较接近旧版 Windows 的界面和操作习惯。

**边界与风险：**作者说明功能受 Windows 版本影响；系统更新后可能需要重新适配。

**来源：**[所采 README 固定版本](https://github.com/valinet/ExplorerPatcher/blob/7f9e2b600e87546fc1e88b9f2470b8f711cb5f36/README.md)

#### 147. [Open-Shell/Open-Shell-Menu](https://github.com/Open-Shell/Open-Shell-Menu)

**项目类型：**桌面界面增强 ｜ **接口星标：**9,536 ｜ **归档字段：**未标记归档

**项目定位与功能：**Classic Shell 的社区延续项目，提供经典开始菜单和资源管理器扩展。

**具体能力与工作方式：**Classic Shell 的社区继承项目提供经典开始菜单、资源管理器工具栏与状态栏；部分旧功能只适用于特定 Windows。作者警告旧版本在 Windows on ARM 上可能造成无法登录。

**相对原版的区别：**让习惯旧式 Windows 界面的用户选择不同的菜单布局。

**边界与风险：**并非 Windows 破解或激活；Windows on ARM 的旧版兼容警告见项目说明。

**来源：**[所采 README 固定版本](https://github.com/Open-Shell/Open-Shell-Menu/blob/729c3686d093da88ac70095aff18d09f4f1352cf/README.md)

### 17. Microsoft Office

#### 148. [massgravel/Microsoft-Activation-Scripts](https://github.com/massgravel/Microsoft-Activation-Scripts)

**项目类型：**灰区激活脚本 ｜ **接口星标：**202,572 ｜ **归档字段：**未标记归档

**项目定位与功能：**MAS 项目自述支持 HWID、Ohook、TSforge 和在线 KMS 等 Windows / Office 激活方式。

**具体能力与工作方式：**项目把多种 Windows 与 Office 激活方式及故障排查整合为菜单式脚本，README 列出 HWID、Ohook、TSforge 和在线 KMS。不同方式适用产品和版本不同；激活状态不等同合法许可。

**相对原版的区别：**它把不同授权状态处理和故障排查集合到开源脚本中，免去分别寻找多个工具。

**边界与风险：**显示“已激活”不等于持有合法授权；未独立验证执行效果，存在安全和许可风险。

**来源：**[所采 README 固定版本](https://github.com/massgravel/Microsoft-Activation-Scripts/blob/6cfd6f455ffb4983ce567231d800f08c44c39f00/README.md)

#### 149. [zbezj/HEU_KMS_Activator](https://github.com/zbezj/HEU_KMS_Activator)

**项目类型：**灰区激活工具 ｜ **接口星标：**44,853 ｜ **归档字段：**未标记归档

**项目定位与功能：**项目附带的使用手册介绍 Windows / Office 智能激活，以及 KMS、数字和 OEM 等模式。

**具体能力与工作方式：**随仓 21 页手册描述图形界面、智能激活、KMS、数字授权、OEM 和日志；其中讨论 HWID、TSForge、KMS38 与 KMS 的选择。采集时仓库仅见 README 和两份 PDF，没有可核验的程序源码或二进制。

**相对原版的区别：**提供中文图形界面和多个激活方式选项，面向不熟悉命令行的用户。

**边界与风险：**当前 README 仅有标题，具体说明引用仓库 PDF 手册；未验证版本、二进制安全或授权合法性。

**来源：**[所采 README 固定版本](https://github.com/zbezj/HEU_KMS_Activator/blob/a41a42e100782d86723c64f2c1610d91ea097176/README.md) ｜ [同提交使用说明手册（PDF）](https://github.com/zbezj/HEU_KMS_Activator/blob/a41a42e100782d86723c64f2c1610d91ea097176/HEU_KMS_Activator%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E%E6%89%8B%E5%86%8C.pdf)

#### 150. [LibreOffice/core](https://github.com/LibreOffice/core)

**项目类型：**独立开源替代套件 ｜ **接口星标：**4,755 ｜ **归档字段：**未标记归档

**项目定位与功能：**LibreOffice 提供文字、表格和演示文稿等办公软件，支持多种文档格式。

**具体能力与工作方式：**LibreOffice 是独立办公套件，覆盖文档、表格和演示等工作；该仓库是开发源码镜像，并提供扩展和 UNO API 相关说明。它不是对 Microsoft Office 的修改或授权绕过。

**相对原版的区别：**作为可自行安装的替代品，不需要修改 Microsoft Office。

**边界与风险：**复杂宏、排版与协作兼容性可能不同；这个 GitHub 仓库是其源码镜像。

**来源：**[所采 README 固定版本](https://github.com/LibreOffice/core/blob/972fb7420b8864c432c341c7ad0cdd6e595884e7/README.md)

#### 151. [ONLYOFFICE/DesktopEditors](https://github.com/ONLYOFFICE/DesktopEditors)

**项目类型：**独立办公套件 ｜ **接口星标：**5,891 ｜ **归档字段：**未标记归档

**项目定位与功能：**提供文档、表格、演示与 PDF 等桌面编辑器，支持 Office Open XML 文档。

**具体能力与工作方式：**桌面套件包含文档、表格、演示、PDF、表单和图表查看组件，并支持连接部分云存储。它可离线编辑本地文件，复杂文档格式和协作兼容性仍需实际验证。

**相对原版的区别：**能够在独立软件中编辑常见 Office 文件，适合离线办公。

**边界与风险：**与 Microsoft Office 是不同产品；复杂格式兼容性应逐文件测试。

**来源：**[所采 README 固定版本](https://github.com/ONLYOFFICE/DesktopEditors/blob/f05b333402617733e8ed226c00fbfd53cfb1a1fe/README.md)

#### 152. [Hona-Cao/FlyPPTTimer](https://github.com/Hona-Cao/FlyPPTTimer)

**项目类型：**PowerPoint 演示计时工具 ｜ **接口星标：**342 ｜ **归档字段：**未标记归档

**项目定位与功能：**独立 Windows 工具可随 PowerPoint 放映计时，并提供分段提示与多屏展示。

**具体能力与工作方式：**支持演示开始自动计时、按文件或页码段设置时长、多阶段提醒、多显示器浮层与演讲复盘。作者将浏览器遥控和会场控制列为 Pro 功能，免费与付费范围应分别核对。

**相对原版的区别：**为演讲者增加计时和复盘流程，而不是更改或激活 Microsoft Office。

**边界与风险：**部分手机遥控与会场功能为付费 Pro；需要兼容的原始演示软件。

**来源：**[所采 README 固定版本](https://github.com/Hona-Cao/FlyPPTTimer/blob/744bac0da2b536f593735df3ca2eaa3baced774a/README.md)

### 18. Microsoft Teams

#### 153. [IsmaelMartinez/teams-for-linux](https://github.com/IsmaelMartinez/teams-for-linux)

**项目类型：**Linux 第三方客户端 ｜ **接口星标：**5,294 ｜ **归档字段：**未标记归档

**项目定位与功能：**以 Teams 网页版为基础，提供通知、系统托盘、主题和多账号配置。

**具体能力与工作方式：**该应用包装 Teams 网页版，并补充 Linux 系统通知、主题、屏幕共享和多账户配置。它依赖 Microsoft 的网页服务，因此网页不支持的功能不会自动由包装器补齐。

**相对原版的区别：**帮助 Linux 用户获得更接近本机桌面应用的操作体验。

**边界与风险：**项目不属于 Microsoft，功能上限仍受 Teams 网页版限制。

**来源：**[所采 README 固定版本](https://github.com/IsmaelMartinez/teams-for-linux/blob/724d93939d2abe93e7dcdeb45f2e248ffe5c280f/README.md)

### 19. macOS

#### 154. [dortania/OpenCore-Legacy-Patcher](https://github.com/dortania/OpenCore-Legacy-Patcher)

**项目类型：**旧设备兼容补丁 ｜ **接口星标：**19,223 ｜ **归档字段：**未标记归档

**项目定位与功能：**使用 OpenCore 等组件，让部分不再受官方支持的旧 Mac 尝试安装和运行较新 macOS。

**具体能力与工作方式：**基于 OpenCore 和 Lilu，为部分旧 Mac 增加较新 macOS 启动及驱动适配；文档列出图形加速、无线和部分系统更新能力。功能与风险因机型和系统版本而异。

**相对原版的区别：**延长旧硬件的使用周期，并尝试恢复部分硬件功能。

**边界与风险：**兼容性因机型和系统而异；这不是购买授权或激活工具。

**来源：**[所采 README 固定版本](https://github.com/dortania/OpenCore-Legacy-Patcher/blob/b36abba19ce8494ae0e3e036df23b960ed61e56c/README.md)

#### 155. [acidanthera/OpenCorePkg](https://github.com/acidanthera/OpenCorePkg)

**项目类型：**第三方引导工具 ｜ **接口星标：**15,729 ｜ **归档字段：**未标记归档

**项目定位与功能：**开源引导器及开发工具，提供与 Apple 平台相关的启动和配置能力。

**具体能力与工作方式：**仓库提供 OpenCore 引导器与开发 SDK，还包括 Apple 磁盘映像加载、键盘输入及签名验证相关 UEFI 库。它属于底层启动组件，需要针对硬件谨慎配置，而非操作系统分发包。

**相对原版的区别：**为多种硬件适配与启动研究提供基础组件。

**边界与风险：**这是底层引导工具，不是现成的 macOS 盗版发行版；配置错误可能无法启动。

**来源：**[所采 README 固定版本](https://github.com/acidanthera/OpenCorePkg/blob/1a97812d7572739c64f9b0fb0c09763ce3d50746/README.md)

### 20. Adobe Photoshop

#### 156. [Diolinux/PhotoGIMP](https://github.com/Diolinux/PhotoGIMP)

**项目类型：**替代软件界面补丁 ｜ **接口星标：**18,617 ｜ **归档字段：**未标记归档

**项目定位与功能：**修改开源 GIMP 的布局和配置，使其更接近 Photoshop 用户熟悉的操作方式。

**具体能力与工作方式：**补丁重排 GIMP 工具栏、提供类似 Photoshop 的快捷键和启动界面，并调整画布空间；应用前会覆盖现有 GIMP 配置。其功能来自 GIMP，不改变 Adobe 软件或许可证。

**相对原版的区别：**降低从 Photoshop 转向其他图像编辑器的学习成本。

**边界与风险：**它修改的是 GIMP 而不是 Photoshop，本身不破解 Adobe 订阅。

**来源：**[所采 README 固定版本](https://github.com/Diolinux/PhotoGIMP/blob/fc61a8f4518eaf18659b749e9464ff32b6607739/README.md)

#### 157. [KDE/krita](https://github.com/KDE/krita)

**项目类型：**独立数字绘画替代品 ｜ **接口星标：**10,907 ｜ **归档字段：**未标记归档

**项目定位与功能：**提供数字绘画、插画与漫画创作能力的开源软件。

**具体能力与工作方式：**Krita 是以数字绘画和插画为重点的跨平台开源程序，项目使用 KDE 和 Qt 生态；GitHub 仓库说明它是镜像。可与 Photoshop 比较绘画工作流，但它不是 Adobe 的修改版。

**相对原版的区别：**可以独立承担部分绘画工作，不需更改或激活 Photoshop。

**边界与风险：**产品定位和文件兼容性不同，不能视为 Photoshop 的完整复制品。

**来源：**[所采 README 固定版本](https://github.com/KDE/krita/blob/e88bb41b6b54cdfe592e2f1ecaad03c9b7d48462/README.md)

### 21. JetBrains IDE 激活

#### 158. [opklnm004/jetbrains-license-server](https://github.com/opklnm004/jetbrains-license-server)

**项目类型：**低可信度许可服务器项目 ｜ **接口星标：**79 ｜ **归档字段：**未标记归档

**项目定位与功能：**README 声称提供 JetBrains 许可证生成、服务器模拟和相关代理集成。

**具体能力与工作方式：**作者自称使用 Spring Boot 提供许可证生成、服务器模拟、产品数据库和 Web 管理界面，并提到代理集成。这些仅是项目声明；许可有效性、兼容范围与二进制安全均未独立验证。

**相对原版的区别：**它代表针对商业开发工具授权成本的灰区需求，区别于正常 IDE 插件。

**边界与风险：**项目规模小且未运行验证；声称的兼容性、生成许可有效性与软件安全均未知。

**来源：**[所采 README 固定版本](https://github.com/opklnm004/jetbrains-license-server/blob/9a69121621c92d93385bf9bef192afe3c20fe6a8/README.md)

### 22. VS Code

#### 159. [VSCodium/vscodium](https://github.com/VSCodium/vscodium)

**项目类型：**社区二进制构建 ｜ **接口星标：**34,436 ｜ **归档字段：**未标记归档

**项目定位与功能：**用脚本构建微软开源 vscode 源码，提供社区默认配置的独立二进制。

**具体能力与工作方式：**这是利用脚本构建微软开源 VS Code 源码的社区发行版，不是独立维护的源码 fork。项目强调社区默认配置与许可证差异；专有 Marketplace、扩展和微软服务可能有额外限制。

**相对原版的区别：**减少微软品牌和默认遥测相关组件，满足偏好社区发行版的用户。

**边界与风险：**作者明确说这不是源码 fork；部分微软专有扩展和服务不能保证兼容。

**来源：**[所采 README 固定版本](https://github.com/VSCodium/vscodium/blob/822731d026fbdad499a488542b56c96c08e9e68d/README.md)

### 23. Google Chrome

#### 160. [gorhill/uBlock](https://github.com/gorhill/uBlock)

**项目类型：**浏览器内容过滤扩展 ｜ **接口星标：**70,069 ｜ **归档字段：**未标记归档

**项目定位与功能：**uBlock Origin 使用过滤规则屏蔽网页广告和其他内容。

**具体能力与工作方式：**uBlock Origin 使用可选过滤列表处理广告、跟踪与恶意网址，并允许用户自定义规则。项目说明 Firefox 与 Chromium 的扩展政策不同，Chromium 的原版 MV2 扩展已受商店下架影响。

**相对原版的区别：**在原浏览器上提供可定制过滤，而不必替换浏览器。

**边界与风险：**项目提示旧版扩展已受 Chrome 的扩展机制和商店政策限制；不能承诺目前可正常安装。

**来源：**[所采 README 固定版本](https://github.com/gorhill/uBlock/blob/d68bab052e417af44d656f99a4aff862efcf91b2/README.md)

#### 161. [darkreader/darkreader](https://github.com/darkreader/darkreader)

**项目类型：**网页深色模式扩展 ｜ **接口星标：**22,672 ｜ **归档字段：**未标记归档

**项目定位与功能：**分析网页并生成可调整的深色显示效果。

**具体能力与工作方式：**扩展分析网页后生成深色样式，提供亮度、对比度等调整；项目也公开可供网站调用的代码接口。复杂网页需要单独测试，深色转换不是原浏览器的破解。

**相对原版的区别：**为缺少原生夜间模式的网站提供统一的阅读样式。

**边界与风险：**动态页面和图片的显示可能需要单站调整；不是浏览器破解版。

**来源：**[所采 README 固定版本](https://github.com/darkreader/darkreader/blob/a5720d957ab3adca86959fdc297f345d87bafbf3/README.md)

### 24. Mozilla Firefox

#### 162. [gorhill/uBlock](https://github.com/gorhill/uBlock)

**项目类型：**浏览器内容过滤扩展 ｜ **接口星标：**70,069 ｜ **归档字段：**未标记归档

**项目定位与功能：**uBlock Origin 使用过滤规则屏蔽网页广告和其他内容。

**具体能力与工作方式：**uBlock Origin 使用可选过滤列表处理广告、跟踪与恶意网址，并允许用户自定义规则。项目说明 Firefox 与 Chromium 的扩展政策不同，Chromium 的原版 MV2 扩展已受商店下架影响。

**相对原版的区别：**在原浏览器上提供可定制过滤，而不必替换浏览器。

**边界与风险：**不同浏览器对扩展机制支持不同，README 提示 Chrome 商店版本限制。

**来源：**[所采 README 固定版本](https://github.com/gorhill/uBlock/blob/d68bab052e417af44d656f99a4aff862efcf91b2/README.md)

#### 163. [darkreader/darkreader](https://github.com/darkreader/darkreader)

**项目类型：**网页深色模式扩展 ｜ **接口星标：**22,672 ｜ **归档字段：**未标记归档

**项目定位与功能：**分析网页并生成可调整的深色显示效果。

**具体能力与工作方式：**扩展分析网页后生成深色样式，提供亮度、对比度等调整；项目也公开可供网站调用的代码接口。复杂网页需要单独测试，深色转换不是原浏览器的破解。

**相对原版的区别：**为缺少原生夜间模式的网站提供统一的阅读样式。

**边界与风险：**动态页面和图片的显示可能需要单站调整；不是浏览器破解版。

**来源：**[所采 README 固定版本](https://github.com/darkreader/darkreader/blob/a5720d957ab3adca86959fdc297f345d87bafbf3/README.md)

### 25. Postman

#### 164. [usebruno/bruno](https://github.com/usebruno/bruno)

**项目类型：**独立 API 客户端替代品 ｜ **接口星标：**48,798 ｜ **归档字段：**未标记归档

**项目定位与功能：**Bruno 在本地文件夹保存 API 请求集合，可通过 Git 等工具协作。

**具体能力与工作方式：**Bruno 将 API 集合保存为本地文件，可借助 Git 版本控制和团队协作，并提供命令行与跨平台客户端。多数功能开源，另有付费版本；数据仍需自行做好备份和密钥保护。

**相对原版的区别：**侧重离线和本地数据管理，为 Postman 用户提供不同工作流。

**边界与风险：**是独立产品而非修改 Postman；项目也提供部分商业版本。

**来源：**[所采 README 固定版本](https://github.com/usebruno/bruno/blob/a5801b72ad30243dd5bfdfff369c730a8623e826/readme.md)

### 26. ChatGPT / OpenAI API

#### 165. [ChatGPTNextWeb/NextChat](https://github.com/ChatGPTNextWeb/NextChat)

**项目类型：**多模型聊天前端 ｜ **接口星标：**88,983 ｜ **归档字段：**未标记归档

**项目定位与功能：**提供可自部署或托管的 AI 聊天界面，并支持多家模型服务。

**具体能力与工作方式：**该聊天前端列出多模型接入、Markdown、流式回复、提示词模板和桌面客户端，并支持自行部署及部分本地模型。接入第三方模型时仍要核实服务商的数据处理、密钥和费用。

**相对原版的区别：**把多个模型接入一个界面并可自定义部署，而非只能使用单一官方网页。

**边界与风险：**实际模型访问可能需要 API 密钥和费用；不能将其当成免费 ChatGPT Plus。

**来源：**[所采 README 固定版本](https://github.com/ChatGPTNextWeb/NextChat/blob/1d3dc331512929a4b1d3e82354e72acce33b5c7a/README.md)

### 27. Minecraft

#### 166. [PrismLauncher/PrismLauncher](https://github.com/PrismLauncher/PrismLauncher)

**项目类型：**第三方游戏启动器 ｜ **接口星标：**11,335 ｜ **归档字段：**未标记归档

**项目定位与功能：**管理多个 Minecraft 安装实例，并支持不同配置和模组工作流。

**具体能力与工作方式：**项目由 MultiMC 分支发展，可分别管理多个 Minecraft 安装实例及各自配置，便于在版本或模组环境之间切换。它需要合法取得游戏及账户权限，不是自动购买游戏的程序。

**相对原版的区别：**可以将不同版本或整合包分开管理，减少对单一官方启动器的依赖。

**边界与风险：**它不是游戏本体或自动取得正版授权的工具。

**来源：**[所采 README 固定版本](https://github.com/PrismLauncher/PrismLauncher/blob/bd563744e751fc5e6cef7a4062013b7af523d989/README.md)

#### 167. [CaffeineMC/sodium](https://github.com/CaffeineMC/sodium)

**项目类型：**客户端性能模组 ｜ **接口星标：**5,883 ｜ **归档字段：**未标记归档

**项目定位与功能：**为 Minecraft 提供替代渲染引擎，以提高帧率并减少卡顿。

**具体能力与工作方式：**Sodium 替换 Minecraft 客户端的一部分渲染实现，目标是提高帧率、降低微卡顿并修复部分图形问题。它需要与游戏和模组加载器版本匹配，实际提升幅度因硬件而异。

**相对原版的区别：**针对游戏运行性能做优化，而不是仅更换启动界面。

**边界与风险：**效果依赖硬件、版本与其他模组；性能提升幅度未独立测试。

**来源：**[所采 README 固定版本](https://github.com/CaffeineMC/sodium/blob/10232e3f093ca9ee87c446a2ebdc6cdda6353654/README.md)

#### 168. [MeteorDevelopment/meteor-client](https://github.com/MeteorDevelopment/meteor-client)

**项目类型：**游戏功能模组 ｜ **接口星标：**4,052 ｜ **归档字段：**未标记归档

**项目定位与功能：**面向 Minecraft Fabric 的实用模组，项目将其定位于无政府规则服务器。

**具体能力与工作方式：**项目自称是面向 Minecraft Fabric 及无政府规则服务器的实用模组；README 本身没有完整列出全部游戏功能。不同服务器对辅助工具的规则差异较大，避免夸称具体能力或合规性。

**相对原版的区别：**提供原版之外的可扩展游戏辅助功能。

**边界与风险：**具体插件及服务器规则不同，使用辅助功能可能导致服务器处罚。

**来源：**[所采 README 固定版本](https://github.com/MeteorDevelopment/meteor-client/blob/e55811569069a1d00ec55532e5c9fdf9d10f23f8/README.md)

### 28. Steam

#### 169. [OpenSteam001/OpenSteamTool](https://github.com/OpenSteam001/OpenSteamTool)

**项目类型：**灰区游戏解锁工具 ｜ **接口星标：**2,730 ｜ **归档字段：**未标记归档

**项目定位与功能：**项目声称可处理未拥有的 Steam 游戏和 DLC，并提供相关配置及文件加载。

**具体能力与工作方式：**作者声称处理未拥有的游戏或 DLC、加载相关配置及管理清单，还列出配置热更新。它是版权争议明显的灰区工具；本研究未运行、未验证解锁效果或程序安全性。

**相对原版的区别：**集中处理游戏与 DLC 的访问配置，属于争议性工具，而非正版商店功能。

**边界与风险：**仅为作者声称，实际有效性和安全均未验证；未授权获取游戏涉及版权与账号风险。

**来源：**[所采 README 固定版本](https://github.com/OpenSteam001/OpenSteamTool/blob/2a08b0bfdc96c9e3f75df20f3f37bc8d8c09ee3a/README.md)

#### 170. [FroggMaster/CreamInstaller](https://github.com/FroggMaster/CreamInstaller)

**项目类型：**灰区 DLC 解锁工具 ｜ **接口星标：**2,026 ｜ **归档字段：**未标记归档

**项目定位与功能：**项目为 Steam、Epic 和 Ubisoft 游戏定位相关文件并生成或安装 DLC 解锁配置。

**具体能力与工作方式：**项目称可识别已安装的 Steam、Epic 和 Ubisoft 游戏，整理相关 DLC 信息，并为选择的游戏生成或安装解锁器配置。是否有效、兼容及被授权均需分别核实，不能保证所有游戏可用。

**相对原版的区别：**将原本分散的附加内容工具统一为图形化管理流程。

**边界与风险：**是否有效因游戏而异；项目并不授予 DLC 购买权，下载的组件也需独立安全审查。

**来源：**[所采 README 固定版本](https://github.com/FroggMaster/CreamInstaller/blob/c83ff68195dcdcaaffb5581b293303db99af374c/README.md)

#### 171. [SteamGridDB/steam-rom-manager](https://github.com/SteamGridDB/steam-rom-manager)

**项目类型：**游戏库管理工具 ｜ **接口星标：**2,633 ｜ **归档字段：**未标记归档

**项目定位与功能：**批量将模拟器游戏、其他商店游戏或程序加入 Steam，并整理封面。

**具体能力与工作方式：**用于把本地程序或模拟器游戏的入口批量加入 Steam，并为游戏库整理来自 SteamGridDB 的封面。它管理快捷方式与艺术素材，不负责提供游戏文件或使用权。

**相对原版的区别：**把不同来源的本地游戏集中到 Steam 界面。

**边界与风险：**管理入口不等于破解 Steam 或自动取得游戏文件和授权。

**来源：**[所采 README 固定版本](https://github.com/SteamGridDB/steam-rom-manager/blob/a02608984941eea9361afbc4a7b1fe2a162845e8/README.md)

### 29. GameCube / Wii

#### 172. [dolphin-emu/dolphin](https://github.com/dolphin-emu/dolphin)

**项目类型：**游戏主机模拟器 ｜ **接口星标：**15,947 ｜ **归档字段：**未标记归档

**项目定位与功能：**在 Windows、Linux、macOS 和 Android 等平台模拟运行 GameCube / Wii 游戏。

**具体能力与工作方式：**模拟器运行 GameCube 与 Wii 软件，面向 Windows、Linux、macOS 和 Android；图形与控制方式取决于设备和具体游戏。软件本身不托管 ROM，也不自动赋予游戏复制权。

**相对原版的区别：**使用户能在其他硬件上运行兼容游戏，获得不同的图形与输入选项。

**边界与风险：**模拟器本身不等于盗版资源站；游戏镜像获取和使用应遵守适用法律。

**来源：**[所采 README 固定版本](https://github.com/dolphin-emu/dolphin/blob/d15875a37476671217867c7f794ce903d1993493/Readme.md)

### 30. Google Photos

#### 173. [immich-app/immich](https://github.com/immich-app/immich)

**项目类型：**自托管相册替代品 ｜ **接口星标：**121,138 ｜ **归档字段：**未标记归档

**项目定位与功能：**提供照片和视频上传、自动备份、相册与多用户管理。

**具体能力与工作方式：**自托管相册列出移动端自动备份、共享相册、去重、元数据与人脸或对象搜索，以及多用户管理。它把服务器和备份责任交给使用者，不能代替异地独立备份。

**相对原版的区别：**数据可由使用者自行托管，适合研究云相册迁移和数据控制需求。

**边界与风险：**它不是 Google Photos 修改版；作者提醒仍需独立备份。

**来源：**[所采 README 固定版本](https://github.com/immich-app/immich/blob/c1e251705ec8afb817fea0514f0b3c5cc1664289/README.md)

#### 174. [ente/ente](https://github.com/ente/ente)

**项目类型：**独立加密相册替代品 ｜ **接口星标：**30,945 ｜ **归档字段：**未标记归档

**项目定位与功能：**Ente Photos 提供端到端加密、相册、照片管理及跨平台客户端。

**具体能力与工作方式：**Ente 仓库同时包含照片和身份验证器客户端及服务端；Photos 列出端到端加密、共享相册、搜索、导入导出和后台上传。可选择托管服务或自行部署，套餐和运维成本需另行确认。

**相对原版的区别：**与依赖单一平台相比，侧重加密和可迁移的数据管理。

**边界与风险：**是独立服务而非 Google Photos 免费扩容；套餐、托管和可用性须自行核实。

**来源：**[所采 README 固定版本](https://github.com/ente/ente/blob/e8bacbb3820c798a04c0527c5b3540f77b047437/README.md)

### 31. Google Drive

#### 175. [rclone/rclone](https://github.com/rclone/rclone)

**项目类型：**多云存储管理工具 ｜ **接口星标：**61,641 ｜ **归档字段：**未标记归档

**项目定位与功能：**命令行工具支持 Google Drive 和多个云存储之间的文件同步、复制等操作。

**具体能力与工作方式：**支持多种云存储和本地文件之间的复制、同步与校验，还提供加密、合并和分块等虚拟后端。它依赖各服务账号、接口与配额，并不会增加 Google Drive 的购买容量。

**相对原版的区别：**可统一管理不同云端并接入脚本或服务器任务。

**边界与风险：**仍需目标云服务的授权及配额，不是免费破解存储空间。

**来源：**[所采 README 固定版本](https://github.com/rclone/rclone/blob/7b2cb79d863b90b08da9dcf318e2cad4f1152959/README.md)

#### 176. [astrada/google-drive-ocamlfuse](https://github.com/astrada/google-drive-ocamlfuse)

**项目类型：**Linux 文件系统适配器 ｜ **接口星标：**5,991 ｜ **归档字段：**未标记归档

**项目定位与功能：**以 FUSE 将 Google Drive 挂载到 Linux，提供常规文件读写和多账号支持。

**具体能力与工作方式：**通过 FUSE 将云盘显示为 Linux 文件系统，普通文件可读写，支持多账户、回收站和共享内容。Google Docs、Sheets、Slides 按设定格式导出并以只读方式访问。

**相对原版的区别：**让其他本地程序以文件系统方式访问云盘。

**边界与风险：**Google Docs、Sheets、Slides 在项目描述中是导出格式的只读访问。

**来源：**[所采 README 固定版本](https://github.com/astrada/google-drive-ocamlfuse/blob/b3a9c0a6f24b67a04cfc6404ca387c9b4d5f665f/README.md)

### 32. Android

#### 177. [topjohnwu/Magisk](https://github.com/topjohnwu/Magisk)

**项目类型：**Android 系统自定义框架 ｜ **接口星标：**64,643 ｜ **归档字段：**未标记归档

**项目定位与功能：**提供 Root 权限管理、模块、启动镜像处理与 Zygisk 组件。

**具体能力与工作方式：**套件由 MagiskSU 权限管理、模块、启动镜像工具 MagiskBoot 和 Zygisk 等组件组成，面向 Android 定制。它并非 Windows 激活器；Root 权限可能增加设备与应用的安全风险。

**相对原版的区别：**为设备所有者提供原 Android 系统之外的模块化定制能力。

**边界与风险：**Root 和启动环境修改可能影响安全更新、银行应用及保修；与 Windows 激活无关。

**来源：**[所采 README 固定版本](https://github.com/topjohnwu/Magisk/blob/a212cd92b74174f87c720ff849461a90943b382f/README.MD)

#### 178. [LSPosed/LSPosed](https://github.com/LSPosed/LSPosed)

**项目类型：**Xposed 模块框架 ｜ **接口星标：**25,874 ｜ **归档字段：**未标记归档

**项目定位与功能：**基于 Riru / Zygisk 的 Hook 框架，让模块在运行时修改系统或应用行为。

**具体能力与工作方式：**LSPosed 借助 Riru 或 Zygisk 提供与 Xposed 接近的 ART Hook 接口，让其他模块改变应用运行行为；README 列出 Android 8.1 至 14 的支持范围。各模块不自动获得安全审计。

**相对原版的区别：**不同模块可以分别启停，适用于研究应用增强生态。

**边界与风险：**依赖受支持的 Android 及 Root 环境；部分模块可能获取敏感信息。

**来源：**[所采 README 固定版本](https://github.com/LSPosed/LSPosed/blob/df74d83eb03a44cc6ad268841ac2ada28d077c77/README.md)

#### 179. [LSPosed/LSPatch](https://github.com/LSPosed/LSPatch)

**项目类型：**免 Root 补丁框架 ｜ **接口星标：**9,527 ｜ **归档字段：**已归档

**项目定位与功能：**将所需组件加入目标 APK，以提供不依赖 Root 的 Xposed 类能力。

**具体能力与工作方式：**它通过把 dex 和原生库注入目标 APK，提供免 Root 的模块运行方式；最低 Android 版本和目标 App 签名限制需留意。仓库已归档，不能假设新系统仍得到维护。

**相对原版的区别：**相比修改整机 Root 环境，可针对单个应用进行模块化处理。

**边界与风险：**仓库已归档；重签名可能影响更新和完整性检查。

**来源：**[所采 README 固定版本](https://github.com/LSPosed/LSPatch/blob/bbe8d93fb9230f7b04babaf1c4a11642110f55a6/README.md)

#### 180. [android-hacker/VirtualXposed](https://github.com/android-hacker/VirtualXposed)

**项目类型：**虚拟化模块框架 ｜ **接口星标：**16,100 ｜ **归档字段：**未标记归档

**项目定位与功能：**在虚拟环境中运行部分应用和 Xposed 模块，不要求解锁设备或 Root。

**具体能力与工作方式：**在虚拟容器中加载应用与 Xposed 模块，历史支持 Android 5 至 10；不修改系统分区，因此系统级模块无法正常工作，也不支持资源 Hook。

**相对原版的区别：**适合在特定旧系统上测试应用级模块，不必直接修改系统分区。

**边界与风险：**文档列出 Android 版本和资源 Hook 限制；不能假定所有模块都支持。

**来源：**[所采 README 固定版本](https://github.com/android-hacker/VirtualXposed/blob/122beb371519cb2d221ce06756361aaa30e2674f/README.md)

### 33. Google Play 服务

#### 181. [microg/GmsCore](https://github.com/microg/GmsCore)

**项目类型：**Google Play 服务替代实现 ｜ **接口星标：**15,650 ｜ **归档字段：**未标记归档

**项目定位与功能：**为缺少 Google Play Services 的系统提供其部分自由软件兼容实现。

**具体能力与工作方式：**microG Services 是 Google Play Services 部分接口的自由实现，目标是在未安装官方服务的 Android 环境运行依赖这些接口的应用。项目未声称覆盖所有官方 API 或确保所有 App 兼容。

**相对原版的区别：**帮助依赖相关接口的应用在不同 Android 环境中尝试运行。

**边界与风险：**不是 Google 官方服务；兼容性取决于应用和系统配置。

**来源：**[所采 README 固定版本](https://github.com/microg/GmsCore/blob/5e45583986b1902590b5e385bcce76014e1ebd0c/README.md)

### 34. Pixiv（部分内容18+）

#### 182. [ultranity/Pix-EzViewer](https://github.com/ultranity/Pix-EzViewer)

**项目类型：**Android 第三方绘画社区客户端 ｜ **接口星标：**1,318 ｜ **归档字段：**未标记归档

**项目定位与功能：**提供 Pixiv 浏览、内容过滤、批量下载、多账号和主题等功能。

**具体能力与工作方式：**支持 Material 主题、横竖屏与导航栏选择、内容过滤、批量下载、历史记录和多用户切换；还列出文件命名与辅助搜索。Pixiv 同时有全年龄和受限作品，权限与版权不能混同。

**相对原版的区别：**在独立客户端中增加阅读与素材整理选项。

**边界与风险：**Pixiv 同时有全年龄与成人内容；年龄权限、作者版权和访问设置仍适用。

**来源：**[所采 README 固定版本](https://github.com/ultranity/Pix-EzViewer/blob/3c23c6475d36ec854b9f35ec1898fdd683e51589/README.md)

### 35. E-Hentai（18+）

#### 183. [xiaojieonly/Ehviewer_CN_SXJ](https://github.com/xiaojieonly/Ehviewer_CN_SXJ)

**项目类型：**Android 成人漫画客户端 ｜ **接口星标：**30,123 ｜ **归档字段：**未标记归档

**项目定位与功能：**面向 E-Hentai 的 Android 浏览器，持续更新阅读和下载相关组件。

**具体能力与工作方式：**项目说明它是 E-Hentai 的 Android 浏览器，更新记录涉及本地图集导入与画廊信息处理。作者特别提醒谨防冒充官网；对于历史版本和外部分发包，本研究没有运行或验证。

**相对原版的区别：**提供适合移动设备的独立界面，满足图库阅读与整理需求。

**边界与风险：**作者提醒识别冒充官网；成人内容、账号和下载涉及隐私与版权风险。

**来源：**[所采 README 固定版本](https://github.com/xiaojieonly/Ehviewer_CN_SXJ/blob/6251097487db5c640c6c38a1a50e3cd5ce3c83bf/README.md)

#### 184. [seven332/EhViewer](https://github.com/seven332/EhViewer)

**项目类型：**历史 Android 成人漫画客户端 ｜ **接口星标：**9,931 ｜ **归档字段：**已归档

**项目定位与功能：**早期 E-Hentai 安卓客户端，为后续同类应用提供重要历史样本。

**具体能力与工作方式：**这是早期的非官方 E-Hentai Android 浏览器，仓库主要保留构建说明和截图；现已明确标记弃用。因为文档功能说明有限，不将其他 EhViewer 分支的特性直接套用。

**相对原版的区别：**把站点图库阅读带到移动端，而不是通过网页浏览。

**边界与风险：**已归档且明确弃用；现存 README 未详细保证具体新功能。

**来源：**[所采 README 固定版本](https://github.com/seven332/EhViewer/blob/ba6d41b91f53b0835f73fb2903b5c4ff1259786c/README.md)

#### 185. [EhPanda-Team/EhPanda](https://github.com/EhPanda-Team/EhPanda)

**项目类型：**iOS / iPadOS 成人漫画客户端 ｜ **接口星标：**4,096 ｜ **归档字段：**未标记归档

**项目定位与功能：**基于 SwiftUI 的非官方 E-Hentai 客户端，面向苹果移动设备。

**具体能力与工作方式：**SwiftUI 客户端面向 iOS/iPadOS，README 区分可选择的使用统计与默认启用且无法关闭的发行版崩溃报告；源码自行构建则没有这两类上报。该说明只反映项目声明，未作网络验证。

**相对原版的区别：**提供适合 iOS 设备的原生界面，而不只依赖网页阅读。

**边界与风险：**README 说明使用数据分享需用户选择，发行版另有崩溃报告；安装与系统版本受限。

**来源：**[所采 README 固定版本](https://github.com/EhPanda-Team/EhPanda/blob/61312719e31dc5178c0ea4f1187a0ab8f8bbc55c/README.md)

#### 186. [jiangtian616/JHenTai](https://github.com/jiangtian616/JHenTai)

**项目类型：**跨平台成人漫画客户端 ｜ **接口星标：**5,959 ｜ **归档字段：**未标记归档

**项目定位与功能：**支持搜索、阅读、下载、收藏及多种阅读布局，覆盖手机和桌面。

**具体能力与工作方式：**基于 Flutter 的多端客户端列出画廊搜索、阅读、下载、收藏和不同方向的阅读布局；文档将 macOS、Linux 构建列为不再维护。设备、登录和站点访问限制须分别核实。

**相对原版的区别：**提供本地图片读取、离线任务管理和适配不同屏幕的界面。

**边界与风险：**项目称 macOS 与 Linux 版本不再维护，内容访问及版权仍受限制。

**来源：**[所采 README 固定版本](https://github.com/jiangtian616/JHenTai/blob/f6996bb9ef6f18a695c512b58f9d94c757d5ec52/README.md)

#### 187. [tonquer/ehentai-qt](https://github.com/tonquer/ehentai-qt)

**项目类型：**桌面成人漫画客户端 ｜ **接口星标：**1,543 ｜ **归档字段：**已归档

**项目定位与功能：**Qt 客户端支持 E-Hentai / ExHentai 的搜索、收藏、浏览和下载。

**具体能力与工作方式：**Qt 桌面应用覆盖 E-Hentai 与 ExHentai 的搜索、收藏、查看和下载，并提供网络连接相关选项。仓库已归档，保存成人作品需关注年龄与版权要求。

**相对原版的区别：**针对 Windows、macOS 和 Linux 提供不同于网页的桌面体验。

**边界与风险：**已归档；访问及传播成人作品须遵守当地法律与版权规则。

**来源：**[所采 README 固定版本](https://github.com/tonquer/ehentai-qt/blob/3763dbb8da5589ebfeaa3a2aff0004d01614076d/README.md)

#### 188. [wgh136/PicaComic](https://github.com/wgh136/PicaComic)

**项目类型：**历史多源漫画客户端 ｜ **接口星标：**8,658 ｜ **归档字段：**已归档

**项目定位与功能：**该项目除哔咔外也列出 E-Hentai / ExHentai 为支持来源。

**具体能力与工作方式：**历史上从哔咔客户端发展为多源阅读器；说明列出 PicACG、E-Hentai、JM 和 NHentai 等来源，并提供本地与网络收藏、阅读历史和 WebDAV 同步。项目已归档，后继项目需另行核查。

**相对原版的区别：**可在统一界面管理不同站点漫画与收藏。

**边界与风险：**已归档；连接来源不代表项目获得站点或作品授权。

**来源：**[所采 README 固定版本](https://github.com/wgh136/PicaComic/blob/155cf0c6d7018f9521f8c375b142bafd85e47a4d/README.md)

### 36. NHentai（18+）

#### 189. [Dar9586/NClientV2](https://github.com/Dar9586/NClientV2)

**项目类型：**Android 成人漫画客户端 ｜ **接口星标：**2,065 ｜ **归档字段：**未标记归档

**项目定位与功能：**支持标签搜索、标签屏蔽、漫画下载、收藏和应用 PIN 锁。

**具体能力与工作方式：**项目提供按关键词或标签搜索、包含或排除标签、隐藏或模糊特定内容、下载、收藏和 PIN 锁；历史支持较旧 Android 版本。锁屏不等于端到端加密或完全隐私保障。

**相对原版的区别：**为 NHentai 阅读提供便于本地组织与隐私保护的界面。

**边界与风险：**内容面向成人；站点可访问性和下载权利不由客户端保证。

**来源：**[所采 README 固定版本](https://github.com/Dar9586/NClientV2/blob/d418226f423bb61312a35840dea4ce685b5cc213/README.md)

#### 190. [maxwai/NClientV3](https://github.com/maxwai/NClientV3)

**项目类型：**Android 成人漫画客户端分支 ｜ **接口星标：**810 ｜ **归档字段：**未标记归档

**项目定位与功能：**由 NClientV2 派生，提供标签搜索、下载、收藏和 PIN 等功能。

**具体能力与工作方式：**由 NClientV2 派生，保留搜索、标签过滤、收藏、书签与 PIN 等功能；README 给出 Android 8 起的支持，并为部分旧系统提供单独版本。新分支不保证与旧版数据完全兼容。

**相对原版的区别：**在既有客户端基础上继续提供另一条版本线与迁移方案。

**边界与风险：**较新 Android 版本要求与原版不同；不保证兼容所有设备。

**来源：**[所采 README 固定版本](https://github.com/maxwai/NClientV3/blob/42a1b8fc7188154db9c8a175cd70864314e68e2b/README.md)

#### 191. [wgh136/PicaComic](https://github.com/wgh136/PicaComic)

**项目类型：**历史多源漫画客户端 ｜ **接口星标：**8,658 ｜ **归档字段：**已归档

**项目定位与功能：**README 的内置来源清单包含 NHentai，并提供下载、历史和收藏。

**具体能力与工作方式：**历史上从哔咔客户端发展为多源阅读器；说明列出 PicACG、E-Hentai、JM 和 NHentai 等来源，并提供本地与网络收藏、阅读历史和 WebDAV 同步。项目已归档，后继项目需另行核查。

**相对原版的区别：**用户无需为每个漫画服务分别使用一套界面。

**边界与风险：**项目已归档，来源和内容的授权状态需分别核实。

**来源：**[所采 README 固定版本](https://github.com/wgh136/PicaComic/blob/155cf0c6d7018f9521f8c375b142bafd85e47a4d/README.md)

### 37. Kemono / Coomer（18+及版权风险）

#### 192. [Yuvi9587/Kemono-Downloader](https://github.com/Yuvi9587/Kemono-Downloader)

**项目类型：**跨站内容归档器 ｜ **接口星标：**678 ｜ **归档字段：**未标记归档

**项目定位与功能：**支持从 Kemono、Coomer 及其他列出的网站按创作者或帖子整理图像、视频和附件。

**具体能力与工作方式：**项目列出按文件类型、大小或关键词筛选，多线程、暂停恢复、按创作者或帖子建目录，以及仅导出链接。它是多站归档工具而非内容托管站，站点与作品授权需分开核查。

**相对原版的区别：**提供并发、暂停恢复和筛选，降低整理大量帖子时的重复劳动。

**边界与风险：**相关资源站可能传播未经授权的创作者内容；未核实每一站当前可用性。

**来源：**[所采 README 固定版本](https://github.com/Yuvi9587/Kemono-Downloader/blob/9d2261c3aee7e68a368a6b25696bdc7add56b46d/readme.md)

#### 193. [Emy69/CoomerDL](https://github.com/Emy69/CoomerDL)

**项目类型：**跨站内容归档器 ｜ **接口星标：**792 ｜ **归档字段：**未标记归档

**项目定位与功能：**Windows 桌面下载器提供去重、重试及部分成人资源网站的文件整理。

**具体能力与工作方式：**Windows 图形界面提供下载队列、重试、SQLite 去重和分类目录；作者把部分扩展能力放在付费版本。README 同时明确标示 coomer.st 与 kemono.cr 在该工具中失效。

**相对原版的区别：**将链接、下载队列和本地目录管理整合成图形界面。

**边界与风险：**README 标记原 coomer.st 与 kemono.cr 当前不可用；不能称这些站点现在一定可下载。

**来源：**[所采 README 固定版本](https://github.com/Emy69/CoomerDL/blob/7d1c748a8934bf74117519034d593dd823a21dc2/README.md)

### 38. 成人媒体库（18+，非单一原版）

#### 194. [stashapp/stash](https://github.com/stashapp/stash)

**项目类型：**自托管媒体管理器 ｜ **接口星标：**13,541 ｜ **归档字段：**未标记归档

**项目定位与功能：**对本地普通及成人媒体提供标签、元数据、检索、统计和网页播放。

**具体能力与工作方式：**自托管网页应用为已有图片和视频提供标签、统计、检索及插件化元数据获取，可整理普通和成人媒体。程序本身不提供已授权内容，媒体来源和个人信息须自行管理。

**相对原版的区别：**研究者或用户可自主整理已有文件，而不是依赖单一在线平台。

**边界与风险：**程序本身不证明媒体来源合法，也不自动提供网站上的付费内容。

**来源：**[所采 README 固定版本](https://github.com/stashapp/stash/blob/8777c0beed0605b4620341fb9de9a6467132f1b3/README.md)

### 39. 跨站盗版目录 / 资源生态（非单一原版）

#### 195. [Igglybuff/awesome-piracy](https://github.com/Igglybuff/awesome-piracy)

**项目类型：**盗版资源导航目录 ｜ **接口星标：**26,920 ｜ **归档字段：**已归档

**项目定位与功能：**项目自述汇总盗版与 warez 相关链接，按媒体和工具分类组织。

**具体能力与工作方式：**这是明确自述为 warez 与盗版链接的历史导航清单，涵盖资源站、工具和传输相关类别。仓库已经归档；其外链可能失效、侵权或存在恶意软件，不能将目录等同于资源托管方。

**相对原版的区别：**作为明确的灰区目录样本，可研究盗版资源供需与导航结构。

**边界与风险：**已归档，链接可能失效、包含恶意站点或侵权内容；它是目录，不是所有资源的托管者。

**来源：**[所采 README 固定版本](https://github.com/Igglybuff/awesome-piracy/blob/ac8a4fd668d3b54cf1417f5c537dd5d55ca735db/readme.md)

#### 196. [fmhy/FMHY](https://github.com/fmhy/FMHY)

**项目类型：**跨类型资源导航目录 ｜ **接口星标：**16,173 ｜ **归档字段：**未标记归档

**项目定位与功能：**按影视、音乐、游戏、图书、下载和种子等类别组织外部资源。

**具体能力与工作方式：**导航覆盖影视、音乐、游戏、电子书、下载、种子、教育和工具等多类外部站点。它同时包含普通免费资源和可能涉版权争议的来源，不能对整份目录一概定性。

**相对原版的区别：**适合观察跨品类免费资源及非英语资源的发现路径。

**边界与风险：**目录同时包含合法与可能未经授权的链接，不能把全部资源一概判为盗版。

**来源：**[所采 README 固定版本](https://github.com/fmhy/FMHY/blob/8af7be5e4f120b953b92b5766a4ff404b76b2b3e/README.md)

#### 197. [recloudstream/cloudstream](https://github.com/recloudstream/cloudstream)

**项目类型：**扩展式多媒体播放器 ｜ **接口星标：**11,551 ｜ **归档字段：**未标记归档

**项目定位与功能：**Android 媒体中心可通过扩展增加视频来源、播放与下载能力。

**具体能力与工作方式：**CloudStream 是 Android 扩展式媒体中心；README 明确默认不附带任何视频来源，需通过扩展增加来源。能否观看以及版权状态取决于所选扩展，播放器本身不是具体盗版站。

**相对原版的区别：**将不同来源整合到统一播放器，但默认不自带视频源。

**边界与风险：**作者要求不要使用侵权扩展；实际来源的合法性应单独判断。

**来源：**[所采 README 固定版本](https://github.com/recloudstream/cloudstream/blob/4e4ab0848b455853c198e533392cbc7e491de469/README.md)

#### 198. [iptv-org/iptv](https://github.com/iptv-org/iptv)

**项目类型：**公开 IPTV 播放列表目录 ｜ **接口星标：**146,217 ｜ **归档字段：**未标记归档

**项目定位与功能：**收集世界各地公开可访问的 IPTV 频道列表和相关节目资料。

**具体能力与工作方式：**项目整理可通过播放器读取的 IPTV 播放列表，另关联节目单和频道数据库等资料。公开可访问不等于具有转播许可，频道授权应逐项核验。

**相对原版的区别：**用户可将统一播放列表导入支持直播的播放器。

**边界与风险：**公开可访问不必然代表获得再分发授权；本项目不能直接等同于盗版站。

**来源：**[所采 README 固定版本](https://github.com/iptv-org/iptv/blob/5cdd13c1378055e670173ec51acca51fba784685/README.md)

#### 199. [Jackett/Jackett](https://github.com/Jackett/Jackett)

**项目类型：**种子索引适配器 ｜ **接口星标：**16,500 ｜ **归档字段：**未标记归档

**项目定位与功能：**将应用的搜索请求转换为不同种子站的查询，再返回统一格式结果。

**具体能力与工作方式：**它将各索引站不同的查询方式转换为 Torznab 或 TorrentPotato 等统一接口，支持公共及私有索引站。它处理的是搜索适配，不直接存储被索引的影视或软件文件。

**相对原版的区别：**为多个索引来源提供统一搜索接口，便于管理媒体资料。

**边界与风险：**本身不是内容仓库；索引来源可能合法或侵权，须按具体内容判断。

**来源：**[所采 README 固定版本](https://github.com/Jackett/Jackett/blob/eab39667b04eba9498f532e40e78822467a259c6/README.md)

#### 200. [webtorrent/webtorrent](https://github.com/webtorrent/webtorrent)

**项目类型：**浏览器 P2P 客户端 ｜ **接口星标：**31,497 ｜ **归档字段：**未标记归档

**项目定位与功能：**在浏览器和 Node.js 中通过 BitTorrent / WebRTC 提供流式文件传输。

**具体能力与工作方式：**JavaScript 客户端可在浏览器和 Node.js 中传输多个种子，将文件暴露为流并支持未完成时定位播放。BitTorrent 与 WebRTC 是中性技术，版权判断针对具体内容及授权。

**相对原版的区别：**可以边接收边播放并用于合法的去中心化分发。

**边界与风险：**传输技术中性；是否侵权取决于具体文件及授权，不应将软件本身定性为盗版。

**来源：**[所采 README 固定版本](https://github.com/webtorrent/webtorrent/blob/dd9f8ae030e392ee6dcd79b6f53b38d8622a647d/README.md)

#### 201. [qbittorrent/qBittorrent](https://github.com/qbittorrent/qBittorrent)

**项目类型：**BitTorrent 下载客户端 ｜ **接口星标：**42,318 ｜ **归档字段：**未标记归档

**项目定位与功能：**开源桌面种子下载工具，用于管理基于 BitTorrent 的文件传输。

**具体能力与工作方式：**这是基于 C++、Qt 和 libtorrent 的开源 BitTorrent 桌面客户端，提供跨平台文件传输管理。它不是资源目录；既可用于合法发行，也可能被用于未授权内容传播。

**相对原版的区别：**相较封闭式下载器，提供独立客户端和跨平台分发。

**边界与风险：**既可下载合法内容也可能被用于侵权；本身不提供盗版资源目录。

**来源：**[所采 README 固定版本](https://github.com/qbittorrent/qBittorrent/blob/2a76ea88dae5d3a47ce62ce9ff9c554ae2c43ec4/README.md)

### 40. 跨站漫画 / 动漫资源（非单一原版）

#### 202. [mihonapp/mihon](https://github.com/mihonapp/mihon)

**项目类型：**开源漫画阅读器 ｜ **接口星标：**26,042 ｜ **归档字段：**未标记归档

**项目定位与功能：**Android 阅读器支持本地图书、分类、阅读方向、书库更新与备份。

**具体能力与工作方式：**可阅读本地漫画，调整阅读方向与视图，按分类整理书库，定时更新并备份；还支持多种阅读进度跟踪服务。内容源、扩展和版权状态需单独检查。

**相对原版的区别：**统一整理多个漫画阅读需求，提供更细的阅读设置和离线使用方式。

**边界与风险：**来源内容和扩展的授权需单独核实，漫画不必然属于成人内容。

**来源：**[所采 README 固定版本](https://github.com/mihonapp/mihon/blob/0ea2a8a7f971fa198f2cc0d36213de57dedb4430/README.md)

#### 203. [KotatsuApp/Kotatsu](https://github.com/KotatsuApp/Kotatsu)

**项目类型：**历史多源漫画阅读器 ｜ **接口星标：**9,005 ｜ **归档字段：**已归档

**项目定位与功能：**提供在线漫画目录、搜索、收藏、历史及离线阅读等功能。

**具体能力与工作方式：**历史功能表列出在线目录、分类收藏、书签、无痕阅读、CBZ、本地下载、跟踪服务和密码保护。仓库已归档并声明结束支持，旧来源数量或可用性不应当成当前结果。

**相对原版的区别：**以统一界面整理大量来源，并支持平板和不同阅读布局。

**边界与风险：**仓库已归档，作者宣布停止支持；不同来源权利状态不一。

**来源：**[所采 README 固定版本](https://github.com/KotatsuApp/Kotatsu/blob/34f6e5232bf7f0bcdf8f3fbddb986697518e82a4/README.md)

#### 204. [aniyomiorg/aniyomi](https://github.com/aniyomiorg/aniyomi)

**项目类型：**历史漫画与动画客户端 ｜ **接口星标：**7,920 ｜ **归档字段：**已归档

**项目定位与功能：**基于 Mihon 生态，既提供漫画阅读也提供动画播放器、分类与进度追踪。

**具体能力与工作方式：**基于 Mihon 生态，既有可配置漫画阅读器，也有基于 mpv-android 的视频播放器、分类、进度追踪及备份。仓库已归档，动画和漫画来源不必然是成人或盗版内容。

**相对原版的区别：**把两类媒体放在一个界面管理，而不必分别使用阅读和播放 App。

**边界与风险：**仓库已归档；内容来源和版权状态取决于具体配置。

**来源：**[所采 README 固定版本](https://github.com/aniyomiorg/aniyomi/blob/97414446b8a95994c72dd33c41c971a89d4d25b8/README.md)

#### 205. [venera-app/venera](https://github.com/venera-app/venera)

**项目类型：**历史多源漫画阅读器 ｜ **接口星标：**11,606 ｜ **归档字段：**已归档

**项目定位与功能：**读取本地和网络漫画，支持自定义来源、收藏、下载和评论等。

**具体能力与工作方式：**支持本地漫画和网络来源，允许用 JavaScript 定义来源，并提供收藏、下载及来源支持时的评论。作者声明不再维护；功能是否可用由来源与后续版本决定。

**相对原版的区别：**用一套可配置界面整合不同站点与本地漫画。

**边界与风险：**作者宣布停止维护；外部来源未必获得授权，且不全是成人内容。

**来源：**[所采 README 固定版本](https://github.com/venera-app/venera/blob/a0eba914f4c2a84ac1bc925adec2baabe920b9be/README.md)

### 41. 游戏通用模组框架（非单一原版）

#### 206. [BepInEx/BepInEx](https://github.com/BepInEx/BepInEx)

**项目类型：**游戏插件加载框架 ｜ **接口星标：**9,179 ｜ **归档字段：**未标记归档

**项目定位与功能：**为 Unity Mono、IL2CPP 和部分 .NET 游戏提供插件和模组运行基础。

**具体能力与工作方式：**框架为兼容的 Unity Mono、IL2CPP 及部分 .NET 游戏提供模组加载基础；项目注明稳定发行版主要面向 Unity Mono。它本身不是破解工具，具体插件行为需单独判断。

**相对原版的区别：**允许社区为兼容游戏扩展界面、玩法或本地化，而不必重做游戏。

**边界与风险：**框架本身不等于破解游戏；各引擎平台支持程度和游戏条款不同。

**来源：**[所采 README 固定版本](https://github.com/BepInEx/BepInEx/blob/dbc82f05b8ea34833de5b6a723eb60dd8398e0b1/README.md)

### 42. Z-Library 电子书服务

#### 207. [heartleo/zlib](https://github.com/heartleo/zlib)

**项目类型：**电子书检索与下载工具 ｜ **接口星标：**5,517 ｜ **归档字段：**未标记归档

**项目定位与功能：**命令行客户端支持 Z-Library 搜索、书单、下载和发送到 Kindle 或微信读书。

**具体能力与工作方式：**命令行工具按语言、年份和格式搜索，查看书单及下载配额，并可将电子书发送到 Kindle 或微信读书。Z-Library 内作品是否获授权需逐本核查，不能把客户端当成授权证明。

**相对原版的区别：**将浏览、元数据整理和跨设备阅读组合到一个终端工作流。

**边界与风险：**影子图书馆中部分书籍可能未经权利人授权；下载配额和账号规则由站点控制。

**来源：**[所采 README 固定版本](https://github.com/heartleo/zlib/blob/3a865e936c8c9d430a60d0d20012eb2f6928ec43/README.md)

#### 208. [ZlibraryKO/zlibrary.koplugin](https://github.com/ZlibraryKO/zlibrary.koplugin)

**项目类型：**KOReader 阅读器插件 ｜ **接口星标：**937 ｜ **归档字段：**未标记归档

**项目定位与功能：**在 KOReader 内搜索电子书或论文、筛选语言并下载到阅读设备。

**具体能力与工作方式：**它把 Z-Library 搜索、语言和格式筛选、书单及下载接入 KOReader，可按作者或分类整理到设备。需要相关账户及阅读器，非官方接口可能随服务变化失效。

**相对原版的区别：**相较网页加手工传文件，可在电子阅读器内完成查找和阅读。

**边界与风险：**作者说明使用非官方接口，服务变动可能使功能失效；作品授权须单独确认。

**来源：**[所采 README 固定版本](https://github.com/ZlibraryKO/zlibrary.koplugin/blob/31c34e32c9d85d28541b758e6348da7ee461b85b/README.md)

### 43. Anna’s Archive 资源索引

#### 209. [warreth/OpenlibExtended](https://github.com/warreth/OpenlibExtended)

**项目类型：**跨平台电子书客户端 ｜ **接口星标：**644 ｜ **归档字段：**未标记归档

**项目定位与功能：**针对 Anna’s Archive 提供搜索、下载、内置 EPUB / PDF 阅读和书库管理。

**具体能力与工作方式：**项目以 Anna’s Archive 为主要数据源，提供按语言、格式和年份搜索、内置 EPUB/PDF 阅读器及跨平台书库；作者还声称支持多镜像容错。该容错和书籍授权均未实测。

**相对原版的区别：**提供桌面与移动端统一界面，方便整理来自影子图书馆的内容。

**边界与风险：**站点中部分内容可能未经授权；README 描述的镜像容错未经过本研究实测。

**来源：**[所采 README 固定版本](https://github.com/warreth/OpenlibExtended/blob/b13925b6a2e081c3a84bee40b1b67f91d5a3c0c9/README.md)

#### 210. [ScottBot10/calibre_annas_archive](https://github.com/ScottBot10/calibre_annas_archive)

**项目类型：**Calibre 检索插件 ｜ **接口星标：**269 ｜ **归档字段：**未标记归档

**项目定位与功能：**为 Calibre 电子书管理器增加 Anna’s Archive 搜索入口及筛选选项。

**具体能力与工作方式：**作为 Calibre 的商店检索插件，它把 Anna’s Archive 搜索选项接入既有书库界面，可按格式和语言筛选。索引站提供的资料并不自动附带合法下载与传播许可。

**相对原版的区别：**在原有书库软件内检索外部资源，而不必切换到网页。

**边界与风险：**索引可能包含未经授权作品；插件本身不授予下载或传播权。

**来源：**[所采 README 固定版本](https://github.com/ScottBot10/calibre_annas_archive/blob/dde0dc4ac929a30a539140958945da50e2e42bb6/README.md)

### 44. Library Genesis 资源索引

#### 211. [freereadorg/awesome-libgen](https://github.com/freereadorg/awesome-libgen)

**项目类型：**影子图书馆工具目录 ｜ **接口星标：**1,777 ｜ **归档字段：**未标记归档

**项目定位与功能：**汇总 LibGen 相关平台、数据库说明、API 和电子书工具。

**具体能力与工作方式：**清单汇集 Library Genesis 站点、数据库说明、API、论文工具、电子书元数据和部分 DRM 相关工具；它是研究资源生态的目录而非 LibGen 官方客户端。外链安全及作品权利未逐项核验。

**相对原版的区别：**作为资源生态地图，可观察图书与论文获取渠道和配套工具。

**边界与风险：**目录可能链接侵权资料或失效服务；项目自述规模未独立验证。

**来源：**[所采 README 固定版本](https://github.com/freereadorg/awesome-libgen/blob/d66da7e5974147e21ca774cfd189dfe0130a7d86/README.md)

### 45. Sci-Hub 学术论文服务

#### 212. [ethanwillis/zotero-scihub](https://github.com/ethanwillis/zotero-scihub)

**项目类型：**Zotero 论文附件插件 ｜ **接口星标：**4,216 ｜ **归档字段：**未标记归档

**项目定位与功能：**基于论文 DOI 从 Sci-Hub 获取 PDF 并附加到 Zotero 文献条目。

**具体能力与工作方式：**Zotero 插件针对有 DOI 的文献自动尝试获取 PDF，并跳过已有附件的条目；也提供对既有条目的手动更新。外部站点可能缺少论文或未经授权，不能保证覆盖或合法性。

**相对原版的区别：**把外部论文检索接入已有文献管理流程，减少手工整理步骤。

**边界与风险：**站点可能传播未获授权的论文；功能有效性及论文下载许可需分别核实。

**来源：**[所采 README 固定版本](https://github.com/ethanwillis/zotero-scihub/blob/f8a27f3477be2f1c55ad4e6362dc4668f72210b6/README.md)

#### 213. [zaytoun/scihub.py](https://github.com/zaytoun/scihub.py)

**项目类型：**论文检索与下载接口 ｜ **接口星标：**1,084 ｜ **归档字段：**未标记归档

**项目定位与功能：**提供命令行和 Python 接口，通过论文标识符检索或批量获取文献。

**具体能力与工作方式：**可作为 Python 库或命令行工具按论文标识符处理单篇或列表，并支持检索；作者特别提示验证码可能阻断查询与下载。论文权利与工具功能应分开判断。

**相对原版的区别：**适合观察批量学术资料整理需求，而不是单篇网页浏览。

**边界与风险：**README 指出验证码会阻断部分操作；下载和传播须考虑著作权。

**来源：**[所采 README 固定版本](https://github.com/zaytoun/scihub.py/blob/82532fc4fe9b405e1286f60676b776696f4bc844/README.md)

### 46. Zotero

#### 214. [ethanwillis/zotero-scihub](https://github.com/ethanwillis/zotero-scihub)

**项目类型：**论文附件插件 ｜ **接口星标：**4,216 ｜ **归档字段：**未标记归档

**项目定位与功能：**该插件扩展 Zotero，可为具有 DOI 的文献条目添加来自 Sci-Hub 的 PDF。

**具体能力与工作方式：**Zotero 插件针对有 DOI 的文献自动尝试获取 PDF，并跳过已有附件的条目；也提供对既有条目的手动更新。外部站点可能缺少论文或未经授权，不能保证覆盖或合法性。

**相对原版的区别：**把外部资源获取和本地文献管理合并在同一工作流。

**边界与风险：**不是 Zotero 官方功能；未经授权获取和传播论文可能侵权。

**来源：**[所采 README 固定版本](https://github.com/ethanwillis/zotero-scihub/blob/f8a27f3477be2f1c55ad4e6362dc4668f72210b6/README.md)

### 47. MovieBox 影视服务

#### 215. [mesamirh/MovieBox-Tui](https://github.com/mesamirh/MovieBox-Tui)

**项目类型：**终端影视聚合客户端 ｜ **接口星标：**2,985 ｜ **归档字段：**未标记归档

**项目定位与功能：**以终端界面搜索、播放和下载电影、剧集及直播，并支持字幕和本地播放器。

**具体能力与工作方式：**终端界面列出多来源影视检索、M3U 直播列表、字幕选择、mpv/VLC 等外部播放器及续播和下载管理。来源涉及哪些影片及其权利均未独立核实。

**相对原版的区别：**把不同来源、播放列表及下载操作合并到键盘驱动的界面。

**边界与风险：**具体影片来源和版权授权未核实，使用 Cookie 或外部来源亦有隐私风险。

**来源：**[所采 README 固定版本](https://github.com/mesamirh/MovieBox-Tui/blob/b93f4fc25f1beff202f46aa26c5f7900a4cac756/README.md)

#### 216. [walterwhite-69/Moviebox-API](https://github.com/walterwhite-69/Moviebox-API)

**项目类型：**历史第三方接口 ｜ **接口星标：**107 ｜ **归档字段：**已归档

**项目定位与功能：**封装 MovieBox 搜索、影片元数据、字幕和播放信息，并提供网页控制台。

**具体能力与工作方式：**历史 FastAPI 封装列出电影和剧集搜索、元数据、字幕以及播放信息，并带网页控制台。作者在 README 首部明确说站点阻止相关访问、项目不能正常工作；该功能只作历史描述。

**相对原版的区别：**便于开发者以统一接口研究该服务的目录和播放工作流。

**边界与风险：**仓库已归档，作者明确表示该服务已阻止相关访问、项目不能正常工作。

**来源：**[所采 README 固定版本](https://github.com/walterwhite-69/Moviebox-API/blob/d840d5d32f9e5c24cb13eacd318f946f84e4756b/readme.md)

#### 217. [faisaljs/Moviebox-API](https://github.com/faisaljs/Moviebox-API)

**项目类型：**第三方影视接口与前端 ｜ **接口星标：**17 ｜ **归档字段：**未标记归档

**项目定位与功能：**项目封装 MovieBox 的目录、搜索、字幕和播放接口，另提供自托管网页前端。

**具体能力与工作方式：**项目说明以 REST 接口封装影视目录、搜索、剧集元数据、字幕与播放信息，并提供浏览器前端和镜像切换。仓库规模较小，源站、版权、身份数据处理与实际稳定性均未独立验证。

**相对原版的区别：**提供不同于原站界面的开发和媒体管理入口。

**边界与风险：**小规模项目的安全与运行效果未验证；影视来源及其授权状态未核实。

**来源：**[所采 README 固定版本](https://github.com/faisaljs/Moviebox-API/blob/a8cb042b7373ed00bdec84b9c49e8e6a51655e17/README.md)

### 48. Amazon 购物

#### 218. [Cybrarist/Discount-Bandit](https://github.com/Cybrarist/Discount-Bandit)

**项目类型：**跨商店价格追踪器 ｜ **接口星标：**770 ｜ **归档字段：**未标记归档

**项目定位与功能：**对 Amazon、AliExpress 等商品按目标条件监测价格并发送提醒。

**具体能力与工作方式：**多用户价格追踪器提供自托管网页界面与达到条件时的通知；仓库描述列出 Amazon 和 AliExpress 等商店，源码中分别有对应适配文件。价格更新与数据采集效果未经过实测。

**相对原版的区别：**将多个店铺的价格观察集中到自托管界面，不必只依靠购物站内提醒。

**边界与风险：**具体地区和商品的数据获取未测试；价格、库存、通知和账户安全均需自行核验。

**来源：**[所采 README 固定版本](https://github.com/Cybrarist/Discount-Bandit/blob/7a58522f431ff22e772cbe76274bb8fe79590770/README.md) ｜ [同提交商店适配代码（Amazon.php）](https://github.com/Cybrarist/Discount-Bandit/blob/7a58522f431ff22e772cbe76274bb8fe79590770/app/Classes/Stores/Amazon.php)

### 49. Disney+

#### 219. [wayneclub/Subtitle-Downloader](https://github.com/wayneclub/Subtitle-Downloader)

**项目类型：**跨流媒体字幕工具 ｜ **接口星标：**431 ｜ **归档字段：**未标记归档

**项目定位与功能：**项目列出从 Disney+ 等服务整理字幕，并支持语言和格式选项。

**具体能力与工作方式：**Python 命令行项目列出多家流媒体、字幕语言选择和 SRT/ASS 格式；不同服务可能要求各自的账户或 Cookie。它只处理字幕而非获得影片播放权，历史说明不能保证现今接口仍有效。

**相对原版的区别：**将字幕从播放界面之外整理成文件，面向经授权的字幕学习与归档。

**边界与风险：**访问可能要求账号凭据；切勿向不可信工具交出密码或 Cookie，也应核实字幕复制许可。

**来源：**[所采 README 固定版本](https://github.com/wayneclub/Subtitle-Downloader/blob/00804b4e017c1c8f8adc7e914514d73e774816b9/README.md)

#### 220. [SensCritique/browser-extension](https://github.com/SensCritique/browser-extension)

**项目类型：**影视评分浏览器扩展 ｜ **接口星标：**52 ｜ **归档字段：**未标记归档

**项目定位与功能：**在 Disney+ 影片和剧集页面叠加 SensCritique 观众评分及评价入口。

**具体能力与工作方式：**扩展在流媒体影片页面叠加 SensCritique 观众评分，使用不同颜色区分评分区间，并链接到影评或搜索页；文档列出 Disney+、Netflix 和 Prime Video。它不提供视频、账号或会员权益。

**相对原版的区别：**为原平台首页和详情页添加外部口碑信息，帮助选片。

**边界与风险：**不是 Disney 官方扩展，也不提供订阅或视频；站点界面变化可能使旧版失效。

**来源：**[所采 README 固定版本](https://github.com/SensCritique/browser-extension/blob/0ba66064f59843dd92190b9f0acbe0125be564fa/README.md)

### 50. Amazon Prime Video

#### 221. [SensCritique/browser-extension](https://github.com/SensCritique/browser-extension)

**项目类型：**影视评分浏览器扩展 ｜ **接口星标：**52 ｜ **归档字段：**未标记归档

**项目定位与功能：**为 Prime Video 影片页面显示 SensCritique 的评分和评论链接。

**具体能力与工作方式：**扩展在流媒体影片页面叠加 SensCritique 观众评分，使用不同颜色区分评分区间，并链接到影评或搜索页；文档列出 Disney+、Netflix 和 Prime Video。它不提供视频、账号或会员权益。

**相对原版的区别：**增加站外评分作为选片参考，同时保留原服务的浏览界面。

**边界与风险：**不是 Amazon 官方扩展，也不会解锁会员内容；效果取决于站点布局。

**来源：**[所采 README 固定版本](https://github.com/SensCritique/browser-extension/blob/0ba66064f59843dd92190b9f0acbe0125be564fa/README.md)

### 51. Apple TV+

#### 222. [wayneclub/Subtitle-Downloader](https://github.com/wayneclub/Subtitle-Downloader)

**项目类型：**跨流媒体字幕工具 ｜ **接口星标：**431 ｜ **归档字段：**未标记归档

**项目定位与功能：**项目列出 Apple TV+ 的字幕采集、语言筛选和字幕格式选项。

**具体能力与工作方式：**Python 命令行项目列出多家流媒体、字幕语言选择和 SRT/ASS 格式；不同服务可能要求各自的账户或 Cookie。它只处理字幕而非获得影片播放权，历史说明不能保证现今接口仍有效。

**相对原版的区别：**用于整理已可访问内容的字幕，不提供 Apple TV+ 播放器或账号。

**边界与风险：**可能涉及 Cookie 和字幕版权；作者文档及接口较旧，未验证当前可用性。

**来源：**[所采 README 固定版本](https://github.com/wayneclub/Subtitle-Downloader/blob/00804b4e017c1c8f8adc7e914514d73e774816b9/README.md)

### 52. Deezer

#### 223. [mathismqn/godeez](https://github.com/mathismqn/godeez)

**项目类型：**第三方音乐下载工具 ｜ **接口星标：**39 ｜ **归档字段：**未标记归档

**项目定位与功能：**项目称可整理 Deezer 的歌曲、专辑和歌单，并写入封面与音乐元数据。

**具体能力与工作方式：**项目列出单曲、专辑、艺人和歌单下载，并可写入封面、标题及其他标签；文档称非付费账号的音质受限。账号信息、下载二进制和音乐版权都需要审慎评估。

**相对原版的区别：**提供命令行批量整理，而不是使用原官方 App 管理离线内容。

**边界与风险：**小规模项目未作安全实测；需要账号或 Cookie，高音质受订阅限制，复制须考虑授权。

**来源：**[所采 README 固定版本](https://github.com/mathismqn/godeez/blob/a1a9941545bc44f9b93a924b707d69360459cbb6/README.md)

### 53. Amazon Kindle

#### 224. [noDRM/DeDRM_tools](https://github.com/noDRM/DeDRM_tools)

**项目类型：**电子书 DRM 灰区插件 ｜ **接口星标：**10,523 ｜ **归档字段：**未标记归档

**项目定位与功能：**该分支提供 Calibre 插件，项目称处理部分 Amazon 电子书的 DRM。

**具体能力与工作方式：**项目由历史 DeDRM 集合派生，说明分别列出用于部分 Amazon、Adobe 等格式的 DeDRM 插件和针对 Kobo 的 Obok 插件，需与 Calibre 版本及电子书格式匹配。它不创造复制授权，技术保护措施的法律限制因地区而异。

**相对原版的区别：**研究用户在不同阅读器间迁移自有电子书的需求，不是 Kindle 官方软件。

**边界与风险：**格式与版本兼容性未验证；绕过技术保护措施即使针对已购内容也可能受当地法律限制。

**来源：**[所采 README 固定版本](https://github.com/noDRM/DeDRM_tools/blob/7379b453199ed1ba91bf3a4ce4875d5ed3c309a9/README.md)

#### 225. [apprenticeharper/DeDRM_tools](https://github.com/apprenticeharper/DeDRM_tools)

**项目类型：**历史电子书 DRM 灰区插件 ｜ **接口星标：**15,429 ｜ **归档字段：**未标记归档

**项目定位与功能：**原始 DeDRM 工具集合记载对部分 Amazon 电子书 DRM 的处理。

**具体能力与工作方式：**这是先前的 Calibre 电子书插件集合，维护者声明不再维护，并指向 noDRM 的后续分支。历史 README 区分 Amazon、早期 Adobe 格式和 Kobo 的处理，不能据此承诺任何新格式可用。

**相对原版的区别：**是后来 noDRM 分支的前身，展示电子书跨设备流转需求。

**边界与风险：**维护者已声明不再维护；不保证新版本 Kindle 或 KFX 可用，且存在法律和许可风险。

**来源：**[所采 README 固定版本](https://github.com/apprenticeharper/DeDRM_tools/blob/776f146ca00d11b24575f4fd6e8202df30a2b7ea/README.md)

#### 226. [kovidgoyal/calibre](https://github.com/kovidgoyal/calibre)

**项目类型：**独立电子书管理器 ｜ **接口星标：**26,655 ｜ **归档字段：**未标记归档

**项目定位与功能：**独立软件提供电子书阅读、转换、元数据管理和连接受支持阅读器的功能。

**具体能力与工作方式：**Calibre 可查看、转换、编辑和编目多种电子书格式，获取元数据并与支持的电子阅读器通信；提供 Windows、macOS 和 Linux 版本。它是独立书库管理器，DRM 插件属于另外的项目。

**相对原版的区别：**让用户在 Kindle 等阅读器之外管理自己的书库，而不是修改 Kindle App。

**边界与风险：**本项目本身不是无条件解除 DRM 的工具；设备和受保护格式兼容性需分别核查。

**来源：**[所采 README 固定版本](https://github.com/kovidgoyal/calibre/blob/83e6085760ee75aec9a790933238e8b81370510c/README.md)

### 54. Adobe Digital Editions

#### 227. [noDRM/DeDRM_tools](https://github.com/noDRM/DeDRM_tools)

**项目类型：**电子书 DRM 灰区插件 ｜ **接口星标：**10,523 ｜ **归档字段：**未标记归档

**项目定位与功能：**Calibre 的 DeDRM 插件文档列出对部分 Adobe Digital Editions DRM 的处理。

**具体能力与工作方式：**项目由历史 DeDRM 集合派生，说明分别列出用于部分 Amazon、Adobe 等格式的 DeDRM 插件和针对 Kobo 的 Obok 插件，需与 Calibre 版本及电子书格式匹配。它不创造复制授权，技术保护措施的法律限制因地区而异。

**相对原版的区别：**提供与原官方阅读工具不同的书库迁移工作流。

**边界与风险：**不能保证覆盖所有版本；破解或传播受保护作品可能违反许可及所在地法律。

**来源：**[所采 README 固定版本](https://github.com/noDRM/DeDRM_tools/blob/7379b453199ed1ba91bf3a4ce4875d5ed3c309a9/README.md)

#### 228. [apprenticeharper/DeDRM_tools](https://github.com/apprenticeharper/DeDRM_tools)

**项目类型：**历史电子书 DRM 灰区插件 ｜ **接口星标：**15,429 ｜ **归档字段：**未标记归档

**项目定位与功能：**历史工具文档描述处理早期 Adobe Digital Editions 电子书保护。

**具体能力与工作方式：**这是先前的 Calibre 电子书插件集合，维护者声明不再维护，并指向 noDRM 的后续分支。历史 README 区分 Amazon、早期 Adobe 格式和 Kobo 的处理，不能据此承诺任何新格式可用。

**相对原版的区别：**与 noDRM 的后续分支相比，它是停止维护的旧版本。

**边界与风险：**项目已自述不再维护，旧版 DRM 支持不能推及新版或证明合法授权。

**来源：**[所采 README 固定版本](https://github.com/apprenticeharper/DeDRM_tools/blob/776f146ca00d11b24575f4fd6e8202df30a2b7ea/README.md)

### 55. Kobo

#### 229. [noDRM/DeDRM_tools](https://github.com/noDRM/DeDRM_tools)

**项目类型：**电子书 DRM 灰区插件 ｜ **接口星标：**10,523 ｜ **归档字段：**未标记归档

**项目定位与功能：**工具集合中的 Obok 插件针对部分 Kobo 电子书 DRM。

**具体能力与工作方式：**项目由历史 DeDRM 集合派生，说明分别列出用于部分 Amazon、Adobe 等格式的 DeDRM 插件和针对 Kobo 的 Obok 插件，需与 Calibre 版本及电子书格式匹配。它不创造复制授权，技术保护措施的法律限制因地区而异。

**相对原版的区别：**给 Calibre 用户提供不同于官方 Kobo 软件的图书整理路径。

**边界与风险：**具体书籍和版本能否处理未经测试，技术保护措施及复制受法律和协议约束。

**来源：**[所采 README 固定版本](https://github.com/noDRM/DeDRM_tools/blob/7379b453199ed1ba91bf3a4ce4875d5ed3c309a9/README.md)

#### 230. [apprenticeharper/DeDRM_tools](https://github.com/apprenticeharper/DeDRM_tools)

**项目类型：**历史电子书 DRM 灰区插件 ｜ **接口星标：**15,429 ｜ **归档字段：**未标记归档

**项目定位与功能：**历史集合的 Obok 插件说明列出 Kobo 电子书保护处理。

**具体能力与工作方式：**这是先前的 Calibre 电子书插件集合，维护者声明不再维护，并指向 noDRM 的后续分支。历史 README 区分 Amazon、早期 Adobe 格式和 Kobo 的处理，不能据此承诺任何新格式可用。

**相对原版的区别：**可与其后续 noDRM 分支比较维护状态和格式兼容性。

**边界与风险：**维护者已停止维护；不保证当前 Kobo 图书或应用兼容，须考虑权利限制。

**来源：**[所采 README 固定版本](https://github.com/apprenticeharper/DeDRM_tools/blob/776f146ca00d11b24575f4fd6e8202df30a2b7ea/README.md)

### 56. Calibre

#### 231. [noDRM/DeDRM_tools](https://github.com/noDRM/DeDRM_tools)

**项目类型：**Calibre 第三方插件集合 ｜ **接口星标：**10,523 ｜ **归档字段：**未标记归档

**项目定位与功能：**提供 DeDRM 与 Obok 两类插件，分别针对项目列出的部分电子书 DRM。

**具体能力与工作方式：**项目由历史 DeDRM 集合派生，说明分别列出用于部分 Amazon、Adobe 等格式的 DeDRM 插件和针对 Kobo 的 Obok 插件，需与 Calibre 版本及电子书格式匹配。它不创造复制授权，技术保护措施的法律限制因地区而异。

**相对原版的区别：**直接扩展 Calibre 书库流程，而不是更改电子书平台的官方 App。

**边界与风险：**用户需有相应权利；项目功能及绕过保护的法律后果须独立判断。

**来源：**[所采 README 固定版本](https://github.com/noDRM/DeDRM_tools/blob/7379b453199ed1ba91bf3a4ce4875d5ed3c309a9/README.md)

#### 232. [apprenticeharper/DeDRM_tools](https://github.com/apprenticeharper/DeDRM_tools)

**项目类型：**历史 Calibre 第三方插件 ｜ **接口星标：**15,429 ｜ **归档字段：**未标记归档

**项目定位与功能：**Calibre 电子书插件历史集合，列出 Amazon、Adobe 和 Kobo 等部分受保护格式。

**具体能力与工作方式：**这是先前的 Calibre 电子书插件集合，维护者声明不再维护，并指向 noDRM 的后续分支。历史 README 区分 Amazon、早期 Adobe 格式和 Kobo 的处理，不能据此承诺任何新格式可用。

**相对原版的区别：**是后续 noDRM 分支的历史依据，可观察插件生态延续。

**边界与风险：**维护者声明不再维护；历史版本不代表现行格式可用。

**来源：**[所采 README 固定版本](https://github.com/apprenticeharper/DeDRM_tools/blob/776f146ca00d11b24575f4fd6e8202df30a2b7ea/README.md)

### 57. GTA V

#### 233. [citizenfx/fivem](https://github.com/citizenfx/fivem)

**项目类型：**游戏修改与社区服务器框架 ｜ **接口星标：**4,354 ｜ **归档字段：**未标记归档

**项目定位与功能：**FiveM 为 GTA V PC Legacy 提供单人及多人修改框架和社区服务器组件。

**具体能力与工作方式：**仓库区分用于 GTA V 的 FiveM、用于《荒野大镖客 2》的 RedM 和共享的 FXServer；创作者可用脚本制作社区模式。项目许可与 Rockstar 创作者平台协议有关，不应简单描述为无关联的官方替代品。

**相对原版的区别：**允许社区创建游戏模式、脚本和大型服务器，与原版单一玩法不同。

**边界与风险：**项目受 Rockstar 创作者平台许可约束；不是免费获取 GTA V 的渠道，服务规则需核对。

**来源：**[所采 README 固定版本](https://github.com/citizenfx/fivem/blob/852875d7871f8d6c3c71efce8ea6759214e3fda1/README.md)

### 58. 荒野大镖客 2

#### 234. [citizenfx/fivem](https://github.com/citizenfx/fivem)

**项目类型：**游戏修改与社区服务器框架 ｜ **接口星标：**4,354 ｜ **归档字段：**未标记归档

**项目定位与功能：**同一 Cfx 仓库的 RedM 面向《荒野大镖客 2》PC 版，提供社区服务器及修改框架。

**具体能力与工作方式：**仓库区分用于 GTA V 的 FiveM、用于《荒野大镖客 2》的 RedM 和共享的 FXServer；创作者可用脚本制作社区模式。项目许可与 Rockstar 创作者平台协议有关，不应简单描述为无关联的官方替代品。

**相对原版的区别：**支持创作者构建自定义内容和多人玩法，而不只是原版在线模式。

**边界与风险：**许可和账号规则需核对；同一仓库包含多个产品，RedM 不等于 FiveM 本身。

**来源：**[所采 README 固定版本](https://github.com/citizenfx/fivem/blob/852875d7871f8d6c3c71efce8ea6759214e3fda1/README.md)

### 59. 过山车大亨 2

#### 235. [OpenRCT2/OpenRCT2](https://github.com/OpenRCT2/OpenRCT2)

**项目类型：**开放源码游戏引擎重实现 ｜ **接口星标：**16,671 ｜ **归档字段：**未标记归档

**项目定位与功能：**重实现《过山车大亨 2》，支持经营、场景与沙盒模式，并增加编辑和联机能力。

**具体能力与工作方式：**在原作游乐园经营的场景与沙盒玩法上，项目列出改进界面、编辑工具、现代平台及合作多人；需要原版 RCT2 数据文件。引擎源代码开放不代表美术、音乐等原版素材授权随之改变。

**相对原版的区别：**为经典游戏提供现代平台、更多编辑工具和合作多人游戏。

**边界与风险：**运行仍需要原版游戏文件；开源引擎不等于游戏素材免费授权。

**来源：**[所采 README 固定版本](https://github.com/OpenRCT2/OpenRCT2/blob/601502388b481a351314774ed726cef68e34b78f/readme.md)

### 60. 上古卷轴 3：晨风

#### 236. [OpenMW/openmw](https://github.com/OpenMW/openmw)

**项目类型：**开放源码游戏引擎重实现 ｜ **接口星标：**6,828 ｜ **归档字段：**未标记归档

**项目定位与功能：**重新实现《晨风》游戏引擎，并提供独立的 Construction Set 替代工具。

**具体能力与工作方式：**除游戏引擎外还提供 OpenMW-CS 编辑器；文档称可游玩原作及资料片主线，但部分支线和旧模组仍有兼容问题。需要拥有原作内容，项目主要开发仓库位于 GitLab。

**相对原版的区别：**为原有游戏内容提供现代平台支持和模组开发环境。

**边界与风险：**需要拥有原游戏；旧模组与引擎兼容性不一，GitHub 仓库为镜像。

**来源：**[所采 README 固定版本](https://github.com/OpenMW/openmw/blob/383d8a9ae3ada0558cc46d924500038ebc31517a/README.md)

### 61. PlayStation 2

#### 237. [PCSX2/pcsx2](https://github.com/PCSX2/pcsx2)

**项目类型：**PlayStation 2 模拟器 ｜ **接口星标：**16,248 ｜ **归档字段：**未标记归档

**项目定位与功能：**开源程序在 Windows、Linux 和 macOS 模拟 PlayStation 2 硬件运行兼容游戏。

**具体能力与工作方式：**通过 CPU 解释、重编译等技术模拟 PS2，并提供不同平台构建；作者要求从合法拥有的 PS2 获取 BIOS。模拟器与实际游戏、固件及其分发权是不同事项。

**相对原版的区别：**将原主机软件运行环境移至电脑，便于跨设备研究与保存。

**边界与风险：**作者要求使用合法持有主机的 BIOS；不同游戏兼容性及游戏文件权利需分别核验。

**来源：**[所采 README 固定版本](https://github.com/PCSX2/pcsx2/blob/8173f53eccd41abf89b64aa7302441d3c71ab57f/README.md)

### 62. PlayStation 3

#### 238. [RPCS3/rpcs3](https://github.com/RPCS3/rpcs3)

**项目类型：**PlayStation 3 模拟器 ｜ **接口星标：**20,597 ｜ **归档字段：**未标记归档

**项目定位与功能：**使用 C++ 编写的 PS3 模拟器和调试器，支持 Windows、Linux、macOS 与 FreeBSD。

**具体能力与工作方式：**这是跨平台 PS3 模拟器兼调试器，项目提供游戏兼容性资料与构建说明。不同游戏的运行状态和性能依赖版本与硬件，开源模拟器不自动授予游戏或固件使用权。

**相对原版的区别：**使部分主机软件能够在其他硬件上运行，并提供社区兼容性资料。

**边界与风险：**模拟器不提供合法游戏文件；硬件需求及每款游戏的兼容性不同。

**来源：**[所采 README 固定版本](https://github.com/RPCS3/rpcs3/blob/b42e424bfda29b12c35a9f7f704d5a4edb304e01/README.md)

## 六、社会调查的观察与可检验假设

以下仅是基于所选公开项目的研究线索，不是对用户动机的实证结论或总体占比。

- **可携带性假设：**数据导出、跨平台客户端与自托管相册可能对应迁移或保留记录的需求。应比较原平台是否提供官方导出、替代工具是否完整，以及沟通双方是否同意。
- **平台控制假设：**广告、推荐、主题与自动跳过片段等项目可用于讨论用户自主控制；样本不是随机抽样，不能将仓库数量当作偏好强弱或人群比例。
- **兼容性假设：**旧设备系统补丁、电视客户端、Linux 包装器和模拟器可能与设备寿命或平台兼容有关。应区分运行软件的权利与运行其中素材、固件、账号的权利。
- **价格、地区和版权：**激活、地区限制及影子图书馆等项目体现多种可能的使用情境；没有访谈数据，不能断言收费、地域或任何单一原因是使用动机。
- **信任与隐私：**同一类工具可能减少跟踪，也可能要求代理证书、Cookie、消息访问或远程脚本。安全应独立核验发布者、权限、构建来源及事件公告。
- **成人与版权分开判断：**成人内容并不自动意味着盗版；非成人内容也可能侵权。研究内容、站点、客户端与具体作品的授权应分别判断，避免把中性技术贴上统一标签。

## 七、建议的匿名访谈问题

1. 你在哪些情境中使用原版以外的客户端、插件、导出器或替代软件？可多选，也可不回答。
2. 在界面、广告、数据导出、设备兼容、价格与地区可用性等方面，哪些因素影响你的选择？是否有其他原因？
3. 安装前会检查开发者、源码、签名、权限、更新状态、隐私政策或其他证据吗？哪些信息最难判断？
4. 是否遇到过账号限制、版本失效、资料泄漏、欺诈下载或授权不明？不收集账号密码或私人内容。
5. 对于防撤回、隐藏已读、媒体保存和共享，你如何看待对方的知情、同意和隐私？
6. 对价格、可访问性或版权存在争议的内容，你如何区分使用工具、访问内容与传播内容的责任？

**伦理建议：**采用知情同意、允许跳题、最小化收集和明确保存期限；涉及成人内容时仅在合法条件下面向合适年龄受访者，不收集可识别浏览记录或账号凭据。

**证据复查：**各项目的“所采 README”均为提交固定链接；历史功能和额外证据另列。仓库可能删除或改为私有，无法访问时应标记为不可验证，不应将历史状态视为现状。
