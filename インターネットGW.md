インターネットゲートウェイは静的NATである。一方NATゲートウェイは動的NAPTである。

EC2インスタンスにパブリックIPを割り当てられるが、これは実際はNATでアドレス変換するための情報であるのでifconfigなどでは確認できない。

インターネットGWを割り当てることで、このNATが動作する。


> パブリック IPv4 アドレスは、コンソールのネットワークインターフェイスのプロパティとして表示されますが、NAT によってプライマリプライベート IPv4 アドレスにマッピングされます。したがって、インスタンスのネットワークインターフェイスのプロパティを、たとえば ifconfig (Linux) または ipconfig (Windows) を通して調べてみると、パブリック IPv4 アドレスは表示されていません。インスタンス内からインスタンスのパブリック IPv4 アドレスを確認するには、インスタンスのメタデータを使用できます。


Amazon EC2 インスタンスの IP アドレッシング
https://docs.aws.amazon.com/ja_jp/AWSEC2/latest/UserGuide/using-instance-addressing.html#concepts-public-addresses



> プライベート IP アドレスとパブリック IP アドレスの間には違いがあります。インターネットとの通信を有効にするには、ネットワークアドレス変換 (NAT) を介してパブリック IPv4 アドレスをプライマリプライベート IPv4 アドレスにマップします。

VPC の IP アドレス指定
https://docs.aws.amazon.com/ja_jp/vpc/latest/userguide/vpc-ip-addressing.html#vpc-public-ip

【図解/AWS】インターネットGWとNAT-GWの違い〜各メリット、パブリックサブネットとは〜
https://milestone-of-se.nesuke.com/sv-advanced/aws/internet-nat-gateway/


NAT，NAPTのアドレス変換方式
https://www.alaxala.com/jp/techinfo/archive/manual/AX2000R/HTML/KAISETSU/0174.HTM