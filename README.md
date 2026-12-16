# GL-BE3600 梓墨中文屏

维护者 **梓墨** · 当前版本 **2.1.19-1**

仅适用于带原厂触屏服务且支持 OPKG 的 GL.iNet GL-BE3600。请勿将文件名中的 all 理解为支持所有路由器。五款主题均已包含在同一 IPK 中。

**[下载单个 IPK](https://github.com/zimoadmin/gl-be3600-screen-cn/releases/download/v2.1.19/gl-be3600-screen-cn_2.1.19-1_all.ipk)** · [更新说明](https://github.com/zimoadmin/gl-be3600-screen-cn/releases/tag/v2.1.19)

SHA-256 `5c426bb6fa7a4aa0eb84637773a2b35b07fa34aba4eb17331fcce9d509ca4908`

## 安装与卸载

只需下载上方的 IPK。请保留原厂屏幕组件。安装依赖 Lua 5.1、luabitop、lua-cjson、libubus-lua、luci-lib-nixio、openssl-util、curl、flock 和 iw。若缺少依赖，请使用与固件匹配的软件源补齐，勿强制跳过检查。

将 IPK 上传到路由器的 `/tmp`，通过 SSH 执行

```sh
opkg install /tmp/gl-be3600-screen-cn_2.1.19-1_all.ipk
```

安装后中文屏会自动启动。卸载时执行 `opkg remove gl-be3600-screen-cn`，由原厂服务接管屏幕。

全新安装默认使用「深色」。从主页上滑进入控制中心，点击「主题」可手动选择经典、潮汐雷达、赛道仪表或星夜小站。覆盖升级保留已有主题选择。

## 在线升级

进入更新页，点「检查更新」。如发现新版，请在 30 分钟内确认安装，升级期间请勿断电。旧版无法在线更新时可用上面的 IPK 手动升级。

- 新版先验证 `screen-release.txt` 和 `screen-release.txt.sig`，再比较版本。下载后核对安装包 SHA-256。
- 更新清单可从 GitHub API、Raw 和五条镜像获取。安装包提供 Releases 和版本标签两种路径。
- 失败时可通过 SSH 查看 `cat /tmp/skyris_update_routes.log`。旧客户端仍可读取 `version.txt`。

[旧版安装与使用说明](https://github.com/zimoadmin/gl-be3600-screen-cn/blob/c96343a69c2da7c8d49960cb95bf3c05d3c5f864/README.md)
