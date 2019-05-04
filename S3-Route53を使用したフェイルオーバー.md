## S3バケットの作成

* S3にバケットを作成する、このバケット名は使用するドメイン名と一緒でなければならない。
今回の場合、www.swada-region.com(バケット名、兼、ドメイン名)

* バケットを作成後に、「プロパティ」->「Static website hosting」で「このバケットを使用してウェブサイトをホストする」にチェックを入れてから「インデックスドキュメント」「エラードキュメント」に公開するsorryページのページを記載する。 (今回の場合、index.html)

* 「パブリックアクセス設定」で4つにチェックが付いているので、全てチェックを外して保存する。

* 「アクセス権限」->「アクセスコントロールリスト」->「パブリックアクセス」で権限の変更をしておく。(全てにチェックを入れる)

* 「パケットポリシー」で以下をコピペして保存しておく。

```
{
    "Version": "2008-10-17",
    "Statement": [
        {
            "Sid": "AddPerm",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::「バケット名」/*"
        }
    ]
}
```

## Route53の設定

### プライマリーの作成

* 本番用に作成したドメインで「ルーティングポリシー」で「フェイルオーバー」にする。

* 「フェイルオーバーレコードタイプ」を「プライマリー」にチェック。セットIDはそのままで良い。(自動入力)

* 「ターゲットの正常性の評価」を「はい」に設定。「ヘルスチェックとの関連付け」を「いいえ」に設定。

### セカンダリーの作成

* 「レコードセットの作成」をして本番ドメインと同じでレコードを作成する。

* 「エイリアス」を「はい」に設定して「エイリアス先」を作成したS３のバケットに指定する。

* 「ルーティングポリシー」は「フェイルオーバー」で「フェイルオーバーレコードタイプ」を「セカンダリ」に設定。

* 「ターゲットの正常性の評価」を「いいえ」に設定。「ヘルスチェックとの関連付け」を「いいえ」に設定。


## CloudFront作成

新規でCloudFrontを作成し、以下の設定にする。

```
Origin Domain Name：S3のバケット名
Origin Path：
Origin ID：自動的に埋まります
Restrict Bucket Access：Yes
Origin Access Identity：Create a New Identity
Comment：自動的に埋まります
Grant Read Perimssions on Bucket：Yes,Update Bucket Policy
Origin Custom Headers：任意
```

後は、httpdをstopする等を実施して、sorryページが表示されるか確認する。


【参考】
* [HTTPS + Route53フェイルオーバーでsorryページを表示する](https://qiita.com/t_okkan/items/edf531aac8cfe2ff41ab)