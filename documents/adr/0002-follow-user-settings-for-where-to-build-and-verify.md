# 0002. ビルドと動作確認をどのマシンで行うかは、このリポジトリで決めず、ユーザー設定に従う

## Status

Accepted (2026-12-19)。[0001](0001-godot-gdscript-steam-desktop-no-backend.md) の Context の「ビルド・描画付きの検証は GitHub Actions で行う」と Consequences の「検証は Linux ランナーで完結し、開発マシンで Godot を起動しなくてよい」を置き換える

## Context

- 0001 (2026-10-05) の Context と AGENTS.md「検証方法」は、開発マシン (macOS) の負荷を避けるため、ビルド・Godot の起動・描画付きの撮影・ブラウザでの動作確認を開発マシンで行わず、GitHub Actions・webtunnel・simtunnel (private なら Devin) で行うと書いていた
- owner は全リポジトリ共通の設定 (`~/.claude/` の CLAUDE.md・rule・skill。以下「ユーザー設定」) で、どのマシンでビルド・テスト・動作確認を行うかを決めている。同じ決まりをユーザー設定とリポジトリの 2 か所に書くと片方だけが古くなり、ほかのリポジトリでは agent が古い方に従って作業が遅れた ( https://github.com/bannzai/castle/issues/4575 )
- owner は 2026-12-19 に「各リポジトリで、ユーザー設定と違うmacOSのポリシーが書いてある場合は削除。特別な理由がある場合はそのまま」「このリポジトリでもユーザー設定を優先すること」と指示した

## Decision

- ビルド・テスト・Godot の起動・撮影・ブラウザでの動作確認をどのマシンで動かすかを、このリポジトリの文書で決めない。ユーザー設定 (`~/.claude/CLAUDE.md`、verify skill の「実行場所の判定」、ゲームのリポジトリの rule `~/.claude/documents/rules/game-repositories-skip-ci-and-noncritical-reviews.md`) に従う
- AGENTS.md の「検証方法」には、このリポジトリに固有の入口 (Makefile の target と成功条件、`ci.yml` の手での起動と run の特定、artifact の取り出し方) と、どのマシンで動かしても要る起動・検査の条件 (`--log-file`・`--quit-after`・ログの検査・`.uid` / `.import` の commit) だけを書く
- レンダラを GL Compatibility にすること (0001 の Decision) は変えない。CI の Xvfb + llvmpipe で描画できることは、GitHub Actions で検証する時の前提として残る

## Consequences

- ユーザー設定の実行場所の決まりが変わっても、このリポジトリの文書を直さなくてよい
- `ci.yml` の手での起動・artifact の取り出し方は、GitHub Actions を使う時の入口として AGENTS.md に残る
