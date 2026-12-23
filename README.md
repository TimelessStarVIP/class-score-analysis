# 班级成绩统计分析系统

纯前端静态网页，所有 Excel 解析、统计分析和图表渲染均在浏览器本地完成，不依赖后端服务器。

## 功能

- 导入学生名单 Excel；
- 一次或多次导入模考成绩 Excel；
- 班级总分前十、单科前三、进步名单和年级基准对比；
- 学生多次成绩趋势、六科雷达图、优劣势诊断和复习建议；
- 手机端表格横向滑动与响应式布局；
- 默认使用浏览器会话存储，可一键清除数据。

## 方式一：GitHub 网页上传

1. 登录 GitHub，新建一个 **Public** 仓库，例如 `score-analysis`。
2. 在仓库中选择 **Add file → Upload files**。
3. 上传本目录中的 `index.html`，提交到 `main` 分支。
4. 进入仓库 **Settings → Pages**。
5. 在 **Build and deployment → Source** 中选择 **Deploy from a branch**。
6. Branch 选择 `main`，目录选择 `/ (root)`，保存。
7. 等待 1–2 分钟，GitHub Pages 会生成访问地址：

```text
https://你的GitHub用户名.github.io/score-analysis/
```

## 方式二：Git 命令行推送

在本目录执行：

```bash
git init
git add .
git commit -m "班级成绩统计分析系统"
git branch -M main
git remote add origin https://github.com/你的用户名/score-analysis.git
git push -u origin main
```

然后按上面的第 4–7 步开启 GitHub Pages。

## 隐私注意事项

- 仓库和 GitHub Pages 是公开访问的，**不要把学生成绩 Excel、JSON 备份或含学生信息的截图上传到仓库**。
- 本项目源码不包含任何真实学生数据。
- 成绩数据只在访问者自己的浏览器中处理；除非访问者主动导出备份，否则不会上传到 GitHub。

## 技术说明

- 单文件 `index.html`，已内联 Excel 解析和图表库，无需安装依赖。
- 支持 `.xlsx`、`.xls` 和 `.csv` 文件。
- 若微信内无法选择文件，请先将 Excel 保存到手机文件应用，或使用系统浏览器打开。
