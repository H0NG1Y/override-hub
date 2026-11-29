## Mihomo Party 常用覆写脚本/示例

### 使用方法

1. 复制对应文件 raw 直连，如 `https://raw.githubusercontent.com/mihomo-party-org/override-hub/main/javascript/%E5%B8%83%E4%B8%81%E7%8B%97%E7%9A%84%E8%AE%A2%E9%98%85%E8%BD%AC%E6%8D%A2.js`。
2. 打开 Mihomo Party，左侧导航栏打开“覆写”页面，粘贴链接后导入，即可看到对应的覆写脚本/配置。
3. 左侧导航栏打开“订阅管理”，点击需要覆写的订阅右上角的三个点，选择“编辑信息”。
4. 在打开的对话框中最后一项“覆写”，选择刚刚导入的覆写脚本/配置，保存即可。

### YAML

[布丁狗的订阅转换.yaml](https://raw.githubusercontent.com/mihomo-party-org/override-hub/main/yaml/%E5%B8%83%E4%B8%81%E7%8B%97%E7%9A%84%E8%AE%A2%E9%98%85%E8%BD%AC%E6%8D%A2.yaml)

[ACL4SSR_Online_Full.yaml](https://raw.githubusercontent.com/mihomo-party-org/override-hub/main/yaml/ACL4SSR_Online_Full.yaml)

[ACL4SSR_Online_Full_WithIcon.yaml](https://raw.githubusercontent.com/mihomo-party-org/override-hub/main/yaml/ACL4SSR_Online_Full_WithIcon.yaml)

[添加直连规则.yaml](https://raw.githubusercontent.com/mihomo-party-org/override-hub/main/yaml/%E6%B7%BB%E5%8A%A0%E7%9B%B4%E8%BF%9E%E8%A7%84%E5%88%99.yaml)

### JavaScript

[布丁狗的订阅转换.js](https://raw.githubusercontent.com/mihomo-party-org/override-hub/main/javascript/%E5%B8%83%E4%B8%81%E7%8B%97%E7%9A%84%E8%AE%A2%E9%98%85%E8%BD%AC%E6%8D%A2.js)

[防止dns泄露(雾).js](https://raw.githubusercontent.com/mihomo-party-org/override-hub/main/javascript/%E9%98%B2%E6%AD%A2dns%E6%B3%84%E9%9C%B2(%E9%9B%BE).js)

---

## ACL4SSR 官方规则集覆写（ACL4SSR_Author_Ruleset.yaml）

本仓库（fork 自 `mihomo-party-org/override-hub`）新增的覆写条目：**自包含版 ACL4SSR 规则系统**，开启这一条即可，不依赖 `ACL4SSR_Online_Full_WithIcon.yaml`。

- 文件：[yaml/ACL4SSR_Author_Ruleset.yaml](yaml/ACL4SSR_Author_Ruleset.yaml)
- Raw 直连：`https://raw.githubusercontent.com/H0NG1Y/override-hub/main/yaml/ACL4SSR_Author_Ruleset.yaml`
- 规则集上游仓库：https://github.com/ACL4SSR/ACL4SSR （作者原始配置 `Clash/config/ACL4SSR_Online_Full.ini`，正好 31 条 `ruleset=`）

### 它做了什么（v3 · standalone）

顶层三个键，**一条覆写即可跑起完整 ACL4SSR 分流**：

| 键 | 含义 |
|---|---|
| `proxy-groups:` | 31 个策略组，**逐字**取自 `ACL4SSR_Online_Full_WithIcon.yaml`（整体替换订阅自带的策略组） |
| `rule-providers!:` | 31 个 rule-provider（`!` = 整体替换该键），每个都带 `proxy: DIRECT` |
| `rules:` | 33 条分流规则，**逐字**取自 ACL4SSR（31 条 `RULE-SET` + `GEOIP,CN` + `MATCH`） |

- 规则集下载地址走 **`https://testingcf.jsdelivr.net/gh/ACL4SSR/ACL4SSR@master/Clash/...`**，并给每个 provider 加 `proxy: DIRECT` → 规则集下载**直连、不吃代理节点**（mihomo 支持 provider 级 `proxy` 字段，见 `rules/provider/parse.go` → `resource.NewHTTPVehicle`）。
- 为什么不用 `raw.githubusercontent.com`：该主机**直连会被 reset**（`cdn.jsdelivr.net` 同理），直连实测不通；`testingcf.jsdelivr.net` 直连 618ms 可用，且 31 个规则集与 upstream 逐条 md5 比对 **31/31 一致**。
- `ChinaDomain` 用 `behavior: domain`，`ChinaCompanyIp` 用 `behavior: ipcidr`，其余 `classical`；`AI-MIX` 的 path 是 `./ruleset/AI.list`（上游文件实为 `Clash/Ruleset/AI.list`）。
- **键名注意**：Mihomo Party 的 `deepMerge` 对**数组**键不剥离尾部 `!`，所以 `rules` / `proxy-groups` 必须写成**无标记**形式（整体替换）；只有对象键 `rule-providers` 才用 `!`。

### 怎么用

1. Clash Party → 左侧「覆写」→ **新建** → 类型选 **远程文件** → url 填上面的 Raw 直连地址（或类型选「本地文件」指向本地副本）。
2. 勾选 **全局应用（global）**，保存。
3. **停用 `ACL4SSR_Online_Full_WithIcon`**（本条目已包含它的 groups + rules，两条同时启用会让同一数组被整体替换两次，最终结果取决于条目顺序）。
4. 重启 Clash Party。生成的 `work\<订阅>\config.yaml` 里应看到：`rules` = 33 条（31×RULE-SET + GEOIP + MATCH）、`proxy-groups` = 31 个、31 个 provider 的 `url` 全部指向 `testingcf.jsdelivr.net` 且带 `proxy: DIRECT`。
5. 想立刻拉最新规则集，可在 mihomo 控制器上刷新单个 provider：`PUT http://127.0.0.1:9090/providers/rules/<Name>`。

### 组名不能改

`smart-core-override`（全局启用、最后应用）按**组名**匹配改写规则的 target（如 `自动选择` → `自动选择(Smart Group)`，以及 6 个国家组）。组名一个字符都不能改，否则改写后指向不存在的组，内核起不来。

### 以后怎么更新

本 fork 保留 `upstream` 指向 `mihomo-party-org/override-hub`，同步上游其它覆写：

```bash
git pull upstream main   # 拉取上游 mihomo-party-org/override-hub 的更新
git push origin main     # 把你的改动推回自己的 fork
```

也可以直接在 GitHub 网页上编辑 `yaml/ACL4SSR_Author_Ruleset.yaml`，保存即生效（Raw 地址会自动更新）。

> 远程覆写是**快照**：Mihomo Party 不会自动更新覆写条目，需要在卡片上点刷新图标重新拉取；规则集内容本身靠 provider 的 `interval: 86400` 每天自动更新。

