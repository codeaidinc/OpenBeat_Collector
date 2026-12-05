# セキュリティポリシー / Security Policy

## 脆弱性の報告（非公開でお願いします）

脆弱性を見つけた場合は、**公開の Issue・Pull Request・Discussions には書かず**、次の非公開の経路でお知らせください。

- GitHub の **Private Vulnerability Reporting**：https://github.com/codeaidinc/OpenBeat_Collector/security/advisories/new

報告には、可能な範囲で次を含めてください。

- 影響を受けるバージョン（タグ・コミット）と環境
- 再現手順、または概念実証（PoC）
- 想定される影響（情報漏えい、改ざん、サービス停止など）

報告者の方へのお願い：修正版の公開と利用者への通知が済むまで、詳細の公開はお控えください。調査のために、他人のデータや第三者のシステムへアクセスしないでください。

## 対応の流れ

1. 受付：報告を確認し、受付したことをお知らせします。
2. 再現と影響評価：隔離した環境で再現し、影響範囲と深刻度を評価します。
3. 対応方針の決定：修正、緩和策、一時的な機能停止、利用者への緊急通知を判断します。
4. 修正と回帰テスト
5. 安全なリリース：承認済みの手順で新しいバージョンを公開します（公開済みの成果物は差し替えません）。
6. GitHub Security Advisory で、影響・修正済みバージョン・回避策を公開します。

### 一次評価の目標（努力目標であり、保証ではありません）

| 深刻度 | 一次評価の目標 |
| --- | --- |
| Critical・悪用が確認されている | 24時間以内 |
| High | 2営業日以内 |
| Medium | 5営業日以内 |
| Low | 10営業日以内 |

## サポート対象バージョン

セキュリティ修正は、**最新のリリース（タグがない場合はデフォルトブランチの最新）**にのみ提供します。古いバージョンをお使いの場合は、最新版への更新をお願いします。

## このプロジェクトのセキュリティ対策

- Secrets と依存関係の既知脆弱性を CI で自動検査しています（`.github/workflows/security-scan.yml`）。
- 依存関係の更新は Dependabot が Pull Request として提案し、人のレビューを経て取り込みます（自動マージはしません）。
- GitHub Actions はコミットハッシュで固定し、既定の権限を読み取り専用にしています。

---

## English summary

Please **do not report security vulnerabilities through public issues, pull requests, or discussions.** Use GitHub Private Vulnerability Reporting instead: https://github.com/codeaidinc/OpenBeat_Collector/security/advisories/new

Include affected versions, reproduction steps or a PoC, and the expected impact. We will acknowledge, reproduce and assess the report, release a fix through our approved release process, and publish a GitHub Security Advisory. Security fixes are provided for the latest release only. Response targets above are goals, not guarantees.
