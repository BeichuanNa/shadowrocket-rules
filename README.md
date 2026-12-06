# Shadowrocket 规则集（direct.list / proxy.list）

两个用于小火箭（Shadowrocket）远程 RULE-SET 引用的规则文件。导入后即可批量分流，
**不需要改动现有订阅里的节点，也不需要逐条手输规则**。

- 仓库：<https://github.com/BeichuanNa/shadowrocket-rules>
- `direct.list` Raw URL：<https://raw.githubusercontent.com/BeichuanNa/shadowrocket-rules/main/direct.list>
- `proxy.list` Raw URL：<https://raw.githubusercontent.com/BeichuanNa/shadowrocket-rules/main/proxy.list>

## 一、两个文件分别做什么

| 文件 | 内容 | 条目数 | 配置中绑定的策略 |
| --- | --- | --- | --- |
| `direct.list` | 局域网 / LocalSend、Bing、B 站、抖音、微信、支付宝、淘宝、美团、高德、网易云音乐、DeepSeek、Kimi、有道等 | 60 | `DIRECT` |
| `proxy.list` | Google 搜索、ChatGPT、Pixiv、X、Instagram、YouTube、Twitch、Discord、Grok、PikPak、Patreon、TikTok、LINE、WhatsApp、Telegram、Gemini、GitHub、Google 翻译 | 76 | `PROXY` |

> `google.com` 这条后缀已同时覆盖 `translate.google.com`、`gemini.google.com` 和
> `youtubei.googleapis.com` 之外的 Google 子域；下面 Google 翻译、Gemini 里单独列出的条目
> 只是方便阅读，重复不会影响匹配。

两份文件互不重叠（没有同一个域名同时出现在两个文件里），所以它们之间谁在前都不影响结果，
但都必须放在 `GEOIP,CN,DIRECT`、`FINAL` 这类兜底规则**之前**。

## 二、文件格式

每行一条规则，形如 `类型,值` 或 `类型,值,no-resolve`：

```
DOMAIN-SUFFIX,bing.com
IP-CIDR,192.168.0.0/16,no-resolve
IP-CIDR6,fe80::/10,no-resolve
```

- 支持类型：`DOMAIN-SUFFIX`、`IP-CIDR`、`IP-CIDR6`
- 文件内**不写策略名**，走直连还是代理由配置里那条 `RULE-SET` 行的第三个字段决定
- 编码 UTF-8（无 BOM），换行 LF
- 没有 Clash 专用写法（不使用 `payload:`、`- DOMAIN,xxx`、`rule-providers` 等）

## 三、在小火箭里导入（每个订阅对应的配置都要各加一次）

你有三个订阅，如果它们各自对应一份配置，就对每份配置重复下面的步骤：

1. 打开小火箭，底部切到「配置」。
2. 找到当前正在使用的那份配置，点它进入编辑（或点右侧的 ⓘ 再编辑）。
3. 进入 `[Rule]` 规则区域，点「添加规则」。
4. 类型选 `RULE-SET`，值（URL）粘贴：
   `https://raw.githubusercontent.com/BeichuanNa/shadowrocket-rules/main/direct.list`
   策略选 `DIRECT`，保存。
5. 再添加一条：类型 `RULE-SET`，值粘贴：
   `https://raw.githubusercontent.com/BeichuanNa/shadowrocket-rules/main/proxy.list`
   策略选 `PROXY`，保存。
6. 把这两条规则拖动/调整到 `GEOIP,CN,DIRECT` 和 `FINAL` 之前。推荐顺序：

   ```
   RULE-SET,https://raw.githubusercontent.com/BeichuanNa/shadowrocket-rules/main/direct.list,DIRECT
   RULE-SET,https://raw.githubusercontent.com/BeichuanNa/shadowrocket-rules/main/proxy.list,PROXY
   GEOIP,CN,DIRECT
   FINAL,PROXY        # 或你原来配置里的兜底写法，保持不变
   ```

7. 保存配置，回到首页重新连接一次 VPN。三个订阅都要各自这样加一遍。

> 策略名 `PROXY`、`DIRECT` 是你现有订阅里已经存在的名称，不需要新建策略组。

## 四、以后怎么更新

1. 直接在本仓库里修改 `direct.list` / `proxy.list`（网页上点铅笔图标即可编辑）。
2. 小火箭里重新加载/更新当前配置（配置页面里更新该配置，或切换配置后重新连接），
   它会重新下载这两个远程规则集。
3. 客户端有缓存，改完不会立刻生效时，重新加载配置或稍等几分钟再试。

## 五、已知限制

- **LocalSend / 局域网发现**：`192.168.x.x` 这类 IP 直连规则只能保证已经拿到对端 IP 的连接走直连，
  广播/组播发现还取决于 iOS 的「本地网络」权限和小火箭对组播的处理，不保证一定能发现设备。
  如果发现不了，先在 iOS 设置里确认小火箭有本地网络权限。
- **`alicdn.com`**：阿里系共用 CDN，把它整段设为直连，可能让部分走该 CDN 的阿里云/第三方服务也走直连；
  如果发现某个境外服务被误判，可以把这条删掉或收窄。
- 域名列表是基础覆盖，不包含所有第三方 API 和 CDN（例如某些 App 的图片、推送、鉴权域名）。
  可对照小火箭的请求记录（首页 → 请求/日志）逐步补充。
- 命中顺序由配置决定：如果你原来的配置在前面已经有更宽的规则（例如 `DOMAIN-SUFFIX,com,PROXY`），
  本规则集会被它抢先命中，需要把这两条 `RULE-SET` 放到更靠前的位置。
