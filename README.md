# 取件码面板 · AstroBox V2 插件源

为「取件码 Pro」提供快递平台凭证传输的 AstroBox V2 插件。

- 官网：https://qjm.bksystem.xyz
- 版本：4.4.2
- API Level：4
- WASI Version：3
- 权限：`ui` / `dialog` / `timer` / `network` / `browser` / `device` / `interconnect` / `http-server` / `os.device-id` / `account.profile`

## v4.4.2 · 修复全设备「同步失败」——UA / 设备指纹错配

**根因**：拼多多上游风控校验 UA 与 `x_pdd_queries` 设备指纹的一致性。

- 直连版时代：插件推帧**不含** `user_agent`，手表端固定用与 queries 配套的
  SGT-AL10 UA → 配对成立，同步正常。
- 4.3.x 起：APK 登录 WebView 的 UA（Pixel 8 / Chrome 124）被写进凭证帧，
  手表端 `cred.user_agent || DEFAULT_UA` 优先用了 Pixel 8 UA → UA（Pixel 8）
  与指纹（SGT-AL10）错配 → **上游全量拒绝，每台设备都「同步失败」**。

**修复**：

1. 插件 `_watch_payload`：拼多多凭证帧不再下发 `user_agent`（其他平台照旧）。
2. 手表端 `pdd.js`（四版 RPK）：请求 UA 固定为与 `DEFAULT_QUERIES` 配套的
   SGT-AL10（对齐服务端 `pdd_client.py` 金标准），不再读帧内 UA。
3. 手表端错误透出 + 凭证失效自愈：`credential_invalid` 时自动向插件请求重推
   凭证并自动恢复；其他失败显示真实错误前 30 字，自动同步失败也提示。

新增回归测试：`test_pdd_frame_has_no_user_agent`、`test_non_pdd_frame_keeps_user_agent`。

## v4.4.1 · 打开插件自动同步身份

打开插件时静默完成三件事，无需手动点击：

1. 读取宿主 `account.get_current()`：`profile.id` → AstroBox UID，`profile.bindings[afdian].id`（仅 `status=linked`）→ 爱发电 user_id。
2. `POST /api/plugin/identity-link` 签名上报（canonical：`astro_uid|afdian_uid|timestamp|nonce`，5 分钟时间窗 + nonce 防重放），服务端即时回填历史孤儿单。
3. 经 QAIC 把身份帧下发到所有已连接手表。

已删除「重新下发身份到手表」「重新上报爱发电绑定」两个按钮；任一步失败只记状态，不弹窗、不阻断凭证主流程。

## v4.4.0 · 爱发电订单自动归户

插件启动后读取宿主 `account.get_current()`：

- `profile.id` → AstroBox UID（订阅绑定键）
- `profile.bindings[afdian].id`（仅 `status=linked`）→ 爱发电 user_id

这一对标识经 HMAC-SHA256 签名后上报 `POST /api/plugin/identity-link`
（canonical：`astro_uid|afdian_uid|timestamp|nonce`，5 分钟时间窗 + nonce 防重放）。
服务端据此把漏填 `custom_order_id=astro:<UID>` 的历史订单自动归户。
宿主接口不返回任何凭据，上报内容只有账号标识。

## 仓库结构

```
index.txt          # 官方聚合脚本读取：构建产物目录名（一行 release）
release/
├── manifest.json              # 插件元数据
├── pickup_sync.wasm           # entry 指向的 wasm 产物
├── icon.png                   # icon 字段指向的图标
├── pickup-sync-4.4.1.abp      # 可本地导入的完整插件包（非 entry）
└── pickup-sync-4.4.0.abp      # 上一版本，保留便于回滚
```

`index.txt` 只有一行 `release`，指向本仓库的构建产物目录。官方插件源
`AstralSightStudios/AstroBox-NG-Plugin-Repo` 的 Action 会读取本仓库的
`index.txt`，再拉取 `release/manifest.json` 汇总进 `index.json`。

> 注意：`manifest.json` 的 `entry` 必须指向 `pickup_sync.wasm`。`.abp` 是给客户端**本地导入**用的完整包，不是市场下载入口；把 `entry` 改成 `.abp` 会导致插件端无法加载。

## 安装

在 AstroBox「插件」页面导入 `release/pickup-sync-4.4.1.abp`（本地导入用），或等插件源生效后从插件市场搜索「取件码面板」。

`.abp` 内已包含新 manifest：网站 `https://qjm.bksystem.xyz`，描述「此插件方便为取件码 Pro 提供快递平台凭证的传输。」
