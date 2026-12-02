# Contributing and public content / 贡献与公开边界

## Public / 可公开

Keep reusable code and tests, synthetic examples, user guides, reviewed technical
validation, and asset provenance. Start from the [documentation index](docs/README.md).
The repository-owned [download skill](.agents/skills/aef-grits-download/SKILL.md)
and [AGENTS.md](AGENTS.md) are intentional public instructions, not private agent state.

公开保留可复用代码、合成输入测试、用户指南、经过脱敏的验证记录与资源来源。
仓库自带下载 skill 和 AGENTS.md 是公开使用说明；不要把整个 `.agents/` 一律忽略。

## Private / 私有

- Keep implementation plans, machine incident reports, raw logs, acceptance
  screenshots, agent conversations, backups, and research inputs outside this
  repository. A committed `archive/` is still public.
- Store runtime configuration in ignored `configs/local/`. Keep credentials in
  the execution user's credential store or environment. Public examples use
  `YOUR_GEE_PROJECT`, relative paths, and synthetic identities.
- Do not publish personal email addresses, real Project IDs, SSH identities,
  home directories, tokens, OAuth secrets, or private study locations. Review
  issue text, screenshots, package contents and metadata as well as source code.
- Use the GitHub no-reply identity for commits. Ignore rules do not remove
  already-tracked files or scrub history.

实施计划、机器故障记录、原始日志、验收截图、代理对话、备份和研究输入在仓库外保存。
本机配置放入被忽略的 `configs/local/`；真实 Project、SSH 身份和凭据不进入示例。
Git 提交使用 no-reply 邮箱；发布前同时检查源码、文档、截图、Issue 和构建包。

## Archive or remove / 归档与删除

Archive unique internal evidence privately and verify the copy before removing
its public counterpart. Delete obsolete duplicates or reproducible output only
after confirming that no unique evidence is lost. Keep useful public validation
in `docs/validation/`, with its date, tested version and limitations.

独有内部证据先归档并核验，再移出公开目录。只有确定可再生成或已有可靠副本，才删除
重复件与构建产物；有科学价值的验证保留在 `docs/validation/`，明确日期、版本和范围。

The existing publication checks run with:

```bash
python -m pytest tests/test_repository_privacy.py tests/test_gitignore.py --basetemp .test-tmp/publication -p no:cacheprovider
```

Historical commits, tags and forks need a separate cleanup decision. A normal
file deletion does not erase them. Credentials that were actually exposed must
be revoked or rotated. Do not reintroduce a previously removed private file with
`git add -f`.

历史提交、标签和 fork 需单独处理，普通删除不能清除它们；真实凭据泄露时先撤销或轮换。
不要用 `git add -f` 把已移出的私有文件重新提交。
