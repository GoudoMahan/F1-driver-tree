# F1 车手实力关系树

公开页面：https://goudomahan.github.io/F1-driver-tree/

本仓库只保存构建产物 `index.html`。页面为单文件应用，样式、脚本、比较数据和车手照片均已内嵌，可离线打开。源项目、生成脚本和原始数据不在本仓库。

更新方式：在源项目中运行 `python build.py`，通过浏览器测试后，把生成的 `车手关系图.html` 复制为本仓库的 `index.html`，提交并推送 `main`。GitHub Pages 使用 `main` 分支根目录构建，`.nojekyll` 需保留。

数据来源：Jolpica F1（https://api.jolpi.ca）。车手照片来自 Wikipedia / Wikimedia Commons，各图片权利归原作者。首页比赛照片：Pedro Mendes / pedrik，2018 Austrian Grand Prix start，CC BY 2.0。
