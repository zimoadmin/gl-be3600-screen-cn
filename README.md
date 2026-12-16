# GL-BE3600 梓墨中文屏

维护者 **梓墨** · 当前版本 **2.1.11-1**

适用于带原厂触屏服务的 GL.iNet GL-BE3600。仓库提供安装包和更新元数据。请先核对型号和固件兼容性。

**[下载单个 IPK](https://github.com/zimoadmin/gl-be3600-screen-cn/releases/download/v2.1.11/gl-be3600-screen-cn_2.1.11-1_all.ipk)** · [更新说明](https://github.com/zimoadmin/gl-be3600-screen-cn/releases/tag/v2.1.11)

SHA-256 `1809ed0c167d5c14c51f657225ab332eb5f8a0f1140b091e069ab7530956c299`

## 安装与卸载

将 IPK 上传到路由器的 `/tmp`，通过 SSH 执行

```sh
opkg install /tmp/gl-be3600-screen-cn_2.1.11-1_all.ipk
```

安装后中文屏会自动启动。卸载时执行 `opkg remove gl-be3600-screen-cn`，由原厂服务接管屏幕。

## 在线升级

进入更新页，点「检查更新」。如发现新版，请在 30 分钟内确认安装，升级期间请勿断电。旧版无法在线更新时可用上面的 IPK 手动升级。

- 新版先验证 `screen-release.txt` 和 `screen-release.txt.sig`，再比较版本。下载后核对安装包 SHA-256。
- 更新清单可从 GitHub API、Raw 和五条镜像获取。安装包提供 Releases 和版本标签两种路径。
- 失败时可通过 SSH 查看 `cat /tmp/skyris_update_routes.log`。旧客户端仍可读取 `version.txt`。

[旧版安装与使用说明](https://github.com/zimoadmin/gl-be3600-screen-cn/blob/20cb7d52ce5044167ea879c60358a3c3c2f57b32/README.md)
