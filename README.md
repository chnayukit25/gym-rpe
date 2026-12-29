# gym-rpe · 卧推训练记录

用手环或手表记录一组卧推，回到 Android 手机查看计次、相对推起速度、RPE 估计和 3D 动作示意。

**[下载 Android 手机端 0.7.3](https://github.com/chnayukit25/gym-rpe/releases/download/v0.7.3-multiscreen/gym-rpe-android-0.7.3.apk)** · **[gym-rpe安装手册 PDF](https://github.com/chnayukit25/gym-rpe/raw/refs/heads/main/gym-rpe%E5%AE%89%E8%A3%85%E6%89%8B%E5%86%8C.pdf)** · [全设备 ZIP](https://github.com/chnayukit25/gym-rpe/releases/download/v0.7.3-multiscreen/gym-rpe-all-devices-0.7.3.zip)

## 按完整型号选一个快应用

手机装上面的 APK，穿戴端只装下表中的一个 RPK。已下载全设备 ZIP 的用户请先解压，无需再单独下载。

| 穿戴设备 | 屏幕 | 下载 | 手册图示 |
| --- | --- | --- | --- |
| 小米手环 10 / 11 标准版 | 胶囊屏 | [band10-11 · 0.7.3](https://github.com/chnayukit25/gym-rpe/releases/download/v0.7.3-multiscreen/gym-rpe-band10-11-0.7.3.rpk) | 第 6 页 |
| 小米手环 9 Pro / 10 Pro | 矩形屏 | [band · 0.7.1](https://github.com/chnayukit25/gym-rpe/releases/download/v0.7.3-multiscreen/gym-rpe-band-0.7.1.rpk) | 第 5 页 |
| REDMI Watch 6（红米） | 方屏 | [redmi-watch6 · 0.7.3](https://github.com/chnayukit25/gym-rpe/releases/download/v0.7.3-multiscreen/gym-rpe-redmi-watch6-0.7.3.rpk) | 第 6 页 |
| Xiaomi Watch 6（小米） | 圆屏 | [watch6 · 0.7.2](https://github.com/chnayukit25/gym-rpe/releases/download/v0.7.3-multiscreen/gym-rpe-watch6-0.7.2.rpk) | 第 7 页 |

手环 10、11、10 Pro 和两款 Watch 6 的真机兼容性待验证。通用 Vela 模拟器可以检查显示和操作流程，实际安装、计次和蓝牙同步还取决于机型、地区和固件。相对速度和 RPE 仅供训练复盘参考。

## 手机安装，无需电脑

1. 用 Android 8.0 或以上手机打开小米运动健康，确认已连接设备，完成一次同步。打开 APK 安装手机端。
2. 从 [米坛社区下载表盘自定义工具](https://www.bandbbs.cn/threads/9797/)，按[配对图解](https://wiki.bandbbs.cn/Guides/watchface_custom_tool/watchface_custom_tool-install.html)连接自己的设备。在手机「下载」文件夹选中对应 RPK，用「其他应用打开 → 表盘自定义工具」，进入蓝牙安装页，核对设备后点「开始安装」。
3. 工具部分功能可能需要试用或捐赠。也可以在手机或电脑上用 [AstroBox](https://astrobox.online/download) 从「快应用」或「应用管理」导入本地 RPK，见手册第 3 页。
4. 安装后断开第三方工具，回到小米运动健康确认已重新连接。若缺少快应用入口、出现不兼容、要求解绑或清空数据，请停止并保留原记录。

## 首次同步

穿戴端选重量，记录一组，核对次数，选填自评 RPE，保存后进入「历史 → 同步」。手机点「同步手环」，手表用户也点这里。保持两端在前台，看到对应训练组和波形即表示手机已收到。详见手册第 8 页。

## 邀请码与反馈

**本地记录和同步到手机无需邀请码。** 年满 18 岁并自愿贡献训练数据的用户，可发邮件给开发者 **吉力哥** 申请一次性邀请码，邮箱 [chemical_41@163.com](mailto:chemical_41@163.com)。来信写明设备型号即可，不要发送密码、设备密钥、验证码或训练视频。

云端贡献默认关闭。请在训练前阅读协议，自愿开启。视频不上传。如需撤回，换机或卸载前请先到「云同步」撤回授权并确认云端删除完成。欢迎反馈设备型号、实际次数和手机识别次数，请勿公开邀请码和私人记录。

如果直接从 Releases 下载手册，GitHub 会将附件名缩写为 gym-rpe.pdf。手册内容相同。

[校验文件](https://github.com/chnayukit25/gym-rpe/releases/download/v0.7.3-multiscreen/SHA256SUMS.txt) · [查看所有版本](https://github.com/chnayukit25/gym-rpe/releases)
