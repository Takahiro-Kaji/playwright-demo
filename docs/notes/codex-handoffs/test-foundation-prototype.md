# 旧試験基盤プロトタイプの引き継ぎ

確認日: 2026-12-23。対象は旧 `play-right-demo` の試験基盤設計検証。追加実装・試験再実行・マージは今回の範囲外。

## 現在のmainと旧作業を区別する

- リポジトリは現在 [Takahiro-Kaji/playwright-demo](https://github.com/Takahiro-Kaji/playwright-demo)（public）。旧名から改名されている。
- 確認時のmainは [854b77d](https://github.com/Takahiro-Kaji/playwright-demo/commit/854b77da58085295300e5e6c3a2f4dcad75ac699)。販売管理の学習デモへ更新され、旧AWSデモは [old/aws-demo](https://github.com/Takahiro-Kaji/playwright-demo/blob/854b77da58085295300e5e6c3a2f4dcad75ac699/old/aws-demo/NOTICE.md) に隔離されている。
- 旧試験基盤は `codex/test-foundation-handoff` の [4b332fa](https://github.com/Takahiro-Kaji/playwright-demo/commit/4b332faeef3c2011eadb765d4e63d12f2cb1b59f)。[PR #1](https://github.com/Takahiro-Kaji/playwright-demo/pull/1) はOPEN・未マージで、今回のAPI応答は `mergeable=false`（競合詳細は未調査）。旧PRの当初baseを現在のmainと取り違えない。
- 旧作業ではJavaと固定Gradle Wrapperを選んだ。目的はUI・同期バッチ・機能横断の代表3ケースで設計方針を確かめること。網羅ケースや本番対応を増やす依頼ではない。この判断を、その後更新されたmain全体の言語方針として適用しない。

## 既にGitにある記録

採用理由、検証結果、未確認境界は次の固定版を参照し、本文を重複して保存しない。

- 設計正本: [前提・採用理由](https://github.com/Takahiro-Kaji/playwright-demo/blob/4b332faeef3c2011eadb765d4e63d12f2cb1b59f/docs/repository-foundations.md)、[配置](https://github.com/Takahiro-Kaji/playwright-demo/blob/4b332faeef3c2011eadb765d4e63d12f2cb1b59f/docs/directory-structure.md)、[設計・実装ルール](https://github.com/Takahiro-Kaji/playwright-demo/blob/4b332faeef3c2011eadb765d4e63d12f2cb1b59f/docs/design-and-implementation-rules.md)。
- 実測と制限: [implementation-feedback.md](https://github.com/Takahiro-Kaji/playwright-demo/blob/4b332faeef3c2011eadb765d4e63d12f2cb1b59f/docs/implementation-feedback.md)。代表3ケースのローカル確認とSolのGoは、この旧プロトタイプに対するもの。現mainの検証結果や本番運用品質を保証しない。実AWS等の未確認をデモ成功で埋めない。
- 調査とレビュー: [Drive引き継ぎ確認](https://github.com/Takahiro-Kaji/playwright-demo/blob/4b332faeef3c2011eadb765d4e63d12f2cb1b59f/docs/drive-handoff-check.md)、[Chatレビュー記録](https://github.com/Takahiro-Kaji/playwright-demo/blob/4b332faeef3c2011eadb765d4e63d12f2cb1b59f/docs/chat-review-feedback.md)。Drive原文やチャット全文の再転載は不要。

## チャット後半で確定した再開上の注意

- 毎時の「実装・検証・資料反映」は、ユーザーの明示依頼で一時停止した。今回も保存設定のPAUSEDを確認した。自動的に再開しない。Chatの日本語・論理構成レビュー2件は当時の停止対象外で、現在の稼働状態は今回確認していない。
- 一時保存先と旧ローカル作業ディレクトリは今回見つからなかった。Git管理外の証跡や補助ファイルが残っていると仮定しない。再開時はremoteから新しい作業コピーを用意し、必要な証跡を取得できなければ未確認と記録する。
- 旧CIは過去確認時にGitHub Actionsの予算制限でジョブ開始前に失敗していた。今回も既存2チェックはfailureだが、現在の予算状態や新しいCI結果は確認していない。旧ローカル検証をCI成功と呼ばない。
- 当時のマージ操作は実行ルールで拒否され、未実施だった。ユーザー承認の欠如とは区別し、その拒否を別経路で迂回しない。

## 必要になったときの次の手順

1. 最新main、PR #1、旧ブランチの実在と差分を読み直す。旧PRをそのまま統合する前提を置かず、現在の目的に採用する部分があるかを整理する。
2. 上記の既存記録で解決済みの論点は繰り返さない。具体的な設計上の未解決論点がある場合だけ、最小実験と受入条件を決める。
3. 新しい結果が得られた場合のみ、対象版・実測・未確認を資料へ反映する。元の毎時ループ、追加の網羅試験、競合解決やマージを、この引き継ぎだけを根拠に開始しない。

このメモは公開済みのリポジトリ情報と再開に必要な作業状態に限定し、個人情報、ローカル絶対パス、チャットURL、資格情報、生ログは含めない。
