# SSL Expiry · SSL 证书到期

## 中文

菜单栏 SSL 证书到期：最多监控 8 个域名，全部健康时菜单栏显示「SSL ✓」，30 天内到期改显剩余天数，7 天内标红加提醒。面板列到期日、剩余天数和颁发者，每天经 asicordx.com 免费 API 检测一次。域名列表只存本机。

**用法**：下载 `ssl-expiry.bar` 双击安装，或在 Awesome.Metrix.Bar 里安装。无需账号和 Key。自带四个示例域名，删掉换成自己的即可。

## English

A [Metrix.Bar](https://metrix.bar/) menu-bar dashboard that watches your
SSL certificates so none of them lapses unnoticed.

![Preview](previews/preview-1.png)

- Menu bar shows `SSL ✓` while every certificate has more than 30 days
  left; once the soonest expiry is within 30 days it switches to the days
  left (e.g. `SSL 12d`), and within 7 days it raises a tray warning.
- Panel lists up to 8 domains sorted by urgency, with expiry date, days
  left and issuer — amber within 30 days, red within 7 days.
- Checks run once a day through the free public
  [asicordx.com developer API](https://asicordx.com/dev/api.html)
  (`GET /api/dev/ssl`), measured from a Frankfurt node. No key, no account.
- Your domain list is stored only in the dashboard's local storage.
- Ships with four example domains — delete them and add your own.

## Notes

- The check reads the certificate served on port 443 from Frankfurt, so
  for CDN-fronted sites it sees the public edge certificate, not the
  origin's.
- The public API is rate-limited; 8 domains once a day stays far inside
  the free quota.

## Install

Install from [Awesome.Metrix.Bar](https://awesome.metrix.bar/) once
listed, or download `ssl-expiry.bar` from this repository and open it
with Metrix.Bar.

## License

MIT

---

# SSL Expiry · SSL 证书到期（中文）

[Metrix.Bar](https://metrix.bar/) 菜单栏 SSL 证书到期看板：盯着你的
证书，别让它悄悄过期。

- 菜单栏在全部证书剩余超过 30 天时显示 `SSL ✓`；最快到期的进入
  30 天内时改显剩余天数（如 `SSL 12d`）；7 天内托盘标红提醒。
- 面板按紧急程度列出最多 8 个域名：到期日、剩余天数、颁发者；
  30 天内标黄，7 天内标红。
- 每天通过 [asicordx.com 开发者 API](https://asicordx.com/dev/api.html)
  （`GET /api/dev/ssl`）检测一次，由法兰克福节点测量，不用 Key 不用账号。
- 域名列表只存在看板本机存储里，不上传。
- 自带 4 个示例域名，删掉换成自己的即可。

## 说明

- 检测读的是法兰克福节点访问 443 端口拿到的证书；走 CDN 的站点看到的
  是边缘证书，不是源站证书。
- 公开 API 有免费额度限制；8 个域名每天一次，远在额度内。

## 安装

收录后从 [Awesome.Metrix.Bar](https://awesome.metrix.bar/) 安装，
或下载本仓库的 `ssl-expiry.bar` 用 Metrix.Bar 打开。

## 许可

MIT
