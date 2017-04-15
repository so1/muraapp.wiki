## project board
[project board](https://realtimeboard.com/app/board/o9J_k05jl14=/)
## Requirement
### v0.5
* [ ] 管理者が投稿することができる。端末がonline時の配信delay　5min　まで
* [ ] snsから送信されたメッセージがジオフェンス内に入ったとき、またはすでにその範囲にいる場合にローカル通知される
* [ ] ローカル通知をタップするとメッセージの詳細を確認できる（blogのentry pageのようなもの）
* [ ] メッセージ詳細画面から、該当位置をガイドする地図アプリへのリンクがある
* [ ] メッセージの配信履歴を確認することができる（blogのentry一覧画面的なものがある）

### いつか
* [ ] ユーザー登録画面
* [ ] visual designをあてる
* [ ] ユーザーがテキストメッセージを.muraに送信することができる
* [ ] 送信範囲を任意のスレッド（裏側で設定したもの）で制御できる
* [ ] threadごとの未読の有無を管理して、アイコンに未読表示をする
* [ ] p2p無線通信ができる

### coding policy
* localization対応できるようにラベルは外に出しておく

## 用語
* ユーザー
* スレッド
* エントリー
* push通知
* ローカル通知
* mura圏内

## enviroment
* Client
** iOS xx+
** Swift
* WebInterfaceServer
** PHP7
** someFlamework
** jquery
* APIServer
** PHP7

## dependent service
* aws
** ec2
** sns
** rds
** sqs

## Screen
* install系　[LINEを参考](http://appllio.com/line-account-registration)に
* ![トーク風画面](https://qiita-image-store.s3.amazonaws.com/0/32555/c12b0207-ed93-57c3-5ef1-9553ea492315.png)
** 吹き出しじゃなくてよい。そのへんはslack、chat work参照
* ![リスト画面](https://qiita-image-store.s3.amazonaws.com/0/32555/466182bd-c616-e26c-3bb5-9b40612048f7.png)

## API
* signUp
* signIn
** return username, iconimg, threadsNum
* signOut
* getMessages

* sendMessage
* getThreads
** return thread[threadsName, timeOfLast
* changeProfile
* deleteMe

## DB schema
### tables
* user
* thread
* message
* profile
* mura