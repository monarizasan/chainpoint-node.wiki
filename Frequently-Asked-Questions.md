# Frequently Asked Questions

原文のリンク先 https://github.com/chainpoint/chainpoint-node/wiki/Frequently-Asked-Questions

2018/1/5 翻訳作成 

2018/1/26 リワード額変更に伴いリワードの記載を1000TNTから1250TNTに変更

2018/4/24 リワード額変更に伴いリワードの記載を1250TNTから1500TNTに変更、リワード当選がスコア制になった旨を翻訳者注として該当部分に追記

他のご不明な点はTelegramのグループもご参照ください。[Telegramの日本語非公式グループ](https://t.me/joinchat/ECnF-kt-c-uamkn0lC1wQw)

## Node Registration【ノード登録】

### How much TNT balance is required to register a Node?

### [ノードを登録するために必要なTNTの量はどれくらいですか？]

Currently, you need a minimum balance of 5000 TNT assigned to the Ethereum address you are trying to register your Node with.

[今現在、ノードを登録するためには5000TNT以上を有するイーサリアムアドレスが必要です。その5000TNT以上を有するイーサリアムアドレスはノードに紐づけられている必要があります。]

### What are the current TNT rewards?

### [TNTのリワードは現在どうなっていますか？]

A single node will receive 1,500 TNT every thirty minutes. The Node that will receive this reward is chosen randomly once every thirty minutes from the list of eligible Nodes. Nodes that are eligible for rewards must have passed all audit checks for the last two hours. Only one Node is chosen for each thirty minute reward period.

[30分ごとに全てのノードのうち一つのノードに1500TNTが当たります。当選ノードは、有効なノードと判定されたノードリストの中から30分ごとにランダムに決定されます。有効なノードと判定されて抽選のリストに入るためには、ノードは直前2時間のノードチェックをパスしている必要があります。30分ごとの当選ノードの選出で選ばれるノードは毎回1つだけです。(翻訳者注：現在はノードは30分毎のチェックをパスすることで+1点、ミスすることで-1点となるスコアがノードごとに算出され、スコア上位100ノードからランダムで当選ノードが30分に1つ選出されるルールになっています。)]

### How is the new registration handling my old Auth (HMAC) keys?

### [ノードの新規登録にあたり、私の過去の古いノードの登録キーはどうなりますか？]

Nodes now have a new registration table. All previous HMAC Auth keys are no longer valid and can be discarded. You will be issued a new Auth key on successful registration. You are encouraged to back this key up with `make auth-keys`.

[今現在は新規登録に移行しています。過去のHMAC登録キー（ノード登録全リセット前のもの、翻訳者注）の期限は切れており無効です。ノードの新規登録時に新たな登録キーが発行されます。新規の登録キーが発行されたら、`make auth-keys`を実行して登録キーをバックアップすることをオススメします。]

### I see a message in the logs like: "INFO : App : Performing daily Auto-restart... error Command failed with exit code 1."

### [ログ中に"INFO : App : Performing daily Auto-restart... error Command failed with exit code 1."というエラーを見つけたのですが、これ大丈夫ですか？]

The current implementation of the Node application firewall requires a restart of the Node.js server process to pick up changes to the IP block list. This will happen once per day at a random time for each Node. This is to be considered normal operating behavior and doesn't need to be reported. Docker will automatically restart the process within a few seconds.

[現在のノードアプリケーションのファイアウォールの実装では、IPブロックリストの更新のためにNode.jsのプロセスの再スタートが必要になっています。この再スタートは全てのノードにおいて1日に1回ランダムな時刻に行われます。これは正常の動作であり、報告の必要はありません。Dockerは自動でこの一連のプロセスの再スタートを数秒以内に終えます。]

### When I try to register my Node I see an Error “Maximum number of Node registrations has been reached” (status code 403)?

### [ノードを登録しようとしたところ、“Maximum number of Node registrations has been reached” (status code 403)というエラーが出てしまいました。]

The number of nodes that can register has been temporary limited. We will periodically increase the maximum registered Nodes. Please try again later.

[現在のところ、登録可能なノード数は一時的に制限されています。定期的に登録可能なノード数を増やしていきますので、またその時に挑戦をしてください。]

### When I try to register my Node I see an Error “Node version `1.2.0` or greater required” (status code 426)?

### [ノードを登録しようとしたところ、“Node version 1.2.0 or greater required” (status code 426)というエラーが出てしまいました。]

To register, you must run the latest supported version of the Node software. Please upgrade and try again.

[ノードの登録のためにはノードのソフトウェアを最新版にする必要があります。ノードをアップグレードして再度登録してみてください。]

### When I try to register my Node I see an Error “TNT address `ETH_ADDRESS` does not have the minimum balance of `5000` TNT for Node operation” (status code 403)?

### [ノードを登録しようとしたところ、“TNT address `ETH_ADDRESS` does not have the minimum balance of `5000` TNT for Node operation” (status code 403)というエラーが出てしまいました。]

The Ethereum address associated with your Node does not have the minimum required TNT balance. Please assign TNT to this address before trying again.

[ノードに紐づけられたイーサリアムアドレスは、規定量以上のTNTを保有している必要があります。使用するアドレスに有効量のTNTを保持させた状態で、再度登録をしてみてください。]

### When I try to register my Node I see an Error “the Ethereum address provided is already registered” (status code 409)?

### [ノードを登録しようとしたところ、“the Ethereum address provided is already registered” (status code 409)というエラーが出てしまいました。]

Registration requires each Node to have a unique Ethereum address. Please create a new address, send the proper minimum balance of TNT to the address, and try again.

[ノード登録に際して、それぞれのノードは個別のイーサリアムアドレスが紐づけられている必要があります。新たなイーサリアムアドレスを作成し、そのアドレスに規定を満たした量のTNTを送金してから再度登録作業を行なってください。]

### When I try to register my Node I see an Error “the public URI provided is already registered” (status code 409)?

### [ノードを登録しようとしたところ、“the public URI provided is already registered” (status code 409)というエラーが出てしまいました。]

Registration requires each Node to provide a unique IPv4 address. Please ensure that the public URI in your `.env` file is unique to your Node, and try again.

[ノード登録に際して、それぞれのノードは個別のIPv4アドレスを有している必要があります。.envファイルに記述したパブリックURIがほかで使用されていない唯一のものであることを確認して、再度登録作業を進めてください。]

### When I try to register my Node, I see errors with status code 429, what does this mean?

### [ノードを登録しようとしたところ、status code 429のエラーが出てしまいましたがこれはなんですか？]

The 429 status code indicates that your have exceeded the permissible rate limits for our API. This will clear according to the rate limit rules automatically over time for your IP address.

[Status code 429はあなたが我々のAPIのレート制限を超えてしまったことを意味します。この状態は時間がたてばレート制限の規定に沿って自動で解除されます。]

## Installation/Setup【インストール/セットアップ】

### How much RAM does my Node server need?

### [ノードを動かすサーバに必要なRAMはどれくらいですか？]

Nodes should have at least 1GB of RAM available. Servers with less than 1GB of RAM are not supported. Even servers with 1GB of RAM will likely need a swap file configured to avoid RAM starvation. See other answers related to RAM on this page.

[ノードを動かすのには最低でも1GB (RAM)が使用可能であることが必要です。1GB (RAM)未満のサーバでの動作はサポートしていません。また、1GB (RAM)であってもRAMの枯渇を防ぐためにスワップファイルの設定が必要となる可能性があります。より詳細な内容は、このページ内のRAMに関する他の回答を参照してください。]

### Can I run more than one Node on a single server using a single IP address?

### [1つのIPアドレスしか持たない1つのサーバ内で複数のノードを走らせることは可能ですか？]

No. We do not allow Nodes to register that do not have a unique public IP address specified in their configuration. We do not allow Nodes to register with DNS names (which may mask the use of a single server to host multiple Nodes).

[できません。固有のパブリックIPアドレスを持たないノードは登録できません。また、DNSでの登録もできません（一つのサーバで複数のノードを有するケースを見分けることができないためです）。]

Running more than one Node on a single server is not aligned with our mission to provide an efficient infrastructure for anchoring hashes of data to public blockchains at scale.

[単一のサーバ内で複数のノードを起動することは、パブリックブロックチェーンにデータのハッシュを記録するという効率的な基盤技術を大きな規模で提供するという我々の目的に沿っていません。]

### How do I edit the `.env` file?

### [`.env`ファイルはどのように編集すればよいですか？]

One of the simplest tools for editing files is called `nano`. Check out the following links for some potentially helpful information.

[Linuxであれば、気軽に使えるエディタの一つとしてnanoが挙げられます。Nanoの利用に関して下記のリンクが有用ですのでご参照ください。]

* [Linux Commands for Beginners: 05 - Nano](https://www.youtube.com/watch?v=45KO4KO2DTo)
* [The Beginner’s Guide to Nano, the Linux Command-Line Text Editor](https://www.howtogeek.com/howto/42980/the-beginners-guide-to-nano-the-linux-command-line-text-editor/)

### How do I use SSH?

### [どうやってsshを使ったらいいでしょうか。]

SSH is an essential tool when logging into remote servers. These days its hard to do it without SSH. The following guide from Digital Ocean is pretty helpful in getting started. Using SSH is a deep topic, but don't be afraid you can learn the essentials for logging in to a server securely in a little while.

[sshの利用はリモートサーバにログインする時に必須です。最近の技術状況を考えるとsshなしにこういった作業を行うのは難しいでしょう。下に挙げたDigital Oceanのガイドがこの点に関して非常にわかりやすくまとまっています。sshの利用は奥が深いですが、安心してください。サーバに安全にログインするための基本事項を学ぶのにそんなに時間はかかりません。]

* [SSH Essentials: Working with SSH Servers, Clients, and Keys](https://www.digitalocean.com/community/tutorials/ssh-essentials-working-with-ssh-servers-clients-and-keys)

### How do I make sure my system time is accurate?

### [自分の利用しているシステム内の時刻が正確であることをどうやって確認したらよいですか？]

Linux servers use a system service known as the Network Time Protocol (NTP) for synchronizing themselves to extremely accurate time sources. It is quite easy to setup a server so that it will stay within milliseconds of the International Atomic Clocks.

[Linuxサーバは正確な時刻の同期のためにNetwork Time Protocol (NTP)と呼ばれるシステムを使用します。これにより国際原子時とのズレを数ミリ秒以内に保つことが容易になります。]

For Chainpoint Nodes we recommend using the public NTP time servers provided by Google. This will ensure that your servers are as close to Tierion Core server time as possible. Your Node will be continuously audited to ensure that it is within tolerances. Please take a moment to setup NTP to ensure you stay eligible for rewards over time.

[Chainpoint Nodeを走らせるに当たって、Googleが提供するパブリックNTP timeサーバを利用することを推奨します。これによりサーバの時刻をTierionのコアサーバと自信のサーバの時刻のズレを可能な限り常に小さくすることが可能になります。あなたのノードは持続的に時刻のズレがコアサーバに対して許容範囲内かどうかを監視されます。リワードを得る権利を持続的に有するために、ぜひあなたのサーバにNTPをセットアップしていただければと思います。*翻訳者注：2018/1/5現在のバージョンのChainpoint Nodeでは、サーバ内にNTPが起動していない場合、自動で自身システム内でNTPを起動するため、この設定は必須ではありません。]

* [Google Public NTP](https://developers.google.com/time/)
* [How to Configure NTP for Use in the NTP Pool Project on Ubuntu 16.04](https://www.digitalocean.com/community/tutorials/how-to-configure-ntp-for-use-in-the-ntp-pool-project-on-ubuntu-16-04)

### How do I upgrade a Node?

### [ノードのアップグレードはどのようにやったらよいでしょうか？]

Node's are periodically updated. The process of upgrading a Node is relatively simple.

[ノードは定期的にアップデートされます。自分のノードへのアップデートの反映は、下記のように簡単なコマンドを実行するだけで可能です。]

```
# cd into your Node directory
cd ~/chainpoint-node

# Upgrade & Restart Node
make upgrade

# check the logs to see that everything is running ok
# and type 'control - c' when done watching logs
make logs
```

## TNT Rewards, Balances and Credits【TNTリワード・残高・クレジット】

### Is it possible to receive a TNT reward if my Node has not received any hashes?

### [ノードがハッシュを受け取ったことがなくてもリワードをもらうことはできますか？]

Yes.

[できます。]

### I sent too much TNT which were converted to credits. I changed my mind, can I have them back?

### [クレジットのために大量のTNTを送ってしまいました。気が変わったので返して欲しいのですが。*翻訳者注：2018/1/5現在クレジット機能は停止しており、クレジットのための送金は必要ありません。]

Sorry, no undo's in Blockchain.

[すいませんが、ブロックチェーンにやり直しは存在しません。]

### Can I check the credit balance on my Node?

### [自分のノードのクレジット残高はどうやって調べたらよいですか？ *翻訳者注：2018/1/5現在クレジット機能は停止しており、全てのノードのクレジット残高は毎日86400クレジット(毎秒1クレジットで1日で使い切るクレジット量)へリセットされています]

Please upgrade to the latest Node release. You will now see reflected in the logs your current credit balance. It will be displayed after every HTTP call to the Core API that submits a hash. The log entry will look like:

[ノードを最新版にアップグレードしてください。ノードのログに現在のクレジット残高が記載されています。クレジット残高はハッシュを送るコアAPIへのHTTPコールの後ろに表示されます。下記のように表示されます。]

```
chainpoint-node_1  | 2017-09-17T21:54:08.511567316Z Hash submitted to Core: hash_id_core: bb4fa780-9bf2-11e7-8050-018a1e20efd3 remaining credits: 200
```

### Can I check the health of my Node in the audit system?

### [自分のノードがコア側の検証システムに正しく認識されているかを確認する方法はありますか？]

Node health checks are currently unavailable.

[ノードの状態をチェックするための機能は現在一時的に使用不能となっています。]

### Has my Node been selected to receive a TNT reward?

### [自分のノードがリワードをもらったかどうかはどうやって確認したらいいですか？]

Check the Etherscan.io page for `Token Transfers` for your Node's address. If you have received any TNT rewards you will see an `IN` transfer of `Tierion Network Token`.

[Etherscan.ioのページで自分のノードのアドレスの`Token Transfers`を確認してください。もしリワードをもらえていれば、`Tierion Network Token`の受け取りが記録されているはずです。]

`https://etherscan.io/address/0xYOUR_ETHEREUM_ADDRESS_HERE#tokentxns`

Nodes with version 1.3.3 or higher will also now log rewards to the Node console.

[1.3.3以上のバージョンのノードでは、ノードのコンソールにリワードが記録されます。]

## Operating and Monitoring a Node【ノードの管理・モニタリング】

### I am seeing `WARNING : Orphan container` messages in the logs.

### [ログに” `WARNING : Orphan container`”と出て来ましたが大丈夫ですか。]

We utilize two `docker-compose.yaml` files, one for the main application, and one that is only used if `ntpd` is not running on your system. In such a case we'll start an `ntpd` daemon in a docker container for you. When shutting down the main Node application Docker Compose will complain about this `orphan container` (which is not managed by the primary config). This warning can be safely ignored (the Docker team is working on a fix for this).

[ノードのシステムには2つの`docker-compose.yaml`存在しており、1つはメインのアプリケーションに対して動作しており、もう一つは`ntpd`がシステム内で動作していない場合に動作します。`ntpd`が動作していない場合、dockerコンテナ内で`ntpd` daemonが動作します。メインのノードアプリケーションがシャットダウンされた場合、Docker Composeは`orphan container`（このcontainerはこれまでの設定によって管理されるものではありません）の存在に対して警告を出します。よってこの警告は無視して大丈夫です（Dockerチームは現在この修正を行っています）。]

### I am seeing `Range Error, Array Buffer allocation failed...` messages in the logs. What gives?

### [ログに`Range Error, Array Buffer allocation failed...`と出て来ましたが大丈夫ですか。]

This may be memory related.

[これはメモリ関連の問題に起因している可能性があります。]

You might want to increase the RAM on your server and/or add a Swap file. See 

[サーバのRAMを増やすか、スワップファイルの設定が必要な場合は下記を参照してください。]

[https://www.digitalocean.com/community/tutorials/how-to-add-swap-space-on-ubuntu-16-04](https://www.digitalocean.com/community/tutorials/how-to-add-swap-space-on-ubuntu-16-04)

### I am seeing `Killed` or `Error 137` in my Node logs.

### [ログに`killed`とか`Error 137`とか出て来ましたが大丈夫ですか。]

This likely means that your Node has been killed by the Linux OOM (Out Of Memory) reaper. See

[ノードがLinux OOM (Out Of Memory) reaperによって停止させられてしまっている可能性があります。下記のリンクを参照してください。]

[https://bobcares.com/blog/error-137-docker/](https://bobcares.com/blog/error-137-docker/)

You might want to increase the RAM on your server and/or add a Swap file. See 

[サーバのRAMを増やすか、スワップファイルの設定が必要な場合は下記のリンクを参照してください。]

[https://www.digitalocean.com/community/tutorials/how-to-add-swap-space-on-ubuntu-16-04](https://www.digitalocean.com/community/tutorials/how-to-add-swap-space-on-ubuntu-16-04)

### Has my Node received any hashes?

### [ノードがハッシュを受け取ったかどうかはどうやって確認したらいいですか？]

You can scan your logs for an entry that shows `aggregation` events. Aggregation is what happens when one or more hashes come in, and new Merkle tree is built.

[ログから`aggregation`で抽出すると該当部分を得ることができます。Aggregationはハッシュを受け取り、新たなマークルツリーが確立された時に起こるイベントです。]

`[sudo] sudo docker-compose logs -t | grep -i 'aggregation'`

### How can I find and backup my private Node Authentication Key?

### [自分のノードの登録キーはどのように確認できますか？また、どのようにバックアップしたらよいですか？]

Documentation on the import/export of authentication keys can be found in the [README](https://github.com/chainpoint/chainpoint-node#node-authentication-keys).

[登録キーのインポート/エクスポートについては[README](https://github.com/chainpoint/chainpoint-node#node-authentication-keys)に記載されています。]

### How can I re-import my private Node Authentication Key if I've moved to a new machine or wiped my data?

### [サーバを引っ越した時やデータが消失した場合にどのように登録キーを再インポートしたらいいですか？]

Documentation on the import/export of authentication keys can be found in the [README](https://github.com/chainpoint/chainpoint-node#node-authentication-keys).

[登録キーのインポート/エクスポートについては[README](https://github.com/chainpoint/chainpoint-node#node-authentication-keys)に記載されています。]

### How can I escape from viewing `make logs`?

`make logs`でログが記述されていく画面からどうやって離脱したらいいかわからないのですが？

Press the `control` + `c` keys at the same time.

[Control と cを同時に押すことで終了できます。]

### I see an error like `ERROR: Couldn't connect to Docker daemon at http+docker://localunixsocket`. Help?

### [`ERROR: Couldn't connect to Docker daemon at　http+docker://localunixsocket.`というエラーが出ました。どうしたらいいですか？]

If you see an error such as:

[下記のようなエラーが出た場合、]

```
ERROR: Couldn't connect to Docker daemon at http+docker://localunixsocket - is it running?

If it's at a non-standard location, specify the URL with the DOCKER_HOST environment variable
```

This likely means that you tried to run a Docker command but your local user doesn't have permissions to control Docker or `docker-compose`. Try adding `sudo` at the front of your command.

[ローカルユーザーの権限ではdocker または`docker-compose`を実行できない可能性があります。コマンド実行時に先頭に`sudo`をつけてみてください。]
