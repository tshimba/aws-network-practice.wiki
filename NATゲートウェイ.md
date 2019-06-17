アウトバウンドのインターネットへのアクセスは許可する。

パブリックサブネット（IGWが付いたサブネット）をprivateと同じだけ作る。そこにNATゲートウェイを作る
https://www.slideshare.net/AmazonWebServicesJapan/aws-black-belt-online-seminar-2017-amazon-vpc#75

プライベートサブネットのデフォルトゲートウェイに同じゾーンのNATゲートウェイを指定する。

yumやAWSのAPIコール時に以下のURLを見ているため、要所要所でインターネットへの接続が必要

- https://rhui2-cds01.ap-northeast-1.aws.ce.redhat.com
- https://rhui2-cds02.ap-northeast-1.aws.ce.redhat.com
- *.amazonaws.com
- *.ap-northeast-1.amazonaws.com
- *.s3-ap-northeast-1.amazonaws.com