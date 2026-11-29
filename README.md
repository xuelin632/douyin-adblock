# 抖音去广告（Windows 便携版）

通过本地 mitmproxy 代理过滤抖音 PC 客户端推荐列表中的广告，不修改抖音安装文件。

## 下载即用

**[下载 v1.2.0 完整便携包](https://github.com/xuelin632/douyin-adblock/releases/download/v1.2.0/douyin-adblock-portable-v1.2.0.zip)** · **[老用户升级补丁](https://github.com/xuelin632/douyin-adblock/releases/download/v1.2.0/douyin-adblock-update-v1.2.0.zip)** · [版本说明](https://github.com/xuelin632/douyin-adblock/releases/latest)

支持 Windows 10/11 x64，内置 Python 3.12 和 mitmproxy 12.3.0，无需另装运行环境。
请下载上面的便携包；GitHub 的 **Source code** 压缩包只有源码，不能直接双击使用。

### 新用户：三步启动

1. 下载完整便携包，**解压整个文件夹**到任意位置。
2. 双击 `安装证书.bat`，按 Windows 提示确认安装本机生成的 mitmproxy 根证书。只安装到当前用户，一般无需管理员权限。此证书用于本地 HTTPS 过滤，首次安装一次即可。
3. 双击 `抖音去广告启动器.exe`。以后直接执行这一步。

找不到抖音时，按启动器提示在同目录 `config.txt` 中填写：

```ini
douyin=D:\你的安装目录\douyin.exe
```

### 老用户：覆盖升级文件即可

1. 完全退出抖音，等待旧启动器和本工具的代理进程退出。
2. 下载升级补丁包，将其中的 `抖音去广告启动器.exe`、`ad_filter.py`（及 `DouyinLauncher.cs`）覆盖到**旧版所在文件夹**。
3. 直接运行新版 `抖音去广告启动器.exe`，无需重新安装 Python 或证书。

补丁不包含运行环境，首次使用请下载完整便携包。

## v1.2.0 升级内容

- **轻量 PAC 精准分流**：在系统原本未开启手动全局代理且无第三方 PAC 时（如直连 / Clash TUN / ProxiFyre），内置轻量本地 PAC HTTP 服务，仅将 `www.douyin.com` 路由到本机过滤代理，其余所有域名全部 `DIRECT`，Chrome、浏览器与外网零干扰，且不修改全局 `ProxyEnable`。
- **修复抖音残留在后台时启动器卡死**：`ActivateDouyin()` 增加 `IsWindowVisible` 与 `IsHungAppWindow` 校验，忽略后台隐藏或无响应的 Electron 窗口；改用非阻塞的 `ShowWindowAsync` + `SetForegroundWindow` 切前台，彻底消除 `[3/3] 启动抖音 ...` 永久阻塞问题。
- **彻底清理托盘残留重启**：当抖音残留在后台无可见窗口需要重启时，同步清理 `douyin`、`douyin_tray` 与 `douyin_widget` 后再干净拉起抖音。
- **延续 v1.1.0 核心特性**：TLS 白名单精准解密（仅解密 `www.douyin.com`）、系统代理现场保存与上游代理自动串联（兼容 Clash 7897）、`SetConsoleCtrlHandler` + Windows Job Object 防断网与防僵尸进程、动态端口 `18080-18099` 与就绪探测、单实例互斥防双开、日志日期与 1 MB 自动轮转。

本次经过白名单透传、压缩编码、广告过滤、异常响应容错等 37 项离线回归检查，以及真实本机代理首段流式转发测试。

## 使用与代理设置

启动器自动选择本地可用端口（默认 `127.0.0.1:18080`）：

- **直连 / Clash TUN / ProxiFyre 环境**：自动启用**轻量 PAC 精准分流**（仅分流 `www.douyin.com`，不接管全局流量），退出时自动清理 PAC 配置。规则模式下抖音国内流量走 Clash `DIRECT` 直连，不消耗机场节点流量。
- **已开启系统代理（如 Clash 7897）**：自动保存原有代理现场并以 `--mode upstream:` 串联，退出抖音或直接关闭启动器窗口时自动原样还原。
- 过滤记录位于程序同目录的 `filter.log`（超过 1 MB 自动轮转为 `filter.log.old`），控制台每 5 分钟刷新一次本次累计屏蔽条数。
- 广告按 `is_ads`、`raw_ad_data`、`ad_candidates`、`ad_aweme_source`、`commerce_top_labels`、`simple_promotions` 等字段判断；平台更新后可能需要适配。

卸载时先退出抖音再删除文件夹。如果不再使用其他 mitmproxy 工具，可在 `certmgr.msc` 的“受信任的根证书颁发机构”中删除 mitmproxy 证书。

## 源码与构建

```text
src/ad_filter.py           白名单精准解密与广告过滤
src/DouyinLauncher.cs      Windows 启动器（PAC 精准分流、上游串联、Job Object 守护）
src/run_mitmdump.py        便携 Python 入口
build/install_cert.py      当前用户证书安装
build/make-portable.py     完整包与升级补丁构建
tests/test_proxy_regression.py  离线与本机代理回归测试
```

在 Windows 上，使用已安装 mitmproxy 12.3.0 的 Python 3.12 环境：

```powershell
python build/make-portable.py --python-dir 'D:\runtime\python' --version 1.2.0
```

默认输出到 `dist/`。需要 Windows 自带的 .NET Framework C# 编译器。运行时与源码分开发布，证书、私钥、个人配置和运行日志不进入发布包。

[MIT License](LICENSE) · [mitmproxy](https://mitmproxy.org/)
