Welcome to the google-access-helper wiki!
Installation Guide
摸蛤被浪卷走 edited this page on 8 Jun · 4 revisions
安装说明
新版Chrome只允许使用Chrome网上应用店中发布的扩展程序，不允许直接安装.crx文件。由于本工具为破解版，无法上传至Chrome网上应用店，但可通过以下途径安装。

方法1：通过开发者模式安装
下载本项目源码，或前往Release页面下载crx文件，将下载得到的zip文件或crx文件解压。
打开 chrome://extensions/
勾选 开发者模式
点击 加载已解压的扩展程序，选择步骤1解压后的目录
缺点： 每次启动Chrome时会弹出以下提示：

2DGdDr.png

忽略此选项，点击右上角的×即可。请始终保持Chrome以开发者模式运行，请勿点击停用按钮，否则Chrome将会自动删除该插件。

方法2：直接安装.crx文件
前往Release页面下载crx文件，然后打开chrome://extensions/，将.crx文件拖拽到Chrome窗口中，此时可能会看到以下错误：

2DHBBa.png

由于Google已禁止从非应用商店途径安装Chrome扩展，该插件会被Chrome禁用。下面我们通过将插件加入白名单的方式启用该插件。首先我们复制该插件的ID，后续步骤将会用到。对于不同平台，白名单的设置方式如下：

Windows （通过组策略添加）
注： 请确保已升级至Windows专业版/企业版/教育版，家庭版没有此功能。

下载 http://dl.google.com/dl/edgedl/chrome/policy/policy_templates.zip，解压后得到policy_templates/windows/adm/zh-CN/chrome.adm。如遇到墙，请自备梯子，或自行百度chrome.adm。
打开组策略：Win+R->gpedit.msc
定位至计算机配置->管理模板，右键选择添加/删除模板，添加步骤2得到的chrome.adm。
定位至计算机配置->管理模板->经典管理模板(ADM)->Google->Google Chrome->扩展程序，右侧双击配置扩展程序白名单，将其状态设置为已启用。点击选项下方要从黑名单中排除的扩展程序ID右侧的显示...按钮，输入插件的ID，点击确定即可。
刷新Chrome页面，将会看到该插件已安装成功。
Windows （通过注册表添加）
打开注册表编辑器：Win+R->regedit
定位至HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Google\Chrome\ExtensionInstallWhitelist。若路径不存在，则右键新建一个项。
在ExtensionInstallWhitelist下面新建一个字符串值，命名为1。若1已存在，则向后顺延至2，以此类推。字符串的值设置为插件的ID。
刷新Chrome页面，将会看到该插件已安装成功。
Mac OS X
打开Finder->应用程序->Google Chrome，右键->显示包内容。

打开Contents/Info.plist。

在图中所示位置添加以下内容：

<key>ExtensionInstallWhitelist</key>
<array>
	<string>请在此添加插件ID</string>
</array>
保存文件。刷新Chrome页面，将会看到该插件已安装成功。