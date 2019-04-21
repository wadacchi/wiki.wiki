# GitlabでrunnnerでCIするまで

[GitLab Runner Document](https://docs.gitlab.com/runner/)

[GitLab CIでユニットテストを自動化する](https://techblog.nhn-techorus.com/archives/12531)

[GitLab RunnerでCI/CDしてみる(前編)](https://dev.classmethod.jp/ci/gitlab-runner-ci-cd-1/)

以下上記サイトを参考に実施

runner用のmicroサーバを構築する

# Docker install

```
sudo amazon-linux-extras install docker -y
sudo systemctl enable docker
sudo systemctl start docker
```

# GitLAb Runner install

```
sudo wget -O /usr/local/bin/gitlab-runner https://gitlab-runner-downloads.s3.amazonaws.com/latest/binaries/gitlab-runner-linux-amd64
sudo chmod +x /usr/local/bin/gitlab-runner
sudo useradd --comment 'GitLab Runner' --create-home gitlab-runner --shell /bin/bash
sudo /usr/local/bin/gitlab-runner install --user=gitlab-runner --working-directory=/home/gitlab-runner
sudo systemctl enable gitlab-runner
sudo systemctl start gitlab-runner
```

ソース管理に使用しているGitLabに先ほどインストールしたGitLab Runnerを登録します。 登録時に必要になるので、事前にGitLabの画面からトークンを確認しておきます。 トークンはGitLabの画面の「Settings」→「CI/CD」→「Runnsers　settings」から確認できます。

```
sudo /usr/local/bin/gitlab-runner register \
  --url http://gitlab.swada-region.com/ \
  --registration-token 8WE4c6iAxNHDZvXCHjFe \
  --executor docker \
  --description "Docker-in-Docker" \
  --docker-image "amazonlinux:latest" \
```

全てEnterで登録

ファイル等の詳細は以下リポジトリ参照

http://gitlab.swada-region.com/swada/swada-test/tree/master