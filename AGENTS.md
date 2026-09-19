# hugo_theme_robust-iniwa

<!-- iniwa-codex-migration-notice:v2:start -->
> **ドキュメント更新予定（2026-09-19）**
>
> 次回このプロジェクトで作業する際は、実体の現行文書・固有仕様・承認境界を確認し、合意済みの共通設計v3に沿ってドキュメントを更新すること。今回はこの通知の追記のみで、本文の全面移行は未実施です。
>
> 以前ユーザーが追加した独自のトークン・効率収集、集計、比較、未回収分の後追い義務は撤回済みです。旧本文・参照先に残っていても実施条件に戻しません。標準ログ、既存データ、通知・復旧は保持します。検証結果・再発知見・再利用可能な環境情報は有効な個人共通入口が案内する私的知識領域へ必要時に短く保存し、保存不可でも独立作業を進めます。
>
> この通知は固有仕様、データ保護、必要な検証・必須承認・独立レビューを解除しません。自律進行・委託を含む旧本文の他の規則まで更新済みとは扱わないでください。
<!-- iniwa-codex-migration-notice:v2:end -->

Standalone shared Hugo theme. Read `README.md`, `theme.toml`, affected templates/assets, and the requesting parent handoff or inline scope. Work only from this standalone root; parent sites consume it through submodules.

Preserve Hugo Pipes, split CSS, plain JavaScript, optional `Site.Params` compatibility, escaping, DOMPurify in `load-memos.js`, SRI, and upstream markers `[mod]`, `[new]`, `[removed]`. Update README change tables whenever theme files change. Parent-specific decisions belong in the parent repository; do not change parent pins from this checkout.

Apply runtime/safety policy, explicit user policy, this file, then task scope. Preserve unrelated dirty work, secrets, dependencies, CI, domains, deployment, and exposure. Default to primary execution. The primary owns design, implementation, related discovery, verification, corrections, and final acceptance at any task size. Before implementation, decide whether to delegate, then choose the role and route: `small-primary` for direct work of any size, `bounded` for a settled delegated outcome, `adaptive` for delegated material technical uncertainty, or `non-implementation`. delegate autonomously within existing authority only when replacing primary work lowers expected total effort including handoff, communication, waiting, integration, verification, and corrections, or when a named material risk or mandatory independent verification gate warrants it; size or uncertainty alone is insufficient. Configuration owns model/effort. Keep one writer for overlap; review follows stable self-review for named risk, and reset after a second correction or two qualifying blocked returns.

Verify focused theme checks and `git diff --check`; report unavailable Hugo/browser checks. Keep current rules here, decisions in `docs/decisions/`, reusable notes in `docs/`, and active/blocked handoffs in the requesting parent.

Authority reminder: runtime/tool/safety policy, explicit user policy, this entry, then task scope apply in that order; facts do not grant authority.

The current task may narrow standing permissions; it never widens theme, submodule, publication, or exposure gates. For bounded personal work, use a minimal diff and useful normal-path check, then the established authorized target/procedure and smoke normal use, correcting observed failures. Cheap direct checks are optional; do not invent suites or a harness. The primary alone delegates; configured roles must be observable or primary/equivalent continues, with parent permissions/live overrides/read-only behavior binding. Stable self-review precedes named-risk review and later edits invalidate it. A second correction or two blocked/partial returns requires primary contract restatement and one selected writer.

Shared-theme checks retain `git diff --check`, `hugo` from `diary.iniwach.com`, `hugo --environment production --printPathWarnings` from `iniwach.com`, and `hugo server -D` for rendering/interaction changes.
Reassess ownership when primary execution lowers expected remaining total effort or delegation is unavailable. The primary may reclaim work of any size before correction thresholds, after confirming child writes have stopped and ownership has returned, and resetting acceptance, protected boundaries, authority, environment, and evidence. Required verification and preservation of safe blocked work still apply. Existing mandatory independent and multi-reviewer gates remain in force.

For incomplete delegated work, report the blocker, resume condition, and next owner/action. Requested model or effort is configuration context, not execution evidence; unknown stays unknown, with no diagnostic-only agents or probes to fill observation fields. After stable-diff review, read deeper only for gaps, conflicts, or concrete risk; rerun checks only for a mandatory contract, changed target or assumption, insufficient evidence, or integration risk. Return concise results and evidence references without raw logs or unchanged inventories. While children run, continue useful work within existing ownership and parallelism rules; otherwise wait for notifications. Do not add research/checks, inspect a changing candidate, or repeat liveness polling, rereads, or state updates merely to fill the wait or observe liveness. Respond to errors, inconsistent state, and user steering, and follow host progress rules.
