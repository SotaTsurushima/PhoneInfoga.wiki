phoneinfoga

# command
`docker pull sundowndev/phoneinfoga:latest`


*** SNS検索ページ

`docker run -it -p 8080:8080 sundowndev/phoneinfoga serve -p 8080`

※ SNS のURLをそのまま打っても出ないので最後の電話番号の部分を最初を括弧で囲い、ハイフンをつけてあげる必要がある。
intext:"(090) 0000-0000"