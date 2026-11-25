<html><head></head><body><h1>Embrith · 余烬</h1>
<p><strong>简体中文</strong> | <a href="https://github.com/yunshuangxiao/embrith/wiki/Home-EN">English</a></p>
<blockquote>
<p>星火未灭, 余烬重生. 项目名来源: Embers and Rebirth.</p>
</blockquote>
<p>Embrith 在越狱的 Kindle 上运行自编译的 Android 7.1.2 容器, 把墨水屏变成可以装 apk, 也能好好读书的安卓设备.</p>
<p>本 wiki 基于 main 4.3.0.</p>
<h2>适用设备</h2>
<ul>
<li>Kindle Paperwhite 6 (MT8512, 32 位 armv7l, 约 980 MB 内存, 1272x1696 灰度墨水屏), <strong>需已越狱</strong></li>
<li>固件 5.20.1</li>
<li>不提供: 音频与视频播放</li>
</ul>
<h2>主要功能</h2>

功能 | 说明
-- | --
安装与运行安卓应用 | 从 Kindle 存储任选 apk 安装; 可选 dex2oat 加快启动; 支持 Chromium 119 网页内核
桌面与个性化 | 应用网格, 组件槽位, 时钟, 壁纸与锁屏, 底部栏页面自选
书库与阅读 | 自带书库和阅读器: txt, epub, mobi, azw, azw3, kfx (无 DRM), cbz, cbt; 不支持 pdf
阅读统计 | 概览, 打卡, 统计 (月历热力图)
网络与连接 | Wi-Fi, 蓝牙, DNS, SSH / SFTP, MTP
触摸与手势 | 固定手势 + 可配置手势, 快捷按钮, 前光与色温滑动调节
显示与刷新 | 局部刷新, 去残影, 反色, 对比度, 抖动, 阅读背景过滤, 系统字体
电源与系统 | 休眠, 睡眠定时器, 重启, 应用管理, 日志, 在线与本地更新


<p>退出: 在安卓桌面点右上角电源按钮选择退出, 或按住左上角 3 秒.</p>
<h2>更多</h2>
<ul>
<li>源码与问题反馈: https://github.com/yunshuangxiao/embrith</li>
<li>许可证: GPL-3.0-or-later</li>
<li>命令行: <code>embrith.sh start|stop|restart|status|log|report [minutes]|shell [cmd]|install &lt;apk&gt;|launch &lt;package&gt;</code> 等</li>
</ul></body></html># Embrith · 余烬

**简体中文** | [[English](https://github.com/yunshuangxiao/embrith/wiki/Home-EN)](https://github.com/yunshuangxiao/embrith/wiki/Home-EN)

> 星火未灭, 余烬重生. 项目名来源: Embers and Rebirth.

Embrith 在越狱的 Kindle 上运行自编译的 Android 7.1.2 容器, 把墨水屏变成可以装 apk, 也能好好读书的安卓设备.

本 wiki 基于 main 4.3.0.

## 适用设备

- Kindle Paperwhite 6 (MT8512, 32 位 armv7l, 约 980 MB 内存, 1272x1696 灰度墨水屏), **需已越狱**
- 固件 5.20.1
- 不提供: 音频与视频播放

## 主要功能

| 功能 | 说明 |
|---|---|
| 安装与运行安卓应用 | 从 Kindle 存储任选 apk 安装; 可选 dex2oat 加快启动; 支持 Chromium 119 网页内核 |
| 桌面与个性化 | 应用网格, 组件槽位, 时钟, 壁纸与锁屏, 底部栏页面自选 |
| 书库与阅读 | 自带书库和阅读器: txt, epub, mobi, azw, azw3, kfx (无 DRM), cbz, cbt; 不支持 pdf |
| 阅读统计 | 概览, 打卡, 统计 (月历热力图) |
| 网络与连接 | Wi-Fi, 蓝牙, DNS, SSH / SFTP, MTP |
| 触摸与手势 | 固定手势 + 可配置手势, 快捷按钮, 前光与色温滑动调节 |
| 显示与刷新 | 局部刷新, 去残影, 反色, 对比度, 抖动, 阅读背景过滤, 系统字体 |
| 电源与系统 | 休眠, 睡眠定时器, 重启, 应用管理, 日志, 在线与本地更新 |

## 使用指南

- [[网络](https://github.com/yunshuangxiao/embrith/wiki/Network)](https://github.com/yunshuangxiao/embrith/wiki/Network): Wi-Fi, 蓝牙, DNS, SSH / SFTP, MTP
- [[主页, 设置与自定义](https://github.com/yunshuangxiao/embrith/wiki/Home-and-Customization)](https://github.com/yunshuangxiao/embrith/wiki/Home-and-Customization): 底部栏, 桌面组件槽位, 壁纸与锁屏, 设置页结构
- [[书库](https://github.com/yunshuangxiao/embrith/wiki/Library)](https://github.com/yunshuangxiao/embrith/wiki/Library): 添加书籍文件夹, 浏览, 排序分组, 书籍属性
- [[阅读统计](https://github.com/yunshuangxiao/embrith/wiki/Reading-Stats)](https://github.com/yunshuangxiao/embrith/wiki/Reading-Stats): 概览, 打卡, 统计, 目标设置

## 安装

1. 把发布包内容 (src/) 复制到 Kindle 的 /mnt/us/embrith/src/.
2. 把 documents/ 里的脚本复制到 /mnt/us/documents/.
3. 在 Kindle 书库里运行 "Embrith Starter", 它会把通过校验的安装包装到 /mnt/us/system/embrith/ (保留上一版用于回滚), 然后启动安卓.

## 固定手势

| 手势 | 动作 |
|---|---|
| 顶边右半下滑 | 下拉面板 |
| 底边左半上滑 | 回到桌面 |
| 底边右半上滑 | 返回 |
| 按住左上角 3 秒 | 弹出菜单: 重启 Embrith, 退出 Embrith, 重启 Kindle |
| 两指同时按对角 | 截图 |

退出: 在安卓桌面点右上角电源按钮选择退出, 或按住左上角 3 秒.

## 更多

- 源码与问题反馈: https://github.com/yunshuangxiao/embrith
- 许可证: GPL-3.0-or-later
- 命令行: `embrith.sh start|stop|restart|status|log|report [minutes]|shell [cmd]|install <apk>|launch <package>` 等