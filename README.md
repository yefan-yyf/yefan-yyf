# 你好，我是 yefan-yyf 👋

把业务里重复、繁琐的流程，做成可以自己部署、自己掌控数据的工具。

## 正在做

### [油墩子千川助手玄学版](https://github.com/yefan-yyf/youdunzi-qianchuan-workbench)

> 玄学小参考 + AI 助手 + 千川投放工作台：一个仓库，本地部署，数据留在自己手里。

把六爻、奇门与 AI 诊断，和抖音千川多账户投放看板放进同一个可自部署的网页工作台。后端使用 Python 标准库，前端为原生 JS/CSS，无构建步骤；写操作默认关闭，配置、Key 与业务数据留在本机。

- **玄学小参考（六爻 / 奇门）**：本地排盘与专业层，奇门支持拆补、置闰、茅山三法定局；六爻与奇门由 AI 按盘面与规则要点直断解读，初读通过校验后可继续追问；六爻卦象与三枚铜钱保留同屏，记录行内展开可回看并导出复盘长图 PNG；排盘本身不联网，AI 默认关闭
- **AI 助手**：计划诊断、账户诊断、六爻、奇门四个模块；支持自有 Key 保存在本机、按模块开启与手动触发；初读校验、追问、记录检索与复盘长图导出，失败不伪装成 AI 结果，不自动执行投放
- **投放工作台**：多账户整体看板、推商品与计划抽屉、直播与直播大屏、素材与调控、批量操作、飞书机器人与通知；写操作需要确认与回读
- **开源与脱敏**：截图与演示数据均为虚构，仓库不含真实密码、API Key、Token、Cookie 或真实账户 / 计划 / 达人数据；保留品牌与桌宠，MIT 许可；上线前仍请按 README 自查自己的配置与导出文件
- **了解与获取**：[项目 README](https://github.com/yefan-yyf/youdunzi-qianchuan-workbench#features) · [六爻与奇门](https://github.com/yefan-yyf/youdunzi-qianchuan-workbench#feature-a) · [AI 助手](https://github.com/yefan-yyf/youdunzi-qianchuan-workbench#feature-b) · [快速开始](https://github.com/yefan-yyf/youdunzi-qianchuan-workbench#quickstart)

![油墩子千川助手玄学版 · 千川投放工作台（演示数据）](https://raw.githubusercontent.com/yefan-yyf/youdunzi-qianchuan-workbench/main/docs/images/dashboard.png)

![油墩子千川助手玄学版 · 六爻与 AI 解读（演示数据）](https://raw.githubusercontent.com/yefan-yyf/youdunzi-qianchuan-workbench/main/docs/images/liuyao.png)

### [油墩子求职工作台](https://github.com/yefan-yyf/youdunzi-jobkit)

本地优先的 AI 辅助求职工作台：把岗位库、证据对照、定制简历、投递跟进，以及传统文化趣味参考的「玄学小参考」放进一个只看你本机数据的网页。纯 Python 标准库 + 原生 JS/CSS，无构建步骤，克隆即可运行。

- **玄学小参考**：六爻、八字、紫微、奇门，自带本地排盘与脱敏分享；AI 解读默认关闭，只有手动点击才会调用
- **AI 助手**：岗位评估、证据评分、定制简历、开场白、面试准备、AI 初筛与白话解读；发送前最小化上下文、白名单校验、失败回退本地模板
- **本地数据自己掌握**：岗位、在线简历、跟进记录、事实账本都留在本机；AI 接口与 Key 由你自己的本地配置接入，仓库不内置任何密钥或额度
- **了解与获取**：[项目 README](https://github.com/yefan-yyf/youdunzi-jobkit#quickstart) · [功能全景](https://github.com/yefan-yyf/youdunzi-jobkit#oracle) · [AI 助手](https://github.com/yefan-yyf/youdunzi-jobkit#ai)

![油墩子求职工作台](https://raw.githubusercontent.com/yefan-yyf/youdunzi-jobkit/main/docs/screenshots/01-oracle-liuyao.png)

## 反馈与交流

有想法、bug 或使用问题，欢迎到 [油墩子千川助手玄学版 Issues](https://github.com/yefan-yyf/youdunzi-qianchuan-workbench/issues) 或 [油墩子求职工作台 Issues](https://github.com/yefan-yyf/youdunzi-jobkit/issues) 提 Issue。也欢迎 Star 支持持续更新。
