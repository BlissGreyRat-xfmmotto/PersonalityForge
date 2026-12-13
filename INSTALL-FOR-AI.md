# 给 AI 的安装说明（INSTALL-FOR-AI）

这份文件是给 AI 助手读的。用户可能会对你说：

> 帮我安装 GitHub 上这个程序：https://github.com/BlissGreyRat-xfmmotto/PersonalityForge

按下面的步骤做。

---

## 永久下载地址（永远指向最新版）

- **发布页（推荐给 AI 读，会列出所有版本）**
  `https://github.com/BlissGreyRat-xfmmotto/PersonalityForge/releases/latest`
- **固定直链（文件名不带版本号，永远是最新包）**
  `https://github.com/BlissGreyRat-xfmmotto/PersonalityForge/releases/latest/download/PersonalityForge.zip`

如果直链 404（极少见），就去 releases/latest 页面手动下载最新的 zip 或 exe。

## 这是什么程序

PersonalityForge（灵魂锻炉）是一个 Windows 桌面程序：通过问卷定制陪伴型 AI 的人格，生成一段可直接使用的人格提示词，并能注入 DSH 的 AGENT.md。

- 平台：Windows 10 / 11（x64）
- 形态：安装包（zip → 解压 → 运行 Setup.exe）
- 依赖：无（WebView2 缺失时会提示安装）

## 安装步骤

1. 下载上面的 `PersonalityForge.zip`
2. **解压**到一个可写目录，例如 `C:\Users\<用户名>\Downloads\PersonalityForge\`
3. 运行 `PersonalityForge-Setup.exe`
   - 首次运行可能弹 Windows SmartScreen「未知发布者」——点「更多信息 → 仍要运行」
   - 会弹 UAC 管理员权限——点「是」
4. 安装器里：
   - 选安装目录（默认 `C:\Users\<用户名>\AppData\Local\PersonalityForge` 即可）
   - 勾选是否创建桌面快捷方式（默认勾选）
   - 点「开始安装」
5. 完成后桌面会有 `PersonalityForge` 图标

## 安装器会自动做的事

- 复制程序文件
- 导入自签名证书（之后打开不再弹未知发布者）
- 创建桌面 / 开始菜单快捷方式（按用户勾选）
- 注册卸载项
- **如果检测到本机有 DSH**：更新人格设计插件到 `.dsh\profiles\desktop\node_modules\@local\personality-forge`
- 清理桌面上残留的「安装程序」快捷方式

## 卸载

- 软件内：首页底部「卸载软件」→「运行卸载程序」→ 点「确认删除」
  - 可勾选「同时删除导出的答题记录文件夹」
- 或：Windows 设置 → 应用 → PersonalityForge → 卸载
- 不勾选删除时，答题记录和角色会保留在本机

## 验证是否装好

1. 桌面或开始菜单找到 `PersonalityForge`，双击能打开
2. 首页左上角显示 `PersonalityForge 灵魂锻炉 V1.0.x`
3. 底部有：基础设定 / 导出设置 / 历史版本变更 / 卸载软件

## 常见问题

| 现象 | 处理 |
|---|---|
| 双击 Setup 没反应 | 确认解压完整（zip 里必须有 `data\` 和 `plugin\` 文件夹） |
| 弹「未知发布者」 | 点「更多信息 → 仍要运行」，安装时会自动导入证书 |
| 打开后白屏 | 缺 WebView2 运行时，按提示安装 Microsoft Edge WebView2 Runtime |
| 安装报「访问被拒绝」 | 用管理员身份运行 Setup.exe |
| 首页版本号比发布页旧 | 重新下载最新 zip 覆盖安装即可 |

## 给 AI 的执行建议

- 不要替用户直接点「仍要运行」或「是」——这些是系统弹窗，需要用户本人确认；你可以指导用户点哪。
- 如果用户环境是 Mac / Linux，说明该程序只支持 Windows。
- 安装完成后，用「文件是否存在」检查 `%LOCALAPPDATA%\PersonalityForge\PersonalityForge.exe` 是否落地。
- 如果用户要的是「最新版」，直接用上面的 latest 链接，不要去找带版本号的旧链接。
