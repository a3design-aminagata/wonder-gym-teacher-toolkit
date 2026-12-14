# wonder-gym-teacher-toolkit プロジェクト指示

## ブランチ運用（PC・iPhone のどのセッションも共通）

2026-09-25 本人指定。main に直接コミットせず、承認済みの通常修正は確認後に自分で反映する。「見てから決める」変更はスクリーンショット等で確認を受けてから push する。

1. `git fetch origin`。最新の `origin/main` を起点にし、PC は本体（`~/WL/wonder-gym-teacher-toolkit`）を main に置いたまま worktree で作業する。既存の worktree や Cloud の支給 `claude/...` を使ってよい。
2. `npm run safety:check` を通す。 `git fetch origin && git merge origin/main` で本番反映前に最新 main を取り込み、競合は双方の意図を残して解消する。判断が必要な時は本人に確認し、取り込み後は再検証する。
3. `git push origin HEAD:main`。先行 push で拒否されたら最新 main の取り込みと再検証からやり直す。force push・PR は禁止。
4. PCの本体に未コミットの変更がなければ `git -C ~/WL/wonder-gym-teacher-toolkit merge --ff-only origin/main`。未コミットの変更がある時は触れず、次回の同期フックに任せる。 反映後に作業ブランチと worktree を片付ける。マージ済みのリモートブランチはPCで整理する（Cloudではローカルのみ）。

公開リポジトリのため、作業ブランチへの push でも Safety Check（秘密情報の混入チェック）が走る。

## a3共通：Cloudでの通常修正と反映範囲

**Cloudで通常の修正を始めるときは、案件のテストから既存手順での本番反映・結果確認までが作業範囲か、最初に明示する。** 本番まで任されている通常の修正は聞き直さず進める。見た目の提案、大きな変更、事前レビューや顧客の承認が必要な変更は従来どおり確認を待つ。実行環境の承認チェックに拒否されたら別経路で回避せず、修正を作業ブランチに残し、止まった操作と理由を報告する。
未公開の案件は既存の完了地点までとし、新規公開はしない。Cloudから既存の公開先に到達できない場合は、GitHubへの保存と本番反映を区別して報告する。
