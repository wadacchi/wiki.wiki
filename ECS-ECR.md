## ECRでリポジトリ登録

[Docker hub AmazonLinux[公式]](https://hub.docker.com/_/amazonlinux)


1. ECRでリポジトリの作成

2. AWS CLI が使用できるようにツールをインストール

* [AWS CLI install](https://docs.aws.amazon.com/ja_jp/streams/latest/dev/kinesis-tutorial-cli-installation.html)

3. IAMでECSで使用するユーザの作成、ECSの権限を付与する。

```
 AmazonEC2FullAccess
 SecretsManagerReadWrite
 AmazonEC2ContainerRegistryFullAccess
 AmazonECS_FullAccess
```

4. aws configで作成したIAMのキーを登録

* [AWS config](https://docs.aws.amazon.com/ja_jp/cli/latest/userguide/cli-chap-configure.html)

```
[ec2-user@ip-172-31-21-171 ~]$ aws configure
AWS Access Key ID [None]: ****************
AWS Secret Access Key [None]: ****************
Default region name [None]: ap-northeast-1
Default output format [None]: json
```

5. 以下、ECRチュートリアルそのまま。

```
レジストリに対する Docker クライアントの認証に使用するログインコマンドを取得します。
macOS または Linux システムの場合は、AWS CLI を使用します。
$(aws ecr get-login --no-include-email --region ap-northeast-1)

注意: AWS CLI の使用時に "Unknown options: --no-include-email" というエラーが表示される場合は、最新バージョンがインストールされていることを確認してください。詳細 
以下のコマンドを使用して、Docker イメージを構築します。一から Docker ファイルを構築する方法については、「こちらをクリック 」の手順を参照してください。既にイメージが構築されている場合は、このステップをスキップします。
docker build -t swada-test-01 .

構築が完了したら、このリポジトリにイメージをプッシュできるように、イメージにタグを付けます。
docker tag swada-test-01:latest 042040773565.dkr.ecr.ap-northeast-1.amazonaws.com/swada-test-01:latest

以下のコマンドを実行して、新しく作成した AWS リポジトリにこのイメージをプッシュします。
docker push 042040773565.dkr.ecr.ap-northeast-1.amazonaws.com/swada-test-01:latest

```

6. 動作確認

```
docker run -p 80:80 swada-test-01
```

以下、無視できる。EC2インスタンスのpublicIPでブラウザ確認。
```
AH00558: httpd: Could not reliably determine the server's fully qualified domain name, using 172.17.0.2. Set the 'ServerName' directive globally to suppress this message
```

## ECSでクラスター、サービス作成

* [AWS】DockerイメージをECRヘデプロイするCI環境をCodePipelineで構築する【Docker】](https://yoshinori-satoh.com/ci_by_codepipeline_on_aws/)

* [ECS+ECR環境でDockerコンテナをデプロイする](https://qiita.com/furu8ma/items/6dcf596ee67780e8807f)