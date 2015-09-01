## はじめに
デモ等で使えるようにローカル環境で動くSPARQLエンドポイントを立ててみたので作業メモを公開します。
筆者はMac Pro（Late 2013）、OS X Yosemite（10.10.5）で作業しましたが、仮想マシンを利用しているのでWindows・Linuxでも動作するはずです。

## VirtualBoxとVagrantのインストール
[VirtualBox https://www.virtualbox.org/wiki/Downloads]と[Vagrant https://www.vagrantup.com/downloads.html]をダウンロードし、インストールする。

## 仮想マシンの設定と起動
これより以下はターミナルでの作業。
1. 仮想マシンが動作するディレクトリを決める
とりあえずホームディレクトリ直下にvm/lodとしました。
<pre>
$ mkdir ~/vm/lod
$ cd ~/vm/lod
</pre>
2. 設定ファイルの生成
仮想マシンで動作するOSを決めます。ここではUbuntu Server 14.04 LTSにしました。
他のOSを選択する場合は[http://vagrantcloud.com/]のリストのタイトルを設定します。 

`` $ vagrant init —minimal ubuntu/trusty64
Vagrantfileに追記
+ config.vm.network "forwarded_port", guest: 8890, host: 8890

$ vagrant up
$ vagrant ssh

$ sudo aptitude update
$ sudo aptitude upgrade

$ sudo aptitude install openjdk-7-jdk git-core
$ sudo aptitude install aclocal autoconf autoheader automake bison build-essential checkinstall flex gawk gperf libiodbc2 libiodbc2-dev libssl-dev libtool python-dev

$ git clone git://github.com/openlink/virtuoso-opensource.git
$ cd virtuoso-opensource

$ ./autogen.sh
$ ./configure --prefix=/usr/local --with-layout=debian
$ make
$ sudo make install

$ sudo virtuoso-t -fd -c /usr/local/var/lib/virtuoso-opensource-7/db/virtuoso.ini

http://localhost:8890
Account: dba
Password: dba

# 参考
http://qiita.com/hidekuro/items/fc12344d36d996198e96
http://www.slideshare.net/YusukeKomiyama/virtuoso-7-install-guide-for-ubuntu-1210-64bit
http://midoriit.com/2014/04/rdfストア環境構築virtuoso編1.html