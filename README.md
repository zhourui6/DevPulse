# DevPulse · GitHub 与 Gitee 账号管理工具

在一个 Windows 窗口里查看 GitHub 和 Gitee 仓库。打开本地项目，左右对照每一行改动，选好文件再提交。**本地提交不会自动推送。**

<a href="https://github.com/zhourui6/DevPulse/releases/download/v0.7.105/DevPulse-0.7.105-win-x64.zip"><img src="assets/download.svg" alt="直接下载 DevPulse 0.7.105 Windows x64 压缩包" width="254" height="48" align="middle"></a>　[最新版本与更新说明](https://github.com/zhourui6/DevPulse/releases/latest)　·　[作者 @zhourui6](https://github.com/zhourui6)

![DevPulse 工作首页，松间笔记项目有两个文件变更，可直接查看并保存改动](assets/home.png)

## 改了两个文件，这次只想提交一个

笔记设置已经改好，使用说明还没写完。在「代码管理」里，点击 `settings.js` 旁的「暂存」，写好说明，核对清单后提交。`tips.md` 会留在工作区，下次接着写。

![在 0.7.90 中查看差异、暂存一个文件、填写说明、核对清单并提交，另一个文件仍未暂存](assets/commit.gif)

[查看静态差异图](assets/diff.png)　·　选错文件时，点「取消暂存」即可保留改动并移出本次提交。

## 第一次使用

1. **解压后打开。** 完整解压 ZIP，保留同目录的文件夹，运行 `DevPulse.exe`。本地代码管理需要 [Git for Windows](https://git-scm.com/download/win)。
2. **先试一个本地项目。** 在「我的项目」导入已有 Git 仓库，进入「代码管理」查看文件差异。只在本机查看和提交可以跳过账号连接。
3. **按需连接平台。** 打开「账号与设置」，分别连接 GitHub 和 Gitee。展开「GitHub 已授权仓库」或「Gitee 自有仓库」，核对登录身份和项目。

![账号与设置页面中的 GitHub 和 Gitee 连接入口，以及可选的 AI 模型设置](assets/accounts.png)

<details>
<summary><strong>怎样连接 GitHub 或 Gitee？</strong></summary>

- **GitHub**　如果显示「待配置」，先保存已启用设备授权的 GitHub App 应用编号（Client ID）。点击连接后，在 GitHub 官方页面输入设备码并授权。只看到部分仓库时，请核对当前账号和应用获准访问的仓库范围。
- **Gitee**　在客户端按提示填写 Gitee 私人令牌。请勿把令牌写入项目文件或公开留言。
- 当前支持分别连接两个平台，暂不支持在同一平台的多个账号之间一键切换。

</details>

<details>
<summary><strong>提交后，为什么网页上还看不到改动？</strong></summary>

本地提交只创建一个本机版本。要更新线上仓库，请先确认远端地址和目标分支，再推送。Git 推送凭据与客户端的平台授权分别管理。

</details>

[下载 Windows x64 版](https://github.com/zhourui6/DevPulse/releases/download/v0.7.105/DevPulse-0.7.105-win-x64.zip)　·　[历次发布](https://github.com/zhourui6/DevPulse/releases)　·　[官方仓库](https://github.com/zhourui6/DevPulse)

本仓库提供 Windows 客户端下载、更新和许可说明。截图与动图取自 0.7.90 版和独立的本地 Git 测试仓库。

## 版权与使用许可

© 2026 [@zhourui6](https://github.com/zhourui6) 保留所有权利。

允许个人非商业学习和体验。欢迎分享官方链接，请注明 DevPulse、原作者 @zhourui6 和项目地址。

除法律另有规定或已有有效授权外，转载、剪辑、分发、改编分发或商用前须联系原作者并取得书面许可。获准后请保留署名和出处，并将发布链接告知原作者。仅署名或通知不等于授权。

详见 [完整许可声明](LICENSE)。第三方组件遵循各自许可，用户代码和数据不在本声明范围内。
