# SSL Expiry · SSL 证书到期

[Metrix.Bar](https://metrix.bar/) 菜单栏 SSL 证书到期看板：盯着你的证书，别让它悄悄过期。最多监控 8 个域名，菜单栏显示最快到期天数，面板列到期日、剩余天数和颁发者。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="previews/preview-dark.png">
  <img alt="SSL 证书到期面板预览" src="previews/preview-light.png" width="424">
</picture>

## 功能

- 菜单栏在全部证书剩余超过 30 天时显示 `SSL ✓`；最快到期的进入 30 天内改显剩余天数（如 `SSL 12d`）；7 天内托盘标红提醒。
- 面板按紧急程度（剩余天数从少到多）列出域名：状态点（绿=30 天以上、黄=30 天内、红=7 天内或检测失败）、到期日、颁发者、TLS 版本，右侧大字显示剩余天数，已过期显示「已过期」。
- 检测间隔可选：面板里选手动、6 小时、12 小时、每天或每周（默认每天）；点面板右上角「刷新」或托盘菜单「立即检测」可马上测。

## 安装

收录后从 [Awesome.Metrix.Bar](https://awesome.metrix.bar/) 安装，或下载本仓库的 `ssl-expiry.bar`（[Releases](https://github.com/qazxue1051289/ssl-expiry-bar/releases)）双击用 Metrix.Bar 打开。无需账号和 Key。

## 设置

- **添加域名**：面板点「+ 添加域名」，填域名即可，如 `example.com` 或 `blog.example.com`；粘贴完整网址（如 `https://example.com/page`）也会自动取域名。最多 **8 个**域名，重复域名会被拒绝。
- **删除域名**：每行右侧点「删除」。
- **示例数据**：自带 4 个示例域名（example.com、github.com、baidu.com、wikipedia.org），行尾标有「示例」，删掉换成自己的即可。旧版本已存的示例域名不会被强制替换，升级后仍在列表里，删掉即可。
- **数据存储**：域名列表和最近一次检测结果只存在本机看板存储（localStorage）里，不上传到任何服务器。

## 数据源与权限

- **数据源**：检测经免费公开的 SSL 检测 API（[sslcheck.nakayumc.com](https://sslcheck.nakayumc.com/en/api) `GET /api/v1/check?host=…`）发起，由检测节点连接域名的 443 端口读取服务器实际出示的证书，返回到期日、剩余天数、颁发者和 TLS 版本。不用 Key、不用账号；你要检测的域名会随请求发给该 API。
- **权限**：`.bar` 只声明一个网络权限 `https://sslcheck.nakayumc.com`，检测请求只发往这个域名；除此之外不访问文件、不读系统信息。

## 刷新与菜单栏规则

- 自动刷新：间隔可选手动 / 6 小时 / 12 小时 / 每天 / 每周（默认**每天**，存本机），并行检测；选手动则只在点「刷新」/「立即检测」时测。面板标题旁显示最近一次更新时间。
- 菜单栏：全部证书剩余 > 30 天显示 `SSL ✓`；最快到期的 ≤ 30 天显示 `SSL 剩余天数d`（如 `SSL 12d`）；任一证书 ≤ 7 天到期时托盘标红提醒。还没检测出结果时显示「SSL 到期」，悬停提示写明最快到期天数和检测失败个数。
- 托盘菜单：「立即检测」+ 当前域名总数。

## 注意事项

- 检测读的是检测节点访问 443 端口拿到的证书；走 CDN 的站点看到的是边缘证书，不是源站证书。源站证书单独续期的话，这里看不到。
- 只查 443 端口的标准 TLS 证书；非标准端口或内网证书查不了。
- 公开 API 有免费额度限制（每 IP 20 次/分钟、500 次/天）；8 个域名默认每天一次，远在额度内（最短间隔 6 小时也足够）。

## 许可

MIT

---

**v1.0.7**：添加/保存按钮加大带文字，取消改按钮样式，行内编辑/删除触区加大；图标改 48 全幅纯色，任务栏/窗口图标正常显示。

**v1.0.6**：窗口模式声明补齐（置顶/关闭按钮）。

**v1.0.5**：示例域名换通用域名（example.com、github.com、baidu.com、wikipedia.org）；检测改走免费公开 SSL 检测 API（sslcheck.nakayumc.com），权限域名同步更换；旧版本已存示例不强制迁移。

**v1.0.4**：检测间隔可选（手动/6 小时/12 小时/每天/每周，默认每天）；新图标（teal 底白锁）；面板标题旁显示图标，「刷新」按钮加大。

**v1.0.3**：每行可「编辑」改域名，删除需确认；并行检测；检测失败保留上次剩余天数并标注；面板改 solid 材质。

## English

A [Metrix.Bar](https://metrix.bar/) menu-bar dashboard that watches your SSL certificates so none of them lapses unnoticed. Monitor up to 8 domains, with the soonest expiry always visible in the menu bar.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="previews/preview-dark.png">
  <img alt="SSL Expiry panel preview" src="previews/preview-light.png" width="424">
</picture>

### Features

- Menu bar shows `SSL ✓` while every certificate has more than 30 days left; once the soonest expiry is within 30 days it switches to the days left (e.g. `SSL 12d`), and within 7 days it raises a tray warning.
- Panel lists domains sorted by urgency (fewest days first): status dot (green = over 30 days, amber = within 30, red = within 7 or check failed), expiry date, issuer and TLS version, with days left in large type (已过期 once expired).
- Selectable check interval (manual / 6 hours / 12 hours / daily / weekly, default daily); tap 刷新 in the panel or 立即检测 in the tray menu to check now.

### Install

Install from [Awesome.Metrix.Bar](https://awesome.metrix.bar/) once listed, or download `ssl-expiry.bar` from this repository's [Releases](https://github.com/qazxue1051289/ssl-expiry-bar/releases) and open it with Metrix.Bar. No key, no account.

### Setup

- **Add a domain**: tap "+ 添加域名" in the panel and enter a domain like `example.com` or `blog.example.com`; pasting a full URL (e.g. `https://example.com/page`) works too, the host is extracted. Up to **8 domains**; duplicates are rejected.
- **Remove a domain**: tap 删除 on its row.
- **Sample data**: ships with four example domains (example.com, github.com, baidu.com, wikipedia.org) marked 示例 — delete them and add your own. Sample domains stored by older versions are not force-replaced on upgrade; delete them yourself.
- **Storage**: your domain list and the latest results live only in the dashboard's local storage, never uploaded.

### Data source & permissions

- **Data source**: checks run through a free public SSL-check API ([sslcheck.nakayumc.com](https://sslcheck.nakayumc.com/en/api), `GET /api/v1/check?host=…`); a checker node connects to the domain's port 443 and reads the certificate the server actually presents, returning expiry date, days left, issuer and TLS version. No key or account; the domains you check are sent to that API.
- **Permissions**: the `.bar` declares a single network permission, `https://sslcheck.nakayumc.com`; check requests go only to that origin. No file or system access.

### Refresh & menu-bar rules

- Auto-refresh on a selectable interval — manual / 6 hours / 12 hours / daily / weekly (default **daily**, stored locally) — checking domains in parallel; manual means checks run only when you tap 刷新 / 立即检测. The panel header shows the last update time.
- Menu bar: `SSL ✓` while all certificates have over 30 days left; `SSL <days>d` (e.g. `SSL 12d`) once the soonest is within 30 days; a tray warning when any certificate is within 7 days. Before the first result it shows `SSL 到期`; the tooltip gives the soonest expiry and any failed-check count.
- Tray menu: 立即检测 (check now) plus the current domain count.

### Notes

- The check reads the certificate served on port 443 to the checker node, so for CDN-fronted sites it sees the public edge certificate, not the origin's. If your origin certificate renews separately, it won't show here.
- Only standard TLS on port 443 is checked; non-standard ports and internal certificates can't be read.
- The public API is rate-limited (20/min and 500/day per IP); 8 domains once a day (the default) stays far inside the free quota, and even the shortest 6-hour interval is fine.

### License

MIT

- **1.0.6**：面板图标改图片渲染不再黑方块，窗口图标补尺寸

**v1.0.8**：图标改命名图标 ri:shield-check-line、窗口改 frameless（悬停置顶/关闭，同 Speedtest）。

- **1.0.8** — Named ri:shield-check-line icon and frameless window (hover pin/close, like Speedtest).
