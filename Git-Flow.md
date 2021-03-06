# Git-Flow
本プロジェクトにおけるGitの運用フローを示します。

## ブランチ一覧
本プロジェクトで利用するブランチの一覧を示します。

|種類|命名規則|概要|分岐元|
|---|---|---|---|
|master|-|本番稼働用のブランチ|-|
|develop|develop/*|開発用のブランチ。 *は原則phaseを表す|master|
|feature|features/*|タスク単位での作業ブランチ。*は任意。タスク番号orタスク概要|develop|
|bugfix|bugfix/*|本番稼働中のシステムで不具合があった場合の対応ブランチ。*は、対応内容概要|develop|

## 運用フロー
イメージは下記の通り。

![git-flow](https://user-images.githubusercontent.com/13798862/110196355-4b10a980-7e87-11eb-89c2-cfd0bdc76abe.jpg)