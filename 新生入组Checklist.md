# 新生入组 Checklist

第一次加入实验室仓库，按顺序完成以下 6 步，全部约 15 分钟。完成后即可按《学生上手说明》开始日常提交。

## ① 注册 GitHub 账号（5 分钟）

- 打开 https://github.com → Sign up；
- 用户名建议用姓名拼音（如 `wanhao` 或 `wanhao-uav`），好认且专业；
- 邮箱建议用学校邮箱。

## ② 把用户名报给老师（1 分钟）

- 将你的 GitHub 用户名发给老师；
- 老师会在仓库 Settings → Collaborators 中向你发出邀请；
- 在邮箱或 GitHub 通知中**接受邀请**（不接受无法推送）。

## ③ 确认本机有 Git（1 分钟）

- macOS：系统自带，终端输入 `git --version` 有版本号即可；
- Windows：到 https://git-scm.com 下载安装 Git for Windows，之后用 **Git Bash** 执行命令。

## ④ 生成 SSH 密钥（2 分钟）

终端（或 Git Bash）执行，引号内换成**学生本人的邮箱**（仅作标签，不要求与 GitHub 注册邮箱一致）：

```bash
ssh-keygen -t ed25519 -C "学生本人的邮箱"
```

- 出现 `Enter file in which to save the key` → **直接回车**（用默认位置）；
- 出现 `Enter passphrase` → 可直回车跳过（或设一个密码，更安全）；
- 查看并复制公钥：

```bash
# macOS / Linux
cat ~/.ssh/id_ed25519.pub

# Windows Git Bash
cat ~/.ssh/id_ed25519.pub
```

复制输出的**一整行**（以 `ssh-ed25519` 开头、你的邮箱结尾）。

## ⑤ 把公钥添加到自己的 GitHub 账号（2 分钟）

- 打开 GitHub → 右上角头像 → **Settings** → **SSH and GPG keys** → **New SSH key**；
- Title 随意（如 `my-laptop`），Key 框里粘贴第 ④ 步复制的整行公钥；
- 点 **Add SSH key** 保存。

## ⑥ 验证连接并克隆仓库（3 分钟）

```bash
# 验证（首次会问 yes/no，输入 yes；看到 "Hi 你的用户名!" 即成功）
ssh -T git@github.com

# 克隆仓库
git clone git@github.com:liuhuan0204/intelligent-computing-lab.git
```

---

✅ 全部完成后，阅读仓库里的《学生上手说明》，向 `progress/你的目录/` 提交第一份进展报告，并更新看板中你自己那一行。

遇到问题：截图报错信息发给老师，不要反复重试或强行操作。
