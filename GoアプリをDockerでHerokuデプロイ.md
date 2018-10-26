## やったこと

app以下にHerokuデプロイ用のDockerfileを`Dockerfile.web`という名前で用意する
```Dockerfile
FROM golang:1.10.2-alpine3.7

RUN apk add --no-cache git gcc && \
  go get github.com/jinzhu/gorm && \
  go get github.com/gorilla/mux && \
  go get github.com/lib/pq

RUN mkdir -p /go/src/github.com/enpitut2018/IvyWestWinterServer/app
ADD . /go/src/github.com/enpitut2018/IvyWestWinterServer/app
WORKDIR /go/src/github.com/enpitut2018/IvyWestWinterServer/app

CMD ["go", "run", "main.go"]
```

以下のファイルを書き換える
```go
// app/dbutils/dbutils.go:28行目
db, err := gorm.Open("postgres", os.Getenv("DATABASE_URL")) // osパッケージが必要
```

```go
// app/main.go:26行目
log.Fatal(http.ListenAndServe(":"+os.Getenv("PORT"), myRouter))
```


コンソールで以下のコマンドを実行する
```sh
$ heroku container:login
$ heroku create # 作成されたアプリ名を確認する
$ APP_NAME=<アプリ名>
$ heroku addons:create heroku-postgresql:hobby-dev -a $APP_NAME
$ heroku config:set PORT=8080 -a $APP_NAME
$ heroku config:set AWS_ACCESS_KEY=******** -a $APP_NAME
$ heroku config:set AWS_SECRET_KEY=******** -a $APP_NAME
$ heroku container:push web --recursive -a $APP_NAME
$ heroku container:release web -a $APP_NAME
$ heroku open -a $APP_NAME
```

https://ivy-west-winter-test.herokuapp.com/ にデプロイするときは以下を実行
```sh
$ heroku container:login
$ APP_NAME=ivy-west-winter-test # 初回だけ
$ heroku container:push web --recursive -a $APP_NAME
$ heroku container:release web -a $APP_NAME
$ heroku open -a $APP_NAME
```

## 参考資料

https://devcenter.heroku.com/articles/container-registry-and-runtime#getting-started
https://qiita.com/yuya_takeyama/items/a6fd70cdb1e9c30b42b9
https://stackoverflow.com/questions/32463004/heroku-go-app-crashing
http://chomast.com/study/web/heroku-environment-variables.html
