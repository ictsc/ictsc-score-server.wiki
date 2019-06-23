## 起動方法

```sh
git clone https://github.com/ictsc/ictsc-score-server.git
cd ictsc-score-server
cp .env.sample .env
docker-compose pull
docker-compose up
docker-compose exec api rails db:setup
```

## ポート

|種類|ポート|
|:-|:-|
|API| 8900 |
|UI| 8901 |
|DB | 8902 |
|REDIS| 8903 |

## アクセス方法のサンプル

|用途|URL|
|:-|:-|
|フロントエンド | http://localhost:8901  |
|API | http://localhost:8900  |
|API ログイン/ログアウト | http://localhost:8900/sessions  |
|API GraphQLエンドポイント | http://localhost:8900/graphql  |

## ファイルツリー