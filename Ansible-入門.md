対象のサーバとansibleサーバを作成しておく。

以下、ec2-userで実施

## hostの指定

`vi hosts`

```
[web]
52.197.182.235
```

## hostnameだけでsshできるように

`vi .ssh/config`

```
Host web
  HostName 52.197.182.235
```

## ec2構築時のキーではsshできないので、以下
```
ssh-keygen -t rsa
ssh-copy-id -i ~/.ssh/id_rsa.pub ec2-user@52.197.182.235
```

## SSH接続確認

`ansible all -m ping`

## ansible playbookのsyntax check

`ansible-playbook playbook.yml --sysntax-check`

## ansible dry run

`ansible-playbook playbook.yml --check`