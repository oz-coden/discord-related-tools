# Weather Notifier

WeatherAPI の当日の天気、気温、湿度、降水確率、風速を Discord に投稿します。

## 導入

1. [Google Apps Script](https://script.google.com/) で非公開のプロジェクトを作成し、[code.gs](code.gs) を貼り付けます。
2. 冒頭の4項目を下表に従って置き換えます。Webhook URL と API キーは公開しないでください。
3. `sendWeatherToDiscord` を手動で実行し、権限を許可します。**実行するたびに投稿される**ので、テスト用チャンネルでの確認をおすすめします。
4. 定期配信する場合は「トリガー」で同じ関数を選び、時間主導型の日付ベースのタイマーで配信時間帯を指定します。プロジェクトのタイムゾーンも確認してください。

| 設定 / Placeholder | 値 / Value |
| --- | --- |
| `YOUR_DISCORD_WEBHOOK_URL` | 投稿先の Discord Webhook URL / Channel webhook URL |
| `YOUR_WEATHERAPI_KEY` | [WeatherAPI](https://www.weatherapi.com/) の API キー / API key |
| `YOUR_LOCATION_NAME` | 予報地点 / Forecast location (e.g. `Tokyo`) |
| `YOUR_TIMEZONE` | 表示日付のタイムゾーン / Display time zone (e.g. `Asia/Tokyo`) |

投稿が届かない場合は実行ログを確認してください。通信エラーはログに記録されるため、実行が完了しても投稿に失敗していることがあります。

## Setup

1. Paste [code.gs](code.gs) into a private [Google Apps Script](https://script.google.com/) project. Replace the four placeholders above. Keep the webhook URL and API key private.
2. Run `sendWeatherToDiscord` and authorize access. Each run posts today's forecast to Discord. Check the channel and execution logs to confirm delivery.
3. For daily forecasts, add a time-driven day timer for the same function. Choose a delivery window in the project's time zone.

Forecast data by [WeatherAPI](https://www.weatherapi.com/). This project is independent of WeatherAPI.

[MIT](LICENSE)

[ツール一覧 / All tools](../../README.md)
