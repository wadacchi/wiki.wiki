AmaoznLinux2

* Nginx
https://dev.classmethod.jp/articles/install-nginx-on-amazon-linux2-from-extras-repository/

* PHP
https://aws.amazon.com/jp/premiumsupport/knowledge-center/ec2-install-extras-library-software/

* MySQL5.7
https://qiita.com/2no553/items/952dbb8df9a228195189

* wordpress permission設定
https://qiita.com/yhay81/items/1c0634fabc08c7550447

'''
// パーミッション設定
sudo usermod -a -G nginx ec2-user
sudo chown -R nginx /var/www
sudo chgrp -R nginx /var/www
sudo chmod 2775 /var/www
'''

* git 登録
https://qiita.com/rf_p/items/7492375ddd684ba734f8