# 免费福利卡片雷达

每天复查核实的免费福利卡片：AI 助手升级与免费模型额度。

- **在线版**：https://muse.ai/s/mian-fei-e-du-lei-da-gong-kai-ban-lxc742xcj1x0rxr/OCy5RH1rivBeAcsfAmPC_c5w5sFFltRdSFoPVhuQv7Y
- **数据**：[`cards.json`](cards.json) —— 每张卡 12 个固定字段（名称、类别、内容、实际价值、适用地区、起止时间、领取步骤、官方链接、来源、最后验证时间、风险提示、类型），最后验证时间 **2026-12-06 08:50 CST**。
- **本页**：[`index.html`](index.html) —— 静态页面，直接读 `cards.json` 渲染两张卡，不依赖外部 CDN，手机也能看。

建卡方法来源：锦鲤同学 @loi_jinli《MUSE新手进阶，搭建全自动工作流》——
https://x.com/loi_jinli/status/2120499400586014862

## 卡片一览（2026-12-06 核实）

### 卡 1 — Muse / Meta AI：主动记忆与主动专注全量升级

- **类型**：长期免费（平台能力升级，不是额度券）
- **开始**：2026-11-06（Meta Superintelligence Labs 发布），无结束日
- **内容**：全量用户获得两项能力——主动记忆（长对话里记住关键背景、该调取时调取）与主动专注（任务遇到意外时自我纠错、换路推进）。不需要设置，打开就能用。
- **官方口径**：关键信息遗忘率降低 **2.4 倍**；自我纠错和完成日常任务的能力提升 **67%**；Active Memory 评估 90%（上一代 76%）；Personal Superintelligence Index 47%（上一代 38%）。以上为 Meta 自家评测数据，实际体感因任务而异。
- **官方链接**：https://x.com/finkd/status/2118767522782626104（Mark Zuckerberg @finkd 原帖，2026-11-06）

### 卡 2 — 免费模型分流三件套：OpenRouter 免费层 + Pi + FreeToken-Bots

- **类型**：长期免费（带每日上限）
- **OpenRouter 免费层**：`:free` 结尾的零价模型，当前 **12 个 API 条目**（11 个独立模型 + 1 个 latest 别名）。使用量前三：Nemotron 3 Ultra、ERNIE-5.5-Flash-Preview、Nemotron 3.5 Super VL。
- **限额**（官网 FAQ 核实）：**20 次/分钟、每天 50 次**；累计充值满 **$10** 后每天 **1,000 次**。失败的请求也计入日上限。想提额要充 $10，这是提额门槛，不是免费。
- **Pi**：子任务执行层，最新版 **1.8.0**（2026-12-03 发布）。
- **FreeToken-Bots**：**v1.1**，每天 08:00 扫描一次 OpenRouter 免费名单，只在有变化时提醒。
- **官方链接**：https://openrouter.ai/collections/free-models

## 待确认（3 项，不猜）

1. 卡 1：你所在地区能否直接登录使用 Muse / Meta AI（原文只说「全量可用」，未列国家/地区清单）。
2. 卡 1：升级是否分批到达所有账号（推送进行中，未公布分地区时间表）。
3. 卡 2：OpenRouter 在你所在地区的注册、充值支付方式与网络连通性。

## 怎么用

1. **看卡**：直接打开 `index.html`（推荐用 GitHub Pages 或本地静态服务器；直接双击用 `file://` 打开时，浏览器可能因安全限制读不到 `cards.json`，这时用 `python3 -m http.server` 在仓库目录起一个服务再访问）。
2. **核对**：领之前一定先点回卡里的官方链接，按官网现行规则再核对一次——免费名单、限额、版本号随时会变。
3. **密钥安全**：API Key 只放进安全存储，绝不写进配置文件、绝不贴到聊天里。

## 免责说明

- 优惠随时会变，**以官方页面为准**，本站内容仅供参考。
- 免费不等于无限：额度有每日上限，名单里的模型随时可能下架或改价；不要相信「无限免费 / 永动机」的说法。
- 本仓库不提供任何账号、密钥、邀请码或代领服务。

## 发布到 GitHub（供维护者）

本仓库只打包，不含远端。推送时（需自行登录 GitHub）：

```bash
git init
git add .
git commit -m "免费福利卡片雷达：两张卡，核实至 2026-12-06"
git branch -M main
git remote add origin https://github.com/jzzy99/free-credits-radar.git
git push -u origin main
```

推送后在仓库 Settings → Pages 里开启 GitHub Pages（Source 选 Deploy from a branch，分支 main），`index.html` 即为在线版。

## License

MIT License，版权人 Carlos。见 [LICENSE](LICENSE)。
