# 取件码面板 · AstroBox V2 插件源

为「取件码 Pro」提供快递平台凭证传输的 AstroBox V2 插件。

- 官网：https://qjm.bksystem.xyz
- 版本：4.3.0
- API Level：4
- WASI Version：3
- 权限：`ui` / `dialog` / `timer` / `network` / `browser` / `device` / `interconnect` / `http-server`

## 仓库结构

```
index.txt          # 官方聚合脚本读取：构建产物目录名
release/
├── manifest.json              # 插件元数据
├── pickup_sync.wasm           # entry 指向的 wasm
├── icon.png
└── pickup-sync-4.3.0.abp      # 可本地导入的完整插件包
```

`index.txt` 只有一行 `release`，指向本仓库的构建产物目录。官方插件源
`AstralSightStudios/AstroBox-NG-Plugin-Repo` 的 Action 会读取本仓库的
`index.txt`，再拉取 `release/manifest.json` 汇总进 `index.json`。

## 安装

在 AstroBox「插件」页面导入 `release/pickup-sync-4.3.0.abp`（本地导入用），或等插件源生效后从插件市场搜索「取件码面板」。

`.abp` 内已包含新 manifest：网站 `https://qjm.bksystem.xyz`，描述「此插件方便为取件码 Pro 提供快递平台凭证的传输。」
