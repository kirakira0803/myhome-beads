# 把拼豆图片转换网页放到 GitHub Pages（给其他玩家用）

这个文件夹就是要上传的全部内容：

- `index.html` —— 拼豆图片转图纸工具（单文件，完全在玩家浏览器本地计算，不上传图片）
- `.nojekyll` —— 让 GitHub Pages 原样发布静态文件

## 步骤（浏览器操作，约 3 分钟）

1. 登录 https://github.com ，右上角 **+ → New repository**。
2. Repository name 填一个英文名，例如 **`myhomeai-beads`**；选 **Public**；点 **Create repository**。
3. 在新仓库页面点 **uploading an existing file**（或 Add file → Upload files）。
4. 把本文件夹里的 **`index.html`** 和 **`.nojekyll`** 一起拖进去（`.nojekyll` 是隐藏文件，Windows 资源管理器需打开“显示隐藏的项目”才能看到；没有它一般也能用，可以忽略）。
5. 下方 Commit changes 填 `Add bead pattern converter`，点绿色 **Commit changes**。
6. 仓库顶部 **Settings → Pages**；Build and deployment 的 Source 选 **Deploy from a branch**；Branch 选 **main**，文件夹选 **/(root)**；点 **Save**。
7. 等 1–2 分钟刷新该 Pages 页面，顶部会显示网址，通常是：
   **`https://你的GitHub用户名.github.io/myhomeai-beads/`**
8. 用无痕窗口/手机打开这个网址确认能选图、出预览、复制 `P:` 代码。
9. 把这个网址发给大肥鱼：之后我把它做成地图里的牌子/二维码，或者把入口放在拼豆台附近；玩家打开网址 → 选自己的图 → 复制 `P:...` → 到 VRChat 拼豆台 Save & Load 输入框粘贴 → 点 Load（或底模按钮，按最终实现为准）。

## 说明

- 不要上传世界工程、图片、个人文件，只上传本文件夹里的 `index.html`（和 `.nojekyll`）。
- 这是一个公开静态网页，任何拿到链接的人都能打开；网页本身不会保存或上传玩家选的照片。
- 如果之后要改网页内容，直接在仓库里重新 Upload 覆盖 `index.html` 即可，Pages 自动更新。
