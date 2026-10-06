---
name: pull-skills
description: ~/.claude/skills/ にインストール済みの uga-skills 組織のスキル（`.github` 自身を含む）を、すべて `git pull --ff-only` で最新化する。ユーザーが「スキルをpullして」「スキルを最新化して」「uga-skillsを更新して」「スキルを同期して」など、手元のスキルを本家に追従させたい場合に使う。
---

# pull-skills

`~/.claude/skills/` 配下の、`origin` が `uga-skills/` 組織を指す git リポジトリをすべて `git pull --ff-only` する。

## 手順

### 1. 対象の列挙と pull

`origin` の URL に `uga-skills/` を含むものだけを対象にする。git 管理外のディレクトリ（例: `synced/`）や他組織のクローンは触らない。`.github` はドット始まりでグロブに掛からないため明示的に加える。

`--ff-only` を使う理由: マージコミットやリベースを勝手に作らず、履歴が分岐していたら失敗させてユーザーに判断を委ねるため。

```bash
for d in ~/.claude/skills/*/ ~/.claude/skills/.github/; do
  [ -e "$d/.git" ] || continue
  url=$(git -C "$d" remote get-url origin 2>/dev/null) || continue
  case "$url" in *uga-skills/*) ;; *) continue ;; esac
  echo "=== $(basename "$d")"
  git -C "$d" pull --ff-only 2>&1 | tail -3
  git -C "$d" status -sb | head -1
  [ -n "$(git -C "$d" status --porcelain)" ] && echo "(dirty)"
done
```

- シンボリックリンク（`~/.agent/skills/` への共有構成）でも `git -C` はリンク先を辿るためそのまま動く。
- 作業ツリーに未コミット変更があっても `pull --ff-only` 自体は実行してよい（競合する場合のみ git が中断する）。ただし stash / reset / checkout などで変更を退避・破棄しないこと。

### 2. 未インストールのスキルの確認（報告のみ）

`gh` が使える場合のみ、組織の全リポジトリと手元のインストール状況を突き合わせる。**clone はしない**（インストールの可否はユーザーが決める）。

```bash
gh repo list uga-skills --json name --limit 100 --jq '.[].name'
```

### 3. 報告

リポジトリごとに次を表で示す。

| リポジトリ | 結果（更新あり / 最新 / 失敗） | ahead/behind | dirty |

- 失敗したものは、`git pull` の出力をそのまま添えて原因（分岐・競合・ネットワーク等）を示す。原因が出力から確定できない場合は推測と明記する。
- 未インストールのスキルがあれば名前を列挙し、clone コマンドは提示のみにとどめる。
- SKILL.md が更新されたスキルがあれば、その旨も一言添える（反映は次回の発火から）。

## 注意

- 各スキル内の `sources/`（仕様書の clone 等）は対象外。それらはスキル自身の手順で更新される。
- `.github` リポジトリの `sources/skills`（`anthropics/skills`）も対象外（`uga-skills/` ではないため）。
- `git push` は行わない。
