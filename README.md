# aptv-list

APTV 用的 IPTV 直播源（`iptv4.m3u`，IPv4 线路，约 310 个频道），由 GitHub Actions 自动同步更新。

## APTV 订阅地址

| 线路 | 地址 |
| --- | --- |
| jsDelivr（国内快链） | `https://cdn.jsdelivr.net/gh/Bin9506/aptv-list@main/iptv4.m3u` |
| GitHub Raw（直链） | `https://raw.githubusercontent.com/Bin9506/aptv-list/main/iptv4.m3u` |

两个地址内容完全一样，优先用 jsDelivr；jsDelivr 偶尔有缓存延迟或额度限制，拉不到时换 Raw 直链。

> 播放本身走的是 m3u 里的各条直播线路，与订阅地址选哪条无关。

## 在 APTV 里添加

1. 打开 APTV，点击底部的 **配置**（Apple TV 上在顶部）。
2. 点右上角 **+**，选择 **订阅配置**。
3. **配置链接**：粘贴上面的订阅地址（先填链接，再填配置名称）。
4. **配置名称**：随意，例如 `aptv-list`。
5. 保存后，点一下刚添加的配置，让右侧出现绿色标志。
6. 切到底部的 **频道** 页，即可看到频道列表。
7. 建议打开配置里的 **自动刷新配置**，这样每次打开 App 都会拉取最新版本。

节目单（EPG）已写在 m3u 文件头里（`x-tvg-url="http://epg.51zmt.top:8000/e.xml"`），一般不用另外填；如果节目单不显示，可在「节目单地址」里手动填这一条。

## 自动同步与防覆盖机制

- 定时任务：GitHub Actions 每 6 小时运行一次（`cron: '17 */6 * * *'`，北京时间 02:17 / 08:17 / 14:17 / 20:17；GitHub 定时任务可能有几分钟延迟），也支持在 Actions 页手动触发（`workflow_dispatch`）。
- 拉取顺序：先拉主力源 `https://live.zbds.top/tv/iptv4.m3u`；下载失败或校验不通过时，自动回落到备用源 `https://raw.githubusercontent.com/vbskycn/iptv/refs/heads/master/tv/iptv4.m3u`。
- 校验规则：文件首行必须是 `#EXTM3U`，且 `#EXTINF` 频道行数 ≥ 100。任一条件不满足就不写入，保留仓库里原有的 `iptv4.m3u`，不会被坏数据覆盖。
- 只有内容发生变化时才提交并推送，没有变化不会产生多余 commit。

## 文件说明

- `iptv4.m3u`：直播源文件，直接取自上游，未做任何频道增删或改写。
- `.github/workflows/update.yml`：自动更新工作流。

## 数据来源

- 主力：`https://live.zbds.top/tv/iptv4.m3u`
- 备用：`https://github.com/vbskycn/iptv`（`tv/iptv4.m3u`）
