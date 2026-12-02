# 日规 · Rigui

<a name="日规-rigui"></a>

[English](README.en.md)

日规把一句“明天下午三点开会”变成可以核对、修改再保存的日程。也可以直接在日历上安排时间，查找冲突，把每周目标排进空档。先用一条虚构的日程试试它如何保存和查找记录。

## 快速开始

准备 Git、Node.js 22.22.2 或更新的 22.x 版本，以及 npm。手动建日程无需账号或模型密钥。

```sh
git clone https://github.com/Justin-Ju-0413/rigui.git
cd rigui
npm ci
npm run build
npm run preview -- --host 127.0.0.1
```

1. 打开终端显示的本机网址。首页是“对话”，点导航里的“日程”打开月视图，再点今天的日期。
2. 点日视图右上角的 **+**（“新建”），把标题填为 **整理本周笔记**。核对日期和起止时间，点“保存”。
3. 打开“列表”，在“今天”里找到 **整理本周笔记**。刷新页面，记录仍在。这个过程在浏览器本地完成。[手动创建的浏览器测试](e2e/views.spec.ts)

<a name="screenshots--演示"></a>

![日规移动端月视图示意，日期格下方是日程、目标、列表和设置导航](docs/screenshots/month.png)

*仓库早期版本的月视图截图，点日期可进入日视图。当前版本的导航还提供“对话”入口。* [列表截图](docs/screenshots/list.png)

## 用一句话创建日程

在“设置”填写 OpenAI 兼容服务的 API 地址、Key 和模型名，保存后回到“对话”。可以使用支持浏览器跨域请求的云端服务，也可以使用自己运行的兼容模型端点。

输入 **明天下午三点到四点整理本周笔记**。若模型返回创建动作，预览卡会列出标题和时间。检查“明天”是否是你希望的日期，必要时修改，再点“确认创建”。取消卡片会保留对话，日历里不会新增这条事件。没有配置模型时，聊天会提示先到设置页配置，仍可以按上面的步骤手动创建。[对话实现](src/ai/chat.ts) · [模拟模型的创建测试](e2e/chat.spec.ts)

## 安排与复盘

| 想做的事 | 使用入口 |
| --- | --- |
| 检查日程和冲突 | 在月、周、日或列表视图查看事件。在日视图编辑时间、重复规则和提醒，重叠时表单会提示冲突。 |
| 给每周目标留出时间 | 在“目标”里设置任务、每周次数与时长。选择“排期一周”，检查建议时段后确认，任务会出现在日历里。[排期实现](src/planner/schedule.ts) |
| 回顾本周 | “日程”月视图的“本周简报”用本地记录统计完成率和时间分布。可另选“AI 分析”，让配置的模型解读统计。[周报实现](src/ai/weeklyReport.ts) |
| 备份或带走事件 | 在“设置”导出事件 JSON，用同一格式导入另一份日规。ICS 可导出本月或全部事件，供其他日历读取。JSON 备份的范围是事件，目标、设置和聊天记录单独保存在本机。[导入导出实现](src/pages/SettingsView.tsx) |

<a name="limitations--限制"></a>

## 数据和提醒

日程、目标、对话和已保存的模型设置（包括 API Key）存在当前浏览器或 Electron 用户配置的 IndexedDB 中。发送 AI 对话时，浏览器会向选定服务的 `/chat/completions` 发送带密钥的请求。模型接收输入、当前时间和时区，以及最多 20 条近期上下文消息。查询日程或目标所得的名称、时间、地点等也可能进入后续对话。AI 周报会发送统计资料。Electron 通过主进程向同一服务发出请求。[请求实现](src/llm/client.ts) · [模型配置](src/hooks/useLLMSettings.ts) · [安全说明](SECURITY.md)

浏览器通知需要授权，并依靠打开的页面约每 30 秒检查一次。每周简报通知可以在“设置”里调整。桌面端最小化时可发系统通知，彻底退出后提醒停止。页面关闭后，Service Worker 可以处理已显示通知的点击。[提醒调度](src/notify/foreground.ts)

## 桌面应用（Electron）

`npm run dev:app` 启动 Vite 和 Electron 窗口。`npm run build:app` 打包当前平台，产物在 `release/`。仓库配置了 macOS DMG、Windows NSIS 和 Linux AppImage，也提供 `npx electron-builder --win` 和 `--linux` 目标。桌面版的 ICS 和 JSON 导出使用系统保存对话框。本地 macOS 包默认未签名，公开分发需另行签名及公证。[打包配置](package.json) · [已发布版本](https://github.com/Justin-Ju-0413/rigui/releases)

<a name="技术栈"></a>
<a name="开发"></a>
<a name="verification--验证"></a>

## 开发与验证

浏览器版使用 React、TypeScript、Vite、Tailwind CSS、Dexie 和 PWA Service Worker。开发时运行 `npm run dev` 可热更新。若开发模式下首次打开列表看不到刚保存的事件，可用“快速开始”的生产预览在同一份构建中复核保存与刷新。仓库提供以下检查。

```sh
npm run lint
npm test
npm run build
npx playwright install chromium
npm run test:e2e
```

端到端测试用模拟模型回复检查预览、确认和保存，另测未配置与请求失败的情况。模型对真实语言的理解需单独评估。改动布局或动画时可用 `npm run perf` 检查帧率和长任务。GitHub CI 在 Ubuntu 上运行安装、lint、单元测试及生产构建。[端到端测试](e2e) · [CI 工作流](.github/workflows/ci.yml)

<a name="current-status--当前状态"></a>
<a name="roadmap--路线图"></a>
<a name="license"></a>

## 维护与许可

当前维护重点是时间解析、排期正确性、通知、备份恢复和跨平台发布。可从更新记录核对哪些变动已发布，进一步的操作见使用指南。[更新记录](CHANGELOG.md) · [使用指南](docs/usage.md) · [MIT 许可证](LICENSE)
