## project board
[project board](https://realtimeboard.com/app/board/o9J_k05jl14=/)
## Requirement
* [ ] install画面を作る
* [ ] テキストメッセージを受信することができる 目標
* [ ] visual designをあてる
* [ ] messageの受信をpush通知で確認することが出来る
* [ ] テキストメッセージを.muraに送信することができる
* [ ] 通知範囲を位置情報によって制御できる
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