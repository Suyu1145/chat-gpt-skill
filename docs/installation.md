# 在多台电脑上使用

GitHub 管理源文件。每台电脑分别配置一次，本地 Codex 才能发现这些技能。此过程不会将技能上传到 ChatGPT 的技能管理页。

## macOS、Linux 和 WSL

在希望长期保存仓库的位置执行。已有克隆时直接进入该目录。可将循环中的名称缩减为需要的技能。

```sh
git clone https://github.com/Suyu1145/chat-gpt-skill.git
cd chat-gpt-skill
mkdir -p "$HOME/.agents/skills"
for name in academic-writing literature-review spss-analysis mplus-sem; do
  src="$PWD/skills/$name"
  dest="$HOME/.agents/skills/$name"
  if [ ! -f "$src/SKILL.md" ]; then
    echo "找不到 $src/SKILL.md"
  elif [ -e "$dest" ] || [ -L "$dest" ]; then
    echo "保留已有路径 $dest"
  else
    ln -s "$src" "$dest"
  fi
done
```

在新会话输入 `$academic-writing` 检查可选项。若未显示，检查链接路径并重启 Codex。只希望某个项目使用时，将目标目录换成该项目根目录下的 `.agents/skills`，避免重复安装。

## 更新与迁移

在每台电脑的仓库目录中执行 `git pull --ff-only`。链接指向当前克隆，移动克隆后需要重新建立链接。若快进失败，先检查本地改动。只有已提交并推送的变更才可由其他设备拉取。

Windows 原生环境也可以手动复制所需技能的整个目录到 `%USERPROFILE%\.agents\skills\`。手动复制的版本需要在更新后重新复制，请先保留个人修改。

[Codex 技能发现规则](https://developers.openai.com/codex/skills/)
