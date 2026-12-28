# Discord Related Tools

Discord で使える Bot と通知スクリプトの一覧です。各ツールは単独で導入できます。ツール名から個別の導入手順を開けます。

| ツール / Tool | 機能 | 実行環境 / Runtime |
| --- | --- | --- |
| [Auto Message Reference](tools/auto-message-reference/) | メッセージリンクを自動で引用 | Node.js / Docker |
| [Splatoon 3 Weapon Selector](tools/splatoon-3-weapon-selector/) | スプラトゥーン3のブキをランダムに選択 | Node.js / Docker |
| [Weather Notifier](tools/weather-notifier/) | WeatherAPI の天気予報を通知 | Google Apps Script |
| [AtCoder Contest Notifier](tools/atcoder-contest-notifier/) | コンテストの新着・当日・開始前に通知 | Google Apps Script |

## 導入

- **Bot**：リポジトリを clone し、各ツールのフォルダーで設定と起動を行います。ホスティングサービスでも、そのフォルダーを作業ディレクトリに指定してください。
- **通知**：ツールごとに別の Apps Script プロジェクトを作り、[天気予報](tools/weather-notifier/code.gs) または [AtCoder](tools/atcoder-contest-notifier/code.gs) のスクリプト をコピーします。Webhook URL や API キーは自分のプロジェクトで設定してください。

導入手順とライセンスは各ツールの README と LICENSE を参照してください。

## Setup

Choose a tool above to preview linked messages, pick a random Splatoon 3 weapon, post daily forecasts or track AtCoder contests. Each tool runs independently. For bots, clone this repository and use the selected tool directory as the working directory for Node.js or Docker. For notifications, copy each `code.gs` into a separate Google Apps Script project and configure credentials there. See each tool's README and LICENSE for setup and terms.

[開発とテスト / Development](CONTRIBUTING.md)
