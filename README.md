# 马自达云控 Watch · 分发仓库

手表端 App 的 OTA 分发专用，**不要手动修改 `update.json`**，它由 CI 在发版时生成。

## 结构

| 路径 | 内容 |
|---|---|
| `update.json` | 版本清单，正文 AES-256-CBC 加密（`{"d":"…"}`），发版时由 CI 写入 |
| `releases/tag/vX.Y` | 每个版本一个 Release，附件为 `MazdaWatch_X.Y.apk` |

## 为什么必须公开

客户端用 `raw.githubusercontent.com` 与 jsDelivr 直接读取清单，私有仓库这两个地址会返回 401/404，OTA 直接失效。

## 客户端读取顺序

1. `raw.githubusercontent.com/<repo>/main/update.json`（直连）
2. `gh-proxy.com` 前缀加速
3. `cdn.jsdelivr.net/gh/<repo>@main/update.json`
4. `ghproxy.net` 前缀加速

四个源任一成功即停，下载安装包同样多源回退，并以 `update.json` 里的 md5 强校验。
