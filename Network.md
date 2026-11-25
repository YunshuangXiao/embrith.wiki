<html><head></head><body><h1>网络</h1>
<p>入口: 设置 &gt; 网络. 页面分两组: <strong>无线连接</strong> 和 <strong>网络服务</strong>.</p>
<p><a href="https://raw.githubusercontent.com/yunshuangxiao/embrith/main/gh-pages/refs/shots/cn/settings_network.png">网络设置</a></p>
<h2>概念</h2>
<p>Wi-Fi 和蓝牙属于 Kindle, 安卓容器里看到的网络 (eth0, 称"本机网络") 由 Kindle 的 Wi-Fi 转发出去.</p>
<h2>Wi-Fi</h2>
<ol>
<li>设置 &gt; 网络 &gt; 无线连接, 打开 Wi-Fi.</li>
<li>点 "选择 Wi-Fi 网络", 列表来自 Kindle 最近一次扫描, 点 "刷新" 重新扫描.</li>
<li>点已保存的网络直接连接.</li>
</ol>
<p>注意:</p>
<ul>
<li>默认只能连接 Kindle 里已保存的网络. 新网络先在 Kindle 自己的设置里连接一次.</li>
<li>或打开 "允许输入 Wi-Fi 密码": 打开前会弹安全说明, 确认后, 点未保存的加密网络即可输入密码加入. 密码 8 到 63 个字符, 不能含引号和反斜杠. 密码会以明文写入控制目录的临时文件 (仅文件所有者可读, Kindle 侧读取后立即删除) ❓.</li>
<li>不支持企业网络.</li>
<li>Kindle 保存的网络信息含明文密码, 发送日志或截图前请先去掉.</li>
</ul>
<h2>蓝牙</h2>
<p>打开蓝牙后点 "选择蓝牙设备", 只列出已配对设备, 点击连接或断开. 新设备先在 Kindle 自己的设置里配对一次.</p>
<h2>DNS (本机网络)</h2>
<p>设置 &gt; 网络 &gt; 网络服务 &gt; 本机网络:</p>
<ul>
<li>显示容器网卡状态和地址.</li>
<li>DNS 服务器预设: 自动 (默认), 阿里 223.5.5.5, 腾讯 119.29.29.29, 谷歌 8.8.8.8, 自定义 (1 到 3 个 IPv4, 空格或逗号分隔).</li>
<li>提示 "没有这个网卡" 表示 Kindle 侧没有提供网络 (缺少 bin/slirp4netns).</li>
<li>DNS 设置尚未上机验证 ❓.</li>
</ul>
<h2>SSH 与 SFTP</h2>
<p>入口: 设置 &gt; 网络 &gt; 网络服务 &gt; SSH 远程登录. 内置 dropbear 提供 SSH, OpenSSH 的 sftp-server 提供 SFTP.</p>
<ul>
<li>来源与端口: Embrith 与 KOReader 两个来源可同时开启, 端口不能相同; 改端口时运行中的会自动重启. Embrith 来源默认端口 2222, 用户 root.</li>
<li>登录方式:</li>
</ul>

来源 | 可选方式
-- | --
Embrith | 密钥文件 / 密码 (可自定义, 留空为 Kindle root 密码) / 不使用密码
KOReader | 密钥文件 / 系统密码 (Kindle root) / 不使用密码


<ul>
<li>密钥文件: 把电脑公钥 (如 id_ed25519.pub) 复制为 Kindle 的 /mnt/us/.ssh/authorized_keys (或 embrith/ssh/); KOReader 来源放到 /mnt/us/koreader/settings/SSH/authorized_keys. 没有公钥文件时切换会提示将无法登录.</li>
<li>自定义密码至少 4 位, 只以哈希保存.</li>
<li>"不使用密码": 同一网络的任何人都能以 root 登录, 只建议在自己的网络里临时使用.</li>
<li>页面显示 Kindle 的 IP 和连接命令. 关闭只停监听, 已连接的会话保留; 可清理不活动的会话.</li>
<li>来源优先级: Embrith 内置 dropbear, KOReader, Kindle 自带. 自定义密码和免密只对内置 dropbear 有效.</li>
<li>不启动安卓时: 在 Kindle 书库里运行 Booklet 的 SSH 书目也能开关 SSH.</li>
</ul>
<p>连接示例:</p>
<pre><code>ssh -p 2222 root@&lt;Kindle-IP&gt;
sftp -P 2222 root@&lt;Kindle-IP&gt;
</code></pre>
<p>如果电脑提示 REMOTE HOST IDENTIFICATION HAS CHANGED, 在电脑上对该地址执行 <code>ssh-keygen -R</code> 清除旧记录.</p>
<p><a href="https://raw.githubusercontent.com/yunshuangxiao/embrith/main/gh-pages/refs/shots/cn/network_ssh.png">SSH 页面</a></p>
<h2>MTP (USB 传文件)</h2>
<ol>
<li>用 USB 线连接电脑, Embrith 显示 "USB 已连接" 页.</li>
<li>电脑通过 MTP 访问 Kindle 存储, 可传输文件.</li>
<li>传输完成点 "弹出连接" (或直接拔线) 恢复使用.</li>
</ol>
<p>注意: MTP 连接期间 Embrith 读不到 Kindle 数据; 不要修改, 移动或删除 system 文件夹里的任何内容.</p>
<p><a href="https://raw.githubusercontent.com/yunshuangxiao/embrith/main/gh-pages/refs/shots/cn/net_mtp.png">MTP</a></p>
<h2>相关快捷方式</h2>
<ul>
<li>Wi-Fi, 蓝牙, 飞行模式开关在下拉面板的控制区 (左边固定方框: 飞行模式, Wi-Fi, 蓝牙, 反色).</li>
<li>手势和快捷按钮里有 "Wi-Fi 开关" 动作, 见 [[主页, 设置与自定义|Home-and-Customization]].</li>
</ul></body></html># 网络

入口: 设置 > 网络. 页面分两组: **无线连接** 和 **网络服务**.

![[网络设置](https://raw.githubusercontent.com/yunshuangxiao/embrith/main/gh-pages/refs/shots/cn/settings_network.png)](https://raw.githubusercontent.com/yunshuangxiao/embrith/main/gh-pages/refs/shots/cn/settings_network.png)

## 概念

Wi-Fi 和蓝牙属于 Kindle, 安卓容器里看到的网络 (eth0, 称"本机网络") 由 Kindle 的 Wi-Fi 转发出去.

## Wi-Fi

1. 设置 > 网络 > 无线连接, 打开 Wi-Fi.
2. 点 "选择 Wi-Fi 网络", 列表来自 Kindle 最近一次扫描, 点 "刷新" 重新扫描.
3. 点已保存的网络直接连接.

注意:

- 默认只能连接 Kindle 里已保存的网络. 新网络先在 Kindle 自己的设置里连接一次.
- 或打开 "允许输入 Wi-Fi 密码": 打开前会弹安全说明, 确认后, 点未保存的加密网络即可输入密码加入. 密码 8 到 63 个字符, 不能含引号和反斜杠. 密码会以明文写入控制目录的临时文件 (仅文件所有者可读, Kindle 侧读取后立即删除) ❓.
- 不支持企业网络.
- Kindle 保存的网络信息含明文密码, 发送日志或截图前请先去掉.

## 蓝牙

打开蓝牙后点 "选择蓝牙设备", 只列出已配对设备, 点击连接或断开. 新设备先在 Kindle 自己的设置里配对一次.

## DNS (本机网络)

设置 > 网络 > 网络服务 > 本机网络:

- 显示容器网卡状态和地址.
- DNS 服务器预设: 自动 (默认), 阿里 223.5.5.5, 腾讯 119.29.29.29, 谷歌 8.8.8.8, 自定义 (1 到 3 个 IPv4, 空格或逗号分隔).
- 提示 "没有这个网卡" 表示 Kindle 侧没有提供网络 (缺少 bin/slirp4netns).
- DNS 设置尚未上机验证 ❓.

## SSH 与 SFTP

入口: 设置 > 网络 > 网络服务 > SSH 远程登录. 内置 dropbear 提供 SSH, OpenSSH 的 sftp-server 提供 SFTP.

- 来源与端口: Embrith 与 KOReader 两个来源可同时开启, 端口不能相同; 改端口时运行中的会自动重启. Embrith 来源默认端口 2222, 用户 root.
- 登录方式:

| 来源 | 可选方式 |
|---|---|
| Embrith | 密钥文件 / 密码 (可自定义, 留空为 Kindle root 密码) / 不使用密码 |
| KOReader | 密钥文件 / 系统密码 (Kindle root) / 不使用密码 |

- 密钥文件: 把电脑公钥 (如 id_ed25519.pub) 复制为 Kindle 的 /mnt/us/.ssh/authorized_keys (或 embrith/ssh/); KOReader 来源放到 /mnt/us/koreader/settings/SSH/authorized_keys. 没有公钥文件时切换会提示将无法登录.
- 自定义密码至少 4 位, 只以哈希保存.
- "不使用密码": 同一网络的任何人都能以 root 登录, 只建议在自己的网络里临时使用.
- 页面显示 Kindle 的 IP 和连接命令. 关闭只停监听, 已连接的会话保留; 可清理不活动的会话.
- 来源优先级: Embrith 内置 dropbear, KOReader, Kindle 自带. 自定义密码和免密只对内置 dropbear 有效.
- 不启动安卓时: 在 Kindle 书库里运行 Booklet 的 SSH 书目也能开关 SSH.

连接示例:

```
ssh -p 2222 root@<Kindle-IP>
sftp -P 2222 root@<Kindle-IP>
```

如果电脑提示 REMOTE HOST IDENTIFICATION HAS CHANGED, 在电脑上对该地址执行 `ssh-keygen -R` 清除旧记录.

![[SSH 页面](https://raw.githubusercontent.com/yunshuangxiao/embrith/main/gh-pages/refs/shots/cn/network_ssh.png)](https://raw.githubusercontent.com/yunshuangxiao/embrith/main/gh-pages/refs/shots/cn/network_ssh.png)

## MTP (USB 传文件)

1. 用 USB 线连接电脑, Embrith 显示 "USB 已连接" 页.
2. 电脑通过 [MTP](https://raw.githubusercontent.com/yunshuangxiao/embrith/main/gh-pages/refs/shots/cn/net_mtp.png) 访问 Kindle 存储, 可传输文件.
3. 传输完成点 "弹出连接" (或直接拔线) 恢复使用.

注意: MTP 连接期间 Embrith 读不到 Kindle 数据; 不要修改, 移动或删除 system 文件夹里的任何内容.

![MTP](https://raw.githubusercontent.com/yunshuangxiao/embrith/main/gh-pages/refs/shots/cn/net_mtp.png)

## 相关快捷方式

- Wi-Fi, 蓝牙, 飞行模式开关在下拉面板的控制区 (左边固定方框: 飞行模式, Wi-Fi, 蓝牙, 反色).
- 手势和快捷按钮里有 "Wi-Fi 开关" 动作, 见 [[主页, 设置与自定义|Home-and-Customization]].