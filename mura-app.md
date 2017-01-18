Welcome to the muraapp wiki!

## Requirement
* テキストメッセージを送信することができる
* 通知範囲を位置情報によって制御できる
* 送信範囲を任意のスレッド（裏側で設定したもの）で制御できる
* p2p無線通信ができる
* threadごとの未読の有無を管理して、アイコンに未読表示をする
* localization対応できるようにラベルは外に出しておく

## Screen
* install系　[LINEを参考](http://appllio.com/line-account-registration)に
* ![トーク風画面](https://qiita-image-store.s3.amazonaws.com/0/32555/c12b0207-ed93-57c3-5ef1-9553ea492315.png)
** 吹き出しじゃなくてよい。そのへんはslack、chat work参照
* ！[リスト画面](https://qiita-image-store.s3.amazonaws.com/0/32555/466182bd-c616-e26c-3bb5-9b40612048f7.png)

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