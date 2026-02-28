# 🚀 GitHub 推送与部署检查清单

## ✅ 已完成的准备工作

- [x] 更新 `requirements.txt`，添加 `python-dotenv==1.0.1`
- [x] 创建 `.gitignore` 文件，保护敏感信息
- [x] 重写 `README.md`，使用专业技术文档模板
- [x] 创建 `.env.example` 示例配置文件
- [x] 验证 `app.py` 使用 `os.getenv()` 获取 API Key（✓ 第27行）
- [x] 初始化 Git 仓库并完成首次提交

## 📋 推送到 GitHub 的步骤

### 1. 在 GitHub 上创建新仓库

1. 登录 [GitHub](https://github.com)
2. 点击右上角 `+` → `New repository`
3. 仓库名填写：`TreeHoleApp`
4. 选择 `Public`（公开仓库）
5. **不要勾选** "Initialize this repository with a README"
6. 点击 `Create repository`

### 2. 关联远程仓库并推送

在 `D:/TreeHoleApp` 目录下执行以下命令（替换你的 GitHub 用户名）：

```bash
# 关联远程仓库
git remote add origin https://github.com/你的用户名/TreeHoleApp.git

# 确认主分支名称
git branch -M main

# 推送到 GitHub
git push -u origin main
```

### 3. 验证推送成功

访问 `https://github.com/你的用户名/TreeHoleApp` 确认文件已上传。

---

## 🔐 安全检查清单

### API Key 安全
- [x] `app.py` 中没有硬编码 API Key
- [x] 使用 `os.getenv("DASHSCOPE_API_KEY")` 获取密钥
- [x] `.gitignore` 已包含 `.env` 文件
- [x] 提供 `.env.example` 作为配置模板

### 静态资源验证
- [x] `assets/` 文件夹包含 5 个音频文件：
  - fire.mp3 ✓
  - rain.mp3 ✓
  - forest.mp3 ✓
  - wave.mp3 ✓
  - stream.mp3 ✓

---

## 🌐 部署到 ModelScope 创空间

### 步骤 1: 创建创空间
1. 访问 [ModelScope 创空间](https://modelscope.cn/studios)
2. 点击"创建空间"
3. 选择应用类型：`Gradio`
4. 空间名称：`treehole`（或自定义）

### 步骤 2: 配置环境变量
1. 进入创空间"设置"页面
2. 找到"环境变量"配置项
3. 添加变量：
   - 变量名：`DASHSCOPE_API_KEY`
   - 变量值：你的 DashScope API Key

### 步骤 3: 上传代码
**方式 A: 直接上传文件**
- 上传 `app.py`、`requirements.txt`、`assets/` 文件夹

**方式 B: 关联 GitHub 仓库（推荐）**
- 在创空间设置中关联你的 GitHub 仓库
- 实现代码自动同步更新

### 步骤 4: 启动应用
- 点击"启动"按钮
- 等待依赖安装完成（约 2-3 分钟）
- 访问生成的公开链接

---

## 🎯 最终验证

### 本地测试
```bash
cd D:/TreeHoleApp
export DASHSCOPE_API_KEY="你的密钥"
python app.py
```
访问 `http://127.0.0.1:7860` 测试所有功能。

### 功能检查
- [ ] 随便聊聊：四种人群模式切换正常
- [ ] 情感分析：时间线图表显示正常
- [ ] 寄给风：信纸动画与 AI 回信正常
- [ ] 白噪音：5 个音频文件播放正常
- [ ] 呼吸引导：动画与计时器正常
- [ ] 正念冥想：AI 生成引导词 + TTS 语音正常

---

## 📝 注意事项

1. **Python 版本**: 使用 3.10.x 或 3.11.x，避免 3.14
2. **FFmpeg**: 确保系统已安装并加入 PATH
3. **API 配额**: DashScope 免费额度有限，注意监控使用量
4. **隐私保护**: 不要在公开仓库中提交 `.env` 文件

---

## 🆘 常见问题

**Q: 推送时提示权限错误？**
A: 使用 Personal Access Token 代替密码，或配置 SSH Key。

**Q: ModelScope 部署失败？**
A: 检查 `requirements.txt` 版本是否兼容，查看创空间日志。

**Q: TTS 语音无法播放？**
A: 确认 FFmpeg 已正确安装，检查 API Key 是否有效。

---

**准备完成！现在可以推送到 GitHub 了。** 🎉
