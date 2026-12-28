# Send Weather Information to Discord

Japanese section is [available](#目次) in below this section.

## Table of Contents

1. [Summary](#summary)
2. [Background of Development](#background-of-development)
3. [Features](#features)
4. [Requirements, Dependencies](#requirements-dependencies)
5. [Installation](#installation)
6. [Setting](#setting)
7. [LICENSE](#license)
8. [CREDIT](#credit)

## Summary

This script is to send weather information to discord.  

## Background of Development

In Discord communities centered around a shared region, it can be helpful to share weather information.  
So, I made a system that automatically provides weather updates for that purpose.  
But in google apps script, oftenly hits rate limits when using other services.  
Therefore, using WeatherAPI allows to avoid rate limits. 

## Features

- Sending Weather Information Only  
Sending weather information to the webhook URL you specified.

## Requirements, Dependencies

1. Discord Server and Webhook URL  
Go to the channel settings you want to receive weather notifications, and select "Integrated Services" > "Webhooks", and create a webhook to obtain the URL.
2. WeatherAPI's Key  
If you don't have an WeatherAPI's account, you need to create a free account on [WeatherAPI.com](WeatherAPI.com) and obtain an API key.
3. Google Account  
To run this script, you need google apps script environment.

## Installation

Write this code in Google Apps Script, modify the part that needs to be changed, and then set up a trigger to automate.

## Setting

To execute, you need to change here:  
```js
  const webhookUrl = "YOUR_DISCORD_WEBHOOK_URL";
  const weatherApiKey = "YOUR_WEATHERAPI_KEY";
  const weatherLocation = "YOUR_LOCATION_NAME";
  const timezone = "YOUR_TIMEZONE";
```

## LICENSE

This project is released under the MIT License.  

## CREDIT

Thanks for WeatherAPI!  
Note: I have no relationship with WeatherAPI.

---

# Send Weather Information to Discord

## 目次

1. [概要](#概要)
2. [開発背景](#開発背景)
3. [機能](#機能)
4. [前提・依存](#前提依存)
5. [導入方法](#導入方法)
6. [設定](#設定)
7. [ライセンス](#ライセンス)
8. [クレジット](#クレジット)

## 概要

このスクリプトを使うことで、天気情報をDiscordに送信できます。  

## 開発背景

特定の地域を拠点とするDiscordコミュニティでは、天気情報を共有すると役に立つことがあります。  
そこで、そのために天気情報を自動的に提供するシステムを作ることにしました。  
しかし、Google Apps Scriptでは、WeatherAPI以外の他のサービスを利用する際、レート制限に引っかかることがよくあります。  
そのため、WeatherAPIを使用することで、レート制限を回避することができます。

## 機能

- 天気情報の送信のみ  
指定した Webhook URL に天気情報を送信します。

## 前提・依存

1. Discord サーバーと Webhook URL  
天気情報を通知したいチャンネルの設定から「連携サービス」>「ウェブフック」でウェブフックを作成し、URLを取得してください。  
2. WeatherAPIのキー  
もし、WeatherAPIのアカウントを持っていない場合は、[WeatherAPI.com](WeatherAPI.com)でアカウントを作成してからAPIキーを取得してください。  
3. Google アカウント  
このスクリプトを実行するには、Google Apps Scriptを実行するための環境が必要です。  

## 導入方法

このコードをGoogle Apps Scriptに記述し、変更が必要な部分を修正してから、トリガーを設定して自動化することができます。  

## 設定

実行するには、次の部分を変更する必要があります：  
```js
  const webhookUrl = "YOUR_DISCORD_WEBHOOK_URL";
  const weatherApiKey = "YOUR_WEATHERAPI_KEY";
  const weatherLocation = "YOUR_LOCATION_NAME";
  const timezone = "YOUR_TIMEZONE";
```

## ライセンス

This project is released under the MIT License.  

## クレジット

Thanks for WeatherAPI!  
Note: I have no relationship with WeatherAPI.
