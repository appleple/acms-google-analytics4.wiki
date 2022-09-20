# 開発者用ドキュメント

## 概要

Google Analytics4（GA4）と連携するための拡張アプリです。

以下の機能を追加できます。

- GoogleAnalytics4_Ranking モジュール

## Requirement

- nodenv
- composer
- BC Math （PHP Extension）

## インストール

/extension/plugins/GoogleAnalytics4/ で以下を実行する。

### 1. npmパッケージをインストールする

```sh
npm ci
```

### 2. 拡張アプリのセットアップ

```sh
npm run setup
```

## 開発
開発時に使用するコマンド

### phpシンタックスチェックを使用する

```sh
composer lint
```

### phpフォーマッタを使用する

```sh
composer format
```

## リリース

リリース時の手順

### 1. ServiceProvider.php と package.json のバージョンを書き換える

ServiceProvider.php と package.json のバージョンをリリースするバージョン番号に書き換えましょう。


### 2. 拡張アプリの配布用パッケージ生成

```sh
npm run package
```

### 3. リリースコミット

```sh
npm run commit
```

