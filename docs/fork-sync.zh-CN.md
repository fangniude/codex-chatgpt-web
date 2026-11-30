# 个人 Fork：保存改动并同步源项目

本文说明如何把个人改动保存在自己的 GitHub Fork 中，并定期合并源项目的新提交。

## 当前仓库配置

| 名称 | 仓库或分支 | 用途 |
| --- | --- | --- |
| `origin` | `fangniude/codex-chatgpt-web` | 你的 GitHub Fork；保存个人分支 |
| `upstream` | `miuuyy/codex-chatgpt-web` | 原作者的源项目；只获取，不推送 |
| `main` | 跟随 `origin/main` | 源项目镜像，不放个人改动 |
| `personal/main` | 跟随 `origin/personal/main` | 日常使用的整合分支 |
| `codex/fix-browser-smoke` | `origin/codex/fix-browser-smoke` | 冒烟测试修复，可单独提给源项目 |
| `custom/launcher-start` | `origin/custom/launcher-start` | 个人的 `launcher:start` 命令修改 |

`upstream` 的推送地址已设为 `DISABLED`，可以避免误把个人提交推到原作者仓库。不要将个人代码直接提交到 `main`。

## 日常开发个人改动

从最新的整合分支创建一个主题分支：

```bash
cd /Users/lewis/github/codex-chatgpt-web
git switch personal/main
git pull --ff-only origin personal/main
git switch -c custom/my-change
```

完成后只提交相关文件，再推送主题分支：

```bash
git add <相关文件>
git commit -m "custom: describe my change"
git push -u origin custom/my-change
```

确认改动后，将主题分支合入个人整合分支并推送：

```bash
git switch personal/main
git merge --no-ff custom/my-change
git push origin personal/main
```

可独立贡献给源项目的 Bug 修复，继续放在单独的 `fix/...` 或 `codex/...` 分支；个人定制不要混进准备提给源项目的修复分支。

## 定期同步源项目

建议在源项目发布重要版本时，或每月检查一次。同步前先提交或推送正在进行的工作，并确认工作区干净：

```bash
git status --short --branch
git fetch origin
git fetch upstream
```

先更新 `main` 镜像。`--ff-only` 会在历史分叉时停止，不会改写提交：

```bash
git switch main
git merge --ff-only origin/main
git merge --ff-only upstream/main
git push origin main
```

再把新的源项目提交合入个人整合分支：

```bash
git switch personal/main
git merge --no-ff main -m "Merge upstream main into personal/main"
```

如果还有尚未合入的个人主题分支，也在这里逐个合入：

```bash
git merge --no-ff custom/my-change
```

完成冲突处理和验证后推送：

```bash
# 按项目说明运行相关测试和类型检查
git status --short
git push origin personal/main
```

## 遇到冲突时

1. 查看 `git status`，逐个解决冲突文件；保留上游改进和需要继续维护的个人行为。
2. 运行相关测试、类型检查，并检查最终差异。
3. 使用 `git add <已解决的文件>` 标记解决完成，再提交合并结果并推送。
4. 如果暂时不想继续这次合并，在确认合并前工作区干净的前提下运行 `git merge --abort`。

如果 `git merge --ff-only upstream/main` 因分叉而停止，不要使用 `reset --hard` 或强制推送。先确认 `origin/main` 是否意外包含个人提交；个人提交应放在主题分支或 `personal/main`。

## 当前保存位置

本次设置已经把冒烟修复和 `launcher:start` 定制分别推送到 `origin`。`personal/main` 包含二者的整合提交；每次同步源项目后，这也是推荐继续使用和更新的分支。
