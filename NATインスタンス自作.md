```
sudo yum install -y firewalld
sudo systemctl enable firewalld
sudo systemctl start firewalld
sudo systemctl status firewalld

sudo -i
firewall-cmd --zone=external --change-interface=eth0
firewall-cmd --zone=external --add-masquerade --permanent
firewall-cmd --reload
```

* インスタンスを選択
* アクション→ネットワーキング→送信元/送信先の変更チェック
* 「ソース/宛先チェックの無効化」で「はい、無効化する」を選択

https://qiita.com/gurere/items/3584df990c98965e785b
