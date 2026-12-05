# epg

电视直播 App 用的聚合节目单（XMLTV），每天 4 次自动更新。

## 下载

| 地址 | 说明 |
|---|---|
| `https://raw.githubusercontent.com/wnhhh/epg/main/epg.xml.gz` | 原始地址（国内可能需要代理） |
| `https://cdn.jsdelivr.net/gh/wnhhh/epg@main/epg.xml.gz` | jsDelivr（有 12 小时缓存） |
| `https://gh-proxy.com/raw.githubusercontent.com/wnhhh/epg/main/epg.xml.gz` | gh-proxy 加速 |
| `http://111.228.23.40:18086/epg.xml.gz` | 自建直连（实时，1.8MB） |

`epg.xml.gz` 是标准 gzip 压缩的 XMLTV，约 1.8MB，解压后约 21MB。

## 内容

- 来源：loc.cc、epg.pw（CN/HK/TW）以及自建的市级台抓取（电视猫）
- 约 1700 个频道 / 15 万条节目，时间窗为「前一天 ~ 未来 4 天」
- 台名做了繁简归一与别名映射，同一频道输出多个 `display-name`
- 所有 `<channel>` 排在 `<programme>` 之前（部分源是交错的，客户端会漏节目）
- 不含 `<desc>`，只有 start / stop / title

`epg_stats.json` 是每次生成的统计：各源保留多少频道、多少节目、耗时。

## 更新

每天 04:20 / 10:20 / 16:20 / 22:20 生成，04:35 / 10:35 / 16:35 / 22:35 推送到本仓库。
