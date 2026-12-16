定位管理助手（iPhone 网页版）

重要说明
本项目是网页定位管理工具，可以读取用户授权的真实 GPS、在地图上选点、输入经纬度、保存常用地点并计算距离。它不能修改 iPhone 系统 GPS，也不能让微信或第三方小程序读取虚拟位置。

文件清单
- index.html：应用主体
- manifest.json：添加到主屏幕的应用配置
- sw.js：网页缓存配置
- icon.svg、apple-touch-icon.png：应用图标

纯 iPhone 部署方式（GitHub Pages）
1. 在 Safari 打开 https://github.com/ 并注册/登录账号。
2. 创建 Public 仓库，仓库名填写 location-helper。
3. 下载本 ZIP 后，在 iPhone「文件」App 的“下载项”中点开 ZIP 解压。
4. 进入 GitHub 仓库，选择 Add file -> Upload files。
5. 从“文件”App 选择解压文件夹里的全部文件（不是把 ZIP 本身上传）。上传后点 Commit changes。
6. 在仓库 Settings -> Pages -> Build and deployment 中设置 Source 为 Deploy from a branch，Branch 选 main，目录选 /(root)，保存。
7. 等待部署完成，打开 https://你的GitHub用户名.github.io/location-helper/。
8. 用 Safari 打开网页，点击分享 -> 添加到主屏幕。

定位权限
首次使用请允许 Safari 获取位置。若未弹出权限提示，可检查 iPhone 设置 -> 隐私与安全性 -> 定位服务 -> Safari 网站，并允许定位访问。必须通过 HTTPS 网站打开，直接从“文件”App 打开 HTML 可能无法调用 GPS。

隐私与限制
地点和记录只保存在当前浏览器的 localStorage，不会上传到本项目服务器。清除 Safari 网站数据可能删除本地记录。地图由 OpenStreetMap 提供，需要联网加载。
