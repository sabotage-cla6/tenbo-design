# ER図

## 1. 目的と位置づけ

本書では、tenboの初期リリース（MVP）で扱う主要なデータと、その関連を整理する。

本図は概念・論理レベルのER図であり、Firebaseのコレクション構成、物理テーブル、データ型、インデックスなどの実装方式は定義しない。属性も、現時点で必要性が読み取れる範囲に限定する。

データの生成・更新・確定などの流れは「[データライフサイクル設計](データライフサイクル.md)」を参照する。

## 2. ER図

```mermaid
erDiagram
    USER {
        string user_id PK
    }

    LEAGUE {
        string league_id PK
        string name
    }

    LEAGUE_MEMBERSHIP {
        string league_membership_id PK
        string league_id FK
        string user_id FK
    }

    GAME {
        string game_id PK
        string league_id FK
    }

    GAME_PARTICIPATION {
        string game_participation_id PK
        string game_id FK
        string league_membership_id FK
    }

    GAME_RESULT {
        string game_result_id PK
        string game_id FK
        datetime confirmed_at
    }

    GAME_RESULT_DETAIL {
        string game_result_detail_id PK
        string game_result_id FK
        string game_participation_id FK
        int final_score
        int rank
        decimal points
    }

    USER ||--o{ LEAGUE_MEMBERSHIP : joins
    LEAGUE ||--|{ LEAGUE_MEMBERSHIP : has
    LEAGUE ||--o{ GAME : contains
    GAME ||--|{ GAME_PARTICIPATION : has
    LEAGUE_MEMBERSHIP ||--o{ GAME_PARTICIPATION : participates
    GAME ||--o| GAME_RESULT : has
    GAME_RESULT ||--|{ GAME_RESULT_DETAIL : contains
    GAME_PARTICIPATION ||--o| GAME_RESULT_DETAIL : receives
```

## 3. エンティティの役割

| エンティティ | 役割 |
|---|---|
| User | アプリを利用するユーザー |
| League | 複数の対局と成績を管理する単位 |
| League Membership | ユーザーがリーグに参加していることを表す |
| Game | リーグ内で行われる1回の対局 |
| Game Participation | リーグ参加者が特定の対局に参加したことを表す |
| Game Result | 対局について確定した結果全体 |
| Game Result Detail | 対局参加者ごとの最終点数・順位・ポイント |

## 4. 関係と制約

- 1人のUserは、複数のLeagueに参加できる。LeagueとUserの多対多関係をLeague Membershipで表す。
- 同じUserが同じLeagueに重複して参加することはできない。
- 1つのLeagueは複数のGameを持つ。Gameは必ず1つのLeagueに属する。
- Game Participationは、対局に参加するLeague Membershipを参照する。これにより、対局参加者が当該リーグの参加者であることを表す。
- **Game Participationが参照するGameとLeague Membershipは、同じLeagueに属していなければならない。** つまり、対局の所属Leagueと参加者の所属Leagueは一致する。
- 1つのGameには4件のGame Participationが必要であり、同じリーグ参加者を重複して登録できない。
- Game Resultは、確定した対局結果を表す。1つのGameに対して存在するGame Resultは最大1件とする。
- Game Result Detailは参加者ごとの結果を表す。Game Resultが確定している場合、4件のGame Result Detailを持つ。
- **Game Result Detailが参照するGame ResultとGame Participationは、同じGameに属していなければならない。** つまり、結果の対象となる対局と、点数を記録する参加者の対局は一致する。
- 1つのGame Participationに対応するGame Result Detailは最大1件とする。
- Game Result Detailのfinal_scoreの合計は100,000点でなければならない。rankとpointsは最終点数および初期ルールに基づいて算出する。
- 結果を修正・再確定する場合、過去の結果履歴は保持せず、対局が保持する現在の確定結果を新しい結果に置き換える。修正前後の結果を別々の有効結果として集計しない。

## 5. 設計上の補足・未確定事項

- 本図では、対局結果を「対局全体の確定情報（Game Result）」と「参加者ごとの結果（Game Result Detail）」に分けて表現している。これにより、4名分の点数・順位・ポイントを対局結果に紐づける。
- 未確定の点数入力を永続化するかは未決定のため、本図には入力途中の結果を表すエンティティを設けていない。
- 結果修正の履歴・監査ログはMVPの対象外とし、本図にも含めない。
- League Membershipの退出・除名後の保持方法、User削除時の扱いは未決定。過去の対局記録との整合性を保つ必要がある。
- Leagueのnameなど、画面やユースケースで必要な属性の詳細は、画面項目や入力要件の具体化に合わせて確定する。
- リーグ成績は確定済みのGame Resultをもとに集計する。集計値を独立したデータとして保持するかどうかは、実装方式を検討する段階で決定する。
