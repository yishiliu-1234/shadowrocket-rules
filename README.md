# shadowrocket-rules

个人自用 Shadowrocket 配置副本，来源 [LingJingMaster/Shadowrocket-Rules](https://github.com/LingJingMaster/Shadowrocket-Rules)。

## 导入

Shadowrocket → 配置 → 右上角 `+` → 粘贴下面链接 → 下载 → 设为使用中 → 首页添加自己的节点/订阅。

```
https://raw.githubusercontent.com/yishiliu-1234/shadowrocket-rules/refs/heads/main/Shadowrocket.conf
```

## 与原版的差异

- 去掉了 `update-url`：不再自动从作者仓库拉新版本，改由本仓库手动同步（可控）。
- 本仓库自带的规则集（AI / Apple / Google / 邮件 / 港银 / 券商等 8 个 `.list`）改为指向本仓库 Raw，不再依赖作者仓库在线可用性。
- blackmatrix7 的通用规则集仍走原地址。

规则内容与原版完全一致，未做增删。
