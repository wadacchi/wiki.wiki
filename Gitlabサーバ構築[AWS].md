* (VPC作成)

* sg作成

* サブドメインの作成

* EIPの取得

* EC2サーバ作成

* EIP付与

* ツールのインストールと導入

```
# EIPを付与するとSSHできなくなる
https://qiita.com/wnoguchi/items/690f3f4651f8f11e4ed3

# httpd
sudo yum -y install httpd

sudo systemctl enable httpd.service
sudo systemctl start httpd.service

# Gitlab(CentOS7)
https://about.gitlab.com/install/#centos-7

sudo yum install -y curl policycoreutils-python openssh-server 
sudo systemctl enable sshd 
sudo systemctl start sshd

curl https://packages.gitlab.com/install/repositories/gitlab/gitlab-ee/script.rpm.sh | sudo bash   

sudo EXTERNAL_URL="http://gitlab.swada-region.com" yum install -y gitlab-ee

sudo systemctl stop httpd.service
```

ブラウザで確認。

* runnnerサーバ構築