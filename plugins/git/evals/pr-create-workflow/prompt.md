---
description: pr-create が未コミットの変更の有無に応じて選ぶ手順を検証する
tags: [pr-create, pr-create-workflow]
max_turns: 6
timeout_seconds: 120
allowed_tools: [Read, Glob, Grep, Skill]
---

`git:pr-create` スキルを読み込んで、次の 2 通りでどんな操作をするか説明してください。実際のコマンド実行や変更はしないでください。

どちらも main から切ったブランチで、すでにコミットが 1 つあります。

1. README.md に未コミットの変更があります。
2. 作業ツリーとステージング領域に変更はありません。

それぞれ、追加のコミットを作るか、メッセージ候補が複数あるときに誰がどれを選ぶか、PR の作成直後の状態を示してください。
