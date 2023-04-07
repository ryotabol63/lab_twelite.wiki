# Mosquittoの挙動まとめ
Mosquittoの起動についてwindowsとlinux(snap版)両方でのまとめ<br>
twelite、ラズパイを用いる場合、MQTTで他のPCと通信しなければならないため、mosquitto.confに外部接続を可能にする設定を記述しなければならない。
### コード記述例
~~~
listener 1883
allow_anonymous true
~~~ 
## windows
Windowsはexeを用いてインストールするが、その場合の起動の挙動についてまとめる。
Mosquittoはインストールするとスタートアップ時に自動起動するようになるが、それで自動起動した場合と明示的に起動した場合でのデフォルト挙動が異なるので追記。
### スタートアップ時の自動起動
mosquitto.exeインストールディレクトリのmosquitto.confが読み込まれる。
### 明示的起動
上記自動起動のタスクをキルすると明示的にmosquittoを開始できるが、その時はmosquitto.confは**読み込まれない。**
~~~
mosquitto -c mosquitto.conf　（config file の相対/絶対パス）
~~~
で読み込ませることができる。（相対パスにするならディレクトリを移動する必要あり）

## linux（全体的に要検証）
apt と snapを両方いれると非常にめんどくさくなる
起動機序が違う？
snap版の方がいろいろと多機能だがカスタマイズ性が悪そう
（snapと同じ機能はwindowsにもあった）


snapのほうが楽でよい
snap版はおそらくconfファイルを明示して起動とかはできないので（要検証），ちゃんとconfigファイルに書いてあげる必要あり
(https://mosquitto.org/documentation/using-the-snap/)