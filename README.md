# api-setup-practice

## 概要

COACHTECH 教材 Tutorial 11-1「API開発環境の構築と疎通確認」で作成した成果物です。
/api/hello へGETリクエストを送り、JSONレスポンスを返すAPIの疎通確認を行いました。

## 使用技術

- PHP 8.x
- Laravel 10.x
- REST API（JSONレスポンス）
- Postman（動作確認）
- Docker

## 学んだこと

- routes/api/.php にAPI専用のルートを定義する方法
- response()->json() を使ったレスポンスの返し方
- PostmanでAPIの疎通確認を行う方法

## 動作確認

1. sailを起動
2. http://localhost/api/hello にGETリクエストを送信
3. {"message":"Hello,API!"}が返ることを確認
