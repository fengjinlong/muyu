# 静心木鱼

> 心随声寂 · 息随音平

一个专为移动端 H5 设计的电子木鱼解压页面，东方禅意极简风格。单个 HTML 文件，打开即用。

页面只做一件事：敲木鱼。没有名言警句，没有呼吸引导，没有账号和复杂系统，把手感、声音和沉浸感做到位。

在线体验：<https://sunnybox.asia/muyu/>（IP 直连备用：<http://82.156.242.188/muyu/>）

## 特性

- **音、画、触三重反馈**：每次敲击同时产生木质敲击声、视觉动效和 15ms 的短促震动。
- **零外部资源**：音效完全由 Web Audio API 实时合成，没有任何音频文件。
- **高频连击不卡顿**：支持快速连续猛击，不吞音、不破音。
- **两种模式**：手动敲击，或自动敲击（悠缓 1.5s / 适中 1s / 密集 0.5s 三档节奏）。
- **双主题**：默认古墨暗调，一键切换宣纸暖白。
- **本地记忆**：今日功德数、节奏、飘字文案、音效与主题偏好自动保存，跨天自动清零。

## 界面与交互

| 区域 | 内容 |
| --- | --- |
| 顶部 | 标题与副标题、今日功德计数、音效开关、昼夜切换、飘字文案切换（功德 +1 / 烦恼 -1 / 静心 +1 / 压力 -1） |
| 中心 | SVG 绘制的古典木鱼。敲击时先压缩到 92% 再弹性回弹，外圈扩散两道金色涟漪，上方升起并淡出飘字 |
| 中下 | 胶囊式模式切换：手动敲击 / 自动敲击，自动模式下显示三档节奏 |
| 底部 | 「轻触木鱼，息心忘虑」提示与重置今日计数按钮 |

页面为全屏居中布局，禁止滚动。

## 音效合成原理

每次敲击实时创建新的音频节点，播放结束后自动释放，由三层叠加而成：

1. **瞬态撞击层**：三角波基频 800Hz，在 15ms 内滑降至 300Hz，经高通滤波，模拟木槌击中木壳的硬质碰撞。
2. **木体空腔共鸣层**：一小段噪声脉冲激励两路并联带通滤波器（480Hz 与 720Hz，Q 约 9~11），在 0.35s 内指数衰减，形成温润厚实的空腔回响。
3. **低频木腔音**：500Hz 略微下滑到 420Hz 的正弦波，补充厚度。

首次敲击时自动唤醒 `AudioContext`，iOS Safari 另外做了静音解锁，保证首次点击就能出声。

## 手机适配

- 适配刘海屏与底部手势条安全区。
- 禁用双击缩放、长按选中和系统菜单，保证每次点击都能精确触发。
- 敲击响应直接绑定在按下瞬间，没有点击延迟。

## 可定制项

以下内容都在 `muyu.html` 内，直接修改即可：

| 想改什么 | 位置 |
| --- | --- |
| 飘字文案 | `LABELS` |
| 自动节奏档位 | `TEMPOS` |
| 音色（频率、Q 值、衰减时间） | `knock()` |
| 木鱼配色与纹理 | `Muyu` 中的 SVG |
| 主题配色 | `T` 对象 |

## 兼容性说明

- 建议竖屏使用，横屏未做专门适配。
- iOS Safari 不支持网页震动，没有触觉反馈。
- iOS 静音拨片开启时，网页音频会被系统静音，这是系统限制。
- 数据只保存在当前浏览器中，清除站点数据会清零。

## 文件

```text
muyu.html        # 完整页面
robots.txt       # 搜索引擎抓取规则
sitemap.xml      # 站点地图
cover.jpg        # 社交分享预览图（1080×1080 方形，og:image）
server-nginx.conf# 服务器 Nginx 配置副本（HTTP/HTTPS/跳转/子路径）
README.md
```

## 部署

纯静态单文件，无构建步骤：

- **CI/CD**：push 到 `main` 触发 GitHub Actions（`.github/workflows/deploy.yml`），经 SSH 把 `muyu.html` 同步为服务器 `/var/www/muyu/index.html`，并同步 `robots.txt`、`sitemap.xml`。
- **服务器**：`82.156.242.188`（CentOS 7.6，Nginx 1.20.1），子路径 `/muyu/` 对外访问；站点目录 `/var/www/muyu/`。Nginx 配置见 `server-nginx.conf`（线上 `/etc/nginx/conf.d/dsjw.conf`）。
- **Secret**：仓库需配置 Actions Secret `DEPLOY_SSH_KEY`（部署服务器 SSH 私钥），私钥不明文入库。
- 本机修改后也可手动同步：`rsync -avz muyu.html root@82.156.242.188:/var/www/muyu/index.html`。

### HTTPS 证书与安全组

- **证书**：Let's Encrypt（certbot 1.11，webroot 方式），覆盖 `sunnybox.asia`、`www.sunnybox.asia`；证书目录 `/etc/letsencrypt/live/sunnybox.asia/`，有效期约 90 天。
- **自动续期**：`/etc/cron.d/certbot-renew` 每日 03:00 执行 `certbot renew`，续期后 `nginx -s reload`；HTTP-01 挑战走 80 端口，Nginx 已保留 `/.well-known/acme-challenge/` 目录。
- **安全组**：腾讯云安全组已放行 **TCP 80 / 443**；80 域名请求 301 跳转 HTTPS，`www` 在 443 上 301 归一到裸域（与 canonical 一致）。
- **IP 直连**：80 端口保留默认站点供 IP 直接访问，不强制跳转 HTTPS。

## SEO 备注

- 站点域名：`https://sunnybox.asia/muyu/`（子路径部署）；`canonical`、`og:url`、`og:image`、JSON-LD、`robots.txt`、`sitemap.xml` 均已按此地址填写。
- 子路径限制：`robots.txt` / `sitemap.xml` 需在域名根路径下才能被搜索引擎读取，当前挂在 `/muyu/` 下，待域名根路径可调后再归位。
- HTTPS 已正式生效（裸域 + www 均可访问，www 归一到裸域）；做百度流量还需 ICP 备案，之后再到 Google Search Console / 百度搜索资源平台提交站点地图并验证站点。