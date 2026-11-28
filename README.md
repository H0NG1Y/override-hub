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

本仓库（fork 自 `mihomo-party-org/override-hub`）新增的覆写条目：把 ACL4SSR 的 31 个 rule-provider 下载地址换成**作者仓库的原始地址**，而不是 jsDelivr 镜像。

- 文件：[yaml/ACL4SSR_Author_Ruleset.yaml](yaml/ACL4SSR_Author_Ruleset.yaml)
- Raw 直连：`https://raw.githubusercontent.com/H0NG1Y/override-hub/main/yaml/ACL4SSR_Author_Ruleset.yaml`
- 指向的规则集上游仓库：https://github.com/ACL4SSR/ACL4SSR （作者原始配置 `Clash/config/ACL4SSR_Online_Full.ini`，正好 31 条 `ruleset=`）

### 它做了什么

用 `rule-providers!`（键名以 `!` 结尾 = 整体替换该键）重写 31 个 rule-provider 的 `url`，改为 `https://raw.githubusercontent.com/ACL4SSR/ACL4SSR@master/Clash/...`。provider 名单、`path`、`behavior`、`interval`、`format`、`type` 与 `ACL4SSR_Online_Full_WithIcon.yaml` 完全一致；**不含 rules 段**，分流规则仍由既有 ACL4SSR 覆写提供。

### 怎么用

1. Clash Party → 左侧「覆写」→ **新建** → 类型选 **远程文件** → url 填上面的 Raw 直连地址。
2. 勾选 **全局应用（global）**，保存。
3. **把这一条拖到 `ACL4SSR_Online_Full_WithIcon` 下面（列表末尾）** —— 顺序是硬要求：覆写按列表顺序应用，而 `ACL4SSR_Online_Full_WithIcon` 里的 `rule-providers` 是无标记数组（整体替换），排在它前面的条目会被直接抹掉。
4. 重启 Clash Party。生成的 `config.yaml` 里 31 个 provider 的 `url` 应全部变为 `raw.githubusercontent.com`，`rules` 数量保持不变。

### 以后怎么更新

本 fork 保留 `upstream` 指向 `mihomo-party-org/override-hub`，同步上游其它覆写：

```bash
git pull upstream main   # 拉取上游 mihomo-party-org/override-hub 的更新
git push origin main     # 把你的改动推回自己的 fork
```

也可以直接在 GitHub 网页上编辑 `yaml/ACL4SSR_Author_Ruleset.yaml`，保存即生效（Raw 地址会自动更新）。

### ACL4SSR_Author_Ruleset.yaml

Rule providers mirrored from the author repo `ACL4SSR/ACL4SSR` (`master` branch), with every provider forced through **DIRECT**.

- Key: `rule-providers!` (whole-key replacement of `rule-providers`) - 31 providers, no `rules` section.
- Source: `https://raw.githubusercontent.com/ACL4SSR/ACL4SSR/master/Clash/<Name>.list`
- Each provider carries `proxy: DIRECT` so rule-set downloads bypass the proxy groups (mihomo supports `proxy` on rule-providers; verified against `MetaCubeX/mihomo@Meta`).
- `ChinaDomain` uses `behavior: domain`, `ChinaCompanyIp` uses `behavior: ipcidr`, the rest use `behavior: classical`.
- `AI-MIX` is stored as `./ruleset/AI.list` (upstream file is `Clash/Ruleset/AI.list`).
- Import it **after** `ACL4SSR_Online_Full_WithIcon.yaml`: a global override that comes later replaces `rule-providers` as a whole, so ordering matters.
- Remote overrides are **snapshots**: Mihomo Party does not auto-update an override entry - click the refresh icon on the card to pull it again. The rule-set content itself does refresh on its own every `interval` (86400s).
