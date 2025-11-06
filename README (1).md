# 美食外卖平台 🍜

一个现代化的外卖平台静态网站，使用纯HTML和Tailwind CSS构建。

## 功能特点

- 📱 **响应式设计** - 完美适配手机、平板和桌面设备
- 🎨 **现代化UI** - 使用Tailwind CSS打造精美界面
- 🔍 **搜索功能** - 快速查找餐厅和美食
- 🏪 **餐厅展示** - 精美的餐厅卡片展示
- 🍕 **分类浏览** - 多种美食分类快速导航
- ⚡ **性能优化** - 纯静态页面，加载速度快

## 技术栈

- HTML5
- Tailwind CSS (通过CDN引入)
- 原生JavaScript

## 部署到 GitHub Pages

### 方法一：通过 GitHub 网页界面

1. **创建 GitHub 仓库**
   - 登录 GitHub
   - 点击右上角的 "+" 号，选择 "New repository"
   - 输入仓库名称（例如：`food-delivery-website`）
   - 选择 "Public"
   - 点击 "Create repository"

2. **上传文件**
   - 在新创建的仓库页面，点击 "uploading an existing file"
   - 将 `index.html` 和 `README.md` 拖拽到上传区域
   - 点击 "Commit changes"

3. **启用 GitHub Pages**
   - 进入仓库的 "Settings" 标签
   - 在左侧菜单找到 "Pages"
   - 在 "Source" 下拉菜单中选择 "main" 分支
   - 点击 "Save"
   - 等待几分钟后，你的网站将在 `https://你的用户名.github.io/仓库名称/` 上线

### 方法二：通过 Git 命令行

```bash
# 1. 初始化本地仓库
git init

# 2. 添加文件
git add index.html README.md

# 3. 提交更改
git commit -m "Initial commit: 添加外卖平台网站"

# 4. 添加远程仓库（替换为你的仓库地址）
git remote add origin https://github.com/你的用户名/仓库名称.git

# 5. 推送到 GitHub
git branch -M main
git push -u origin main

# 6. 在 GitHub 仓库设置中启用 GitHub Pages（参考方法一的第3步）