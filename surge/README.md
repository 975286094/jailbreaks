# Surge 微信小程序解锁模块

## 猫咪聊 / 漂流瓶 VIP 解锁

同一家公司（后端 miliaoshejao.com）的两款微信小程序：

| 小程序 | AppID | API 域名 |
|--------|-------|----------|
| 猫咪聊 | wx05c77f88f34fae31 | nml-api.miliaoshejao.com |
| 漂流瓶 | wx25053a7638a508dc | qqh-api.miliaoshejao.com |

### 实现原理

Surge `[Body Rewrite]` + `http-response-jq`，改写以下接口的响应字段：

- `/api/user/userInfo` — VIP 主字段（is_vip / vip_endtime / vip_date / user_identity / level / exp_num）
- `/api/wallet/hasRecharged` — 充值状态（has_recharged）
- `/api/login/wechatLogin` — 登录接口，也返回 is_vip，会覆盖 userInfo 的假值（必须一起改）
- `/api/im/userInfo` — 私信用户详情，is_vip 渲染徽章

### 安装方法

1. Surge → 模块 → 安装本地模块 → 选择 `.sgmodule` 文件
2. 启用模块

### ⚠️ 已知坑（重要）

**模块的 `[MITM] hostname = %APPEND% miliaoshejao.com` 在某些 Surge 版本（6.100.0 实测）不生效**，运行时不会把域名加进 MITM 解密列表，导致 VIP 失效。

**解决方法**：手动在 Surge 里添加 MITM 主机名：

```
Surge → 设置 → MitM → 主机名 → 添加 miliaoshejao.com
```

或者直接在主配置的 `[MITM] hostname` 里加 `miliaoshejao.com`。

### 边界说明

- 解锁的是**前端展示类权益**（VIP 头像框 / 背景 / 访客记录 / 专属标识等，由 is_vip 前端渲染）
- 涉及服务端校验的功能（真实扣费 / 权限二次校验）**不生效**
- 猫币（coins）等货币字段已验证为纯展示数字：充值走苹果 IAP，消费由服务端按真实余额结算，改前端无用

### 文件

- `猫咪聊漂流瓶VIP解锁.sgmodule` — 主模块文件

---

*抓包实测于 2026-11-30，Surge iOS 6.100.0*
