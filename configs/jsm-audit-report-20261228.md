# FongMi / TVBox jsm.json 站源核查（2026-12-28）

原始配置：https://raw.githubusercontent.com/qist/tvbox/master/jsm.json

## 重要说明

本次结果是**接口数据与依赖文件核查**，并非 153 个站源逐集播放验收。播放能力仍受源站限流、客户端插件、请求签名、地区、视频解码器和账号状态影响。

- 原始站源：153 个。
- 直接 CMS 地址：17 个，其中 16 个域名接口返回 HTTP 200 且含影片列表或 XML 列表；1 个 IP 地址未能通过在线核查，故从两个新配置中排除。
- JS/Python 插件站源：29 个，对应的 29 个源码文件均存在，但未逐个验证搜索、详情和播放。严格版保留。
- JAR/CSP 站源：107 个。主 `jar/spider.jar` 文件存在，但无法在检查环境执行 FongMi 的 Java 站源插件逐个播放，严格版全部排除，保留版仍包含。
- 嵌套的四个 `./json/` 教育分类配置均存在。
- 直播 `lives` 中四个远程地址在网络核查时返回媒体列表内容/播放列表文件格式，另一个 `./tvboxtv.txt` 在源仓库根目录存在；是否所有频道可观看未验证。
- `spider.jar` 文件已确认存在，但未重新计算文件 MD5；沿用上游配置中的校验字段。
- 原始配置存在同名站源 key `多多`（APP 和 4K），保留版已将后者改为 `多多_4K`。
- 两份新配置已将 `./` 开头的相对路径改写为上游 `raw.githubusercontent.com/qist/tvbox/master/` 的完整路径，以便从新的 GitHub 位置导入。

## 核对过能返回分类/列表的 16 个直连站源

- 影视 • 电影天堂：https://api.dyttcj.com/api.php/provide/vod
- 影视 • 星光4K[直连]：https://xkykmovie.com/api/maccms
- 影视 • 天涯：http://tyyszy.com/api.php/provide/vod
- 影视 • 量子[直连]：https://lzzyapi.com/api.php/provide/vod/?ac=list
- 影视 • 非凡[直连]：http://ffzy.tv/api.php/provide/vod/
- 影视 • 索尼[直连]：https://suonizy.com/api.php/provide/vod/at/xml/
- 影视 • 尤酷[直连]：https://api.ukuapi88.com/api.php/provide/vod/
- 影视 • 极速[直连]：https://jszyapi.com/api.php/provide/vod/?ac=list
- 影视 • 率率[直连]：https://suonizy.com/api.php/provide/vod/?ac=list
- 百度：https://api.apibdzy.com/api.php/provide/vod?ac=list
- 影视 • 暴風[直连]：https://apibfzy.com/api.php/provide/vod/
- 影视 • 巨量：https://api.juliang.live/api/provide/vod/
- 影视 • 无尽：https://api.wujinapi.com/api.php/provide/vod/
- 影视 • 魔都：https://caiji.moduapi.cc/api.php/provide/vod/
- 影视 • 360：https://360zy.com/api.php/provide/vod/
- 影视 • 最大：https://api.zuidapi.com/api.php/provide/vod/

## 核对过文件存在的 29 个 JS/Python 站源（未逐一实测播放）

- 搜索 • 豆瓣：./js/豆瓣.js
- 新闪雷 • MP4：./js/新闪雷.js
- 茶杯狐 • cupfox.in：./js/茶杯狐.js
- ITalkBB • 外：./py/ITalkBBTV.py
- 欧乐影院 • 外：./py/OleLive.py
- 华数 • 影视：./py/华数.py
- 华谊 • 影视：./py/华谊影视.py
- 嘀嗒影视：./py/Didahd.py
- TVB云播：./py/TVB云播.py
- 红果 • 短剧：./py/红果短剧.py
- 金陵 • 影视：./py/jsdb.py
- 懂片帝 • AI：./py/懂片帝.py
- 厂长 • 影视：./js/厂长资源.js
- iKanPP • 外：./py/ikanpp.py
- 咕噜 • APP：./py/咕噜.py
- 世界 • 听书：./py/世界听书.py
- 网飞猫：./py/Ncat.py
- 官源 • 360：./js/360影视.js
- 官源 • 芒果：./js/百忙无果.js
- 官源 • 腾讯：./js/腾云驾雾.js
- 官源 • 爱奇艺：./js/奇珍异兽.js
- 官源 • 优酷：./js/优酷.js
- 动漫 • 去看吧：./js/去看吧.js
- 音频 • A8音乐：./js/A8音乐.js
- 音频 • DJ音乐：./js/DJ音乐.js
- 广播 • 蜻蜓FM：./js/蜻蜓FM.js
- 听书 • 博看听书：./js/博看听书.js
- 聚合 • 酷6网：./js/酷6网.js
- 聚合 • 网易公版：./js/网易公版影像.js

## 本次排除的未验证接口

- 影视 • 建安：`http://154.219.117.232:9981/jacloudapi.php/provide/vod`（缺少可访问性验证，**不能据此认定永久失效**）。
- 严格版另排除 107 个 JAR/CSP 站源，原因是无法可靠核对运行和播放情况，**不是确认 107 个全部失效**；保留版继续保存。

## 文件

- 严格精简：`jsm-strict-20261228.json`（45 站源）
- 原样保留较多：`jsm-preserved-20261228.json`（152 站源）

用户侧建议：在 FongMi 中导入严格版，测试首页、搜索、详情、至少两集真实播放；如需要原有 JAR 站源，切换到保留版。两份配置均未修改上游仓库。
