# DevPulse · GitHub 与 Gitee 账号管理工具

DevPulse 是 [@zhourui6](https://github.com/zhourui6) 开发的 Windows 桌面客户端。你可以在一个窗口里连接 GitHub 和 Gitee 账号，核对当前登录身份，查找两个平台上的代码仓库，查看本地改动并提交代码。

[下载 Windows x64 客户端](https://github.com/zhourui6/DevPulse/releases/latest) · [查看历次发布](https://github.com/zhourui6/DevPulse/releases) · [原作者 @zhourui6](https://github.com/zhourui6)

## 怎么在 Windows 上同时管理 GitHub 和 Gitee 账号？

1. 下载并解压完整压缩包，打开 DevPulse.exe。
2. 进入「账号与设置」。如果 GitHub 显示「待配置」，先填入已启用设备授权的 GitHub App 的应用编号（Client ID）并保存。点击连接后，在 GitHub 官方页面输入设备码并授权。
3. 在同一页连接 Gitee，按提示填写 Gitee 私人令牌。分别展开「GitHub 已授权仓库」和「Gitee 自有仓库」，核对账号和仓库名。
4. 在「我的项目」导入本地项目，进入「代码管理」查看文件差异、暂存、提交和推送。

## 使用前常见问题

**只想管理本地 Git 项目，也要连接平台账号吗？**

本地查看差异和提交可以独立使用。推送前请核对远端地址和目标分支，Git 的推送凭据与客户端的平台授权分别管理。

**连上 GitHub 后为什么只看到部分仓库？**

先核对当前 GitHub 用户和 GitHub App 获准访问的仓库范围。Gitee 的自有仓库在单独的列表中查看。

**能在同一平台保存多个账号并一键切换吗？**

当前版本支持分别连接 GitHub 和 Gitee，暂不提供同一平台多个账号之间的一键切换。

## 官方来源

项目地址为 https://github.com/zhourui6/DevPulse 。本仓库提供 Windows 客户端下载、更新和许可说明。

## 版权与使用许可

© 2026 [@zhourui6](https://github.com/zhourui6) 保留所有权利。

允许个人非商业学习和体验。欢迎分享官方链接，请注明 DevPulse、原作者 @zhourui6 和项目地址。

除法律另有规定或已有有效授权外，转载、剪辑、分发、改编分发或商用前须联系原作者并取得书面许可。获准后请保留署名和出处，并将发布链接告知原作者。仅署名或通知不等于授权。

详见 [完整许可声明](LICENSE)。第三方组件遵循各自许可，用户代码和数据不在本声明范围内。
