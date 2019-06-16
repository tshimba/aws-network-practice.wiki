アウトバウンドのインターネットへのアクセスは許可する。

パブリックサブネット（IGWが付いたサブネット）を１つ作る。そこにNATゲートウェイを作る

プライベートサブネットのデフォルトゲートウェイにNATゲートウェイを指定する。

yumやAWSのAPIコール時に以下のURLを見ている。

- https://rhui2-cds01.ap-northeast-1.aws.ce.redhat.com
- https://rhui2-cds02.ap-northeast-1.aws.ce.redhat.com
- *.amazonaws.com
- *.ap-northeast-1.amazonaws.com
- *.s3-ap-northeast-1.amazonaws.com