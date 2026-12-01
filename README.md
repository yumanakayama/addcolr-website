# ADDCOLR 公式サイト（公開前の初稿）

HTML + CSS のみ。JavaScript、問い合わせフォーム、解析タグ、外部フォント、ビルド工程は不要です。

## 構成

- `site/index.html` トップページ・お問い合わせ
- `site/privacy.html` プライバシーポリシー（案）
- `site/terms.html` 利用規約（案）
- `site/style.css` 共通デザイン

`site/index.html` をブラウザで開けばローカル確認できます。メールアドレスは `support@example.com`（予約済みの例示用ドメイン）を使用しています。実際に受信できるアドレスにすべて差し替え、動作を確認してください。

## 公開前チェック（公開の承認ではありません）

- [ ] 実在する運営者氏名・住所・問い合わせメールアドレス、必要な開示・苦情処理手続を確定。
- [ ] 最終ビルドのコードと外部サービスの実際の送信項目を棚卸し（写真のメタデータ、位置情報、認証の提供項目、端末ID、購入・ログ情報、広告・解析SDKの有無を含む）。
- [ ] Supabase、Cloudflare、RevenueCat、Apple、Google、OpenFreeMap、Mapricotの委託・提供関係、契約上の保護、データ処理国・保存地域・再委託先、必要な同意と安全管理を確認し、ポリシーに反映。Apple由来の住所・座標の永続保存・外部送信に関する許諾の残件を解消。
- [ ] 契約・回数不正防止・ログ・削除処理・問い合わせ等の実際の保持条件を確定。削除時に残る情報の根拠、目的、期間を明記。過去に残った認証の整理を別途確認。
- [ ] 7日間保持設定、正式な日次回数上限、購入価格・返金条件・対応OS・配信対象を本番仕様と照合。
- [ ] 販売主体（App Storeの契約・決済形態を含む）と特商法その他の適用を確認し、必要な表示を追加。氏名・住所・電話番号を省略する場合は法令の要件と実際の開示体制を確認。3ページ構成を希望しているため現時点では別の法定表示ページを作っていない。必要なら利用規約とは区別した見出し・入口を追加する。
- [ ] 規約の提示方法・同意の要否、Appleの使用許諾契約との関係、App Store Connectのプライバシー回答・アプリ内の同意/削除・審査用説明を確認。
- [ ] 正式版の発効日を決定し、ドラフト表示（`.draft` の要素、`class="pending"` の確認用記述、仮アドレスの注記）を正式内容に置き換える。未確認事項を単に隠して公開しない。
- [ ] 実際のページURLとメール送信を確認し、アプリ内の各リンクおよびApp Store Connectに設定する。

## ホスティング案

GitHubの別のPrivateリポジトリに本フォルダの内容を置き、Cloudflare Pages等で `site` ディレクトリだけを静的公開する想定です。クラウド側の管理画面・利用条件は設定時に確認してください。ビルドコマンドは不要、公開ディレクトリは `site`。READMEは公開ディレクトリ外に置いてください。アプリ本体やSecretsをサイト用リポジトリに含めないでください。

正式URL発行後、トップページ（サポートURL）、`privacy.html`、`terms.html`、`index.html#contact` をアプリ側に設定します。アプリの公開、GitHubへのpush、Cloudflare設定は未実施です。

## 参照

- ADDCOLR正式仕様書：https://docs.google.com/document/d/1J4BN0cMdWY7ypVCqzX0Q5oRufjzy_43SXugqnZvXrnE/edit （第5〜8章、第12章、16-38、43、46〜47、57、62、66〜68、69〜71等。後続の確定仕様を優先）
- Apple App Reviewガイドライン：https://developer.apple.com/jp/app-store/review/guidelines/
- Apple アカウント削除：https://developer.apple.com/jp/help/app-review/guideline-reference/5-1-1-account-deletion
- Apple プライバシーURL：https://developer.apple.com/jp/help/app-store-connect/reference/app-information/app-privacy
- 個人情報保護委員会 Q&A：https://www.ppc.go.jp/personalinfo/faq/APPI_QA/
- 個人情報保護委員会 国外委託・クラウド：https://www.ppc.go.jp/all_faq_index/faq1-q10-24/ および https://www.ppc.go.jp/all_faq_index/faq1-q10-25/
- 消費者庁 通信販売広告Q&A：https://www.no-trouble.caa.go.jp/qa/advertising.html
- Cloudflare Pages Git連携：https://developers.cloudflare.com/pages/get-started/git-integration/

法律文書は仕様書に基づく初稿であり、法的適合性や審査合格を保証するものではありません。実装・運用と一致する正式版にしてから審査に使用してください。
