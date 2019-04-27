
[Docker hub AmazonLinux[公式]](https://hub.docker.com/_/amazonlinux)


1. 

ECRでリポジトリの作成

2.

AWS CLI が使用できるようにツールをインストール

* [AWS CLI install](https://docs.aws.amazon.com/ja_jp/streams/latest/dev/kinesis-tutorial-cli-installation.html)

3.

IAMでECSで使用するユーザの作成、ECSの権限を付与する。

```
 AmazonEC2FullAccess
 SecretsManagerReadWrite
 AmazonEC2ContainerRegistryFullAccess
 AmazonECS_FullAccess
```

4.

* [AWS config](https://docs.aws.amazon.com/ja_jp/cli/latest/userguide/cli-chap-configure.html)

aws configで作成したIAMのキーを登録

```
[ec2-user@ip-172-31-21-171 ~]$ aws configure
AWS Access Key ID [None]: ****************
AWS Secret Access Key [None]: ****************
Default region name [None]: ap-northeast-1
Default output format [None]: json
```

5.

$(aws ecr get-login --no-include-email --region ap-northeast-1)
docker build -t swada-test-01 .

