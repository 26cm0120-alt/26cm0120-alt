# 竹岡 修一（たっけん）

日本電子専門学校 モバイルアプリケーション開発科の学生です。iOSエンジニアを志望しています。

> **In English:** Shuichi Takeoka — student of mobile application development at Japan Electronics College, graduating in March 2028. Aspiring iOS engineer working mainly with Swift / SwiftUI; I also build community tools with Node.js and Cloudflare. I write specifications before implementation and use AI tools (ChatGPT / Codex, GitHub Copilot, Claude) as assistants, while design decisions and final checks are my own.

## 主な作品

| タイトル | 概要 | 使用技術 | 担当・工夫 |
| --- | --- | --- | --- |
| [What's gathered? Run! ― ワギャラン](https://github.com/26cm0120-alt/What-s-gathered-Run-) | 迷宮探索 × カードしりとりのiOSゲーム（チーム制作・開発中） | Swift / SwiftUI | SwiftUIでの画面づくり（タイトル〜探索〜結果表示）と、迷宮生成の仕組みを担当 |
| [マシロのトリックパンプキン祭り](https://github.com/26cm0120-alt/mashiro-trick-pumpkin) | 強制横スクロールの2Dアクションゲーム。高校の文化祭出展を目標に約3か月で制作した、初めてのゲーム制作 | Unity / C# | 企画から実装まで一人で制作。Windows版をGitHub Releasesで公開 |
| [Discord 読み上げBot](https://github.com/26cm0120-alt/Discord-Bot) | 1サーバー専用の読み上げBot。実サーバーで日常的に使われている | Node.js / VOICEVOX | 開発と運用。読み上げ遅延の計測など、運用しながら改善を継続 |
| [Roxycall コミュニティポータル](https://github.com/26cm0120-alt/Roxycall) | ゲームコミュニティの公式ポータルサイト | HTML / CSS、Cloudflare Workers / D1 / R2、GitHub Actions | Discordメンバーの自動同期と、ログイン付きプロフィール編集の仕組みを構築・運用 |

各作品の画面写真や詳しい説明は、それぞれのリポジトリのREADMEにまとめています。

## 技術について（経験と学習状況）

開発では生成AIの支援も活用しています。そのため、作品で使用した技術でも、すべてを自力で実装・説明できる段階ではないものがあります。現在は、担当した部分を中心にコードを読んで仕組みを理解することと、デバッグ力をつけることに取り組んでいます。

| 区分 | 内容 |
| --- | --- |
| 学習中の中心分野 | Swift / SwiftUI（授業とチーム制作で学習中。SwiftUIの画面づくりを担当した経験があります） |
| 作品で使用した経験がある | Unity / C#、Node.js・JavaScript、HTML / CSS、Firebase（Firestore） |
| 制作・運用の中で触れた | Cloudflare Workers / D1 / R2、Docker、GitHub Actions（AIの支援を受けながら設定・運用した経験があります。仕組みは学習中です） |
| ツール | Git / GitHub、Xcode、VS Code、Android Studio、IntelliJ IDEA、bolt.new、Expo Go（いずれも基本的な使い方を学習中です） |
| AIの活用 | 使用ツール：ChatGPT（Codex）、Gemini、Cursor、GitHub Copilot、Claude、Muse、Microsoft Copilot、Genspark、Cline。仕様書をもとにした実装の補助、コードレビューとテスト確認、コードの読み解き、ドキュメント作成の補助に活用しています。仕様や設計の判断と、最終的な動作確認は自分で行っています |

![Most Used Languages](most-used-languages.svg)

## 仕様書（docs）について

個人開発では、実装の前に要件定義と仕様書を作成し、それをもとに開発を進めています。仕様の変更や決定事項はドキュメントと進捗記録に残し、あとから経緯をたどれるようにしています。

DailyTasksGameでは、「仕様書の内容だけで、誰が作っても同じものになるか」を確かめるため、仕様書だけを渡して別のAIに一部を実装させる検証も行いました。動作は再現でき、不足していたAPIの取り決めは仕様書に追記しました。仕様書はリポジトリの [docsフォルダ](https://github.com/26cm0120-alt/DailyTasksGame/tree/main/docs) に公開しています。

## 現在取り組んでいること

- DailyTasksGame（ゲームのデイリータスク管理アプリ）の個人開発。仕様書を作成し、Phase 3（ストリークとゲーム詳細）を開発中
- Minecraft Realms向けAI Bot「TAKEN」の改修（趣味のコミュニティ向け）
- ワギャランの開発継続（個人フォークでの共有ランキングなど）
- コードの仕組みを自分の言葉で説明できるようにすること、エラーや不具合を自分で切り分けて直すこと
- 新卒採用への応募（2028年3月卒業見込み）
