# 30天财务止血与健康重启（iPhone PWA + 私人云同步版）

专为个人自用打造的零依赖静态 H5 / PWA 应用：
- **零外部 CDN**：纯内联 CSS + 原生 JS，打开秒加载，弱网/离线也能记账。
- **iPhone 原生手感**：Safari 添加到主屏幕后全屏运行，自带底部导航栏与安全区适配，自动跟随浅色/深色模式。
- **私人云同步 + 隐私锁**：绑定你自己的 **GitHub 私有 Gist**（别人搜不到、看不到），手机和电脑实时同步；支持开启 **4 位数字 PIN 锁**。

## 部署到 GitHub Pages（免费）
1. 将本目录推送到 GitHub 仓库（例如 `restart-30d`）。
2. 在仓库 **Settings → Pages → Build and deployment** 中选择 `Deploy from a branch` → `main` → `/ (root)`，保存等待约 1 分钟获得 `https://<你的用户名>.github.io/restart-30d/`。
   > 若国内访问 GitHub Pages 偏慢，也可以将同一仓库直接导入 **Cloudflare Pages**（免费），访问更稳更快。

## iPhone 添加到桌面
1. 用 iPhone 自带的 **Safari** 打开你的专属网址。
2. 点击底部中间的 **分享按钮（方框+向上箭头）** → 往下滑点 **「添加到主屏幕」** → 点右上角「添加」。
3. 以后直接从手机桌面图标点开，体验与独立 App 一致。

## 配置私人云同步（仅自己可访问）
1. 登录 GitHub → 打开 `https://github.com/settings/tokens/new`（Classic Token）。
2. Note 填 `restart-30d`，Expiration 选 `No expiration`（或 1 年），**只勾选 `gist` 一项权限**，拉到底部点 `Generate token` 并复制 `ghp_...`。
3. 在手机/电脑打开你的看板 → 点右上角 **「☁️ 云同步 / 隐私锁」** → 粘贴 Token → 点 **「一键连接 / 自动找回云存档」**。
4. 之后每次打卡、记账、还款都会自动同步到你的私有 Gist；换设备或电脑打开时填入同一个 Token 即可自动找回全部数据。
