# CloudFrontの貯まったポイント

ここではCloudFrontの設定をするタイミングで困ったポイントを紹介します

## 証明書の発行

CloudFront→ALB間の通信において、HTTPとHTTPSの２つの通信が選択可能です。最も簡単なのはHTTPで通信をしてしまうことなのですが、この設定ではセキュアな通信ではなくなってしまういます。そこで、CloudFront→ALB間の通信をHTTPSにしようと考えました。

普通に（？）考えれば、AWS Certificate Manager (ACM)を用いてALBの証明書を発行すればいいと考えます。

ところが、証明書を発行してアタッチしてもCroudFrontで502エラーがでる事態になりました。

これを解決する時に参考にしたのが (Amazon CloudFront・Application Load Balancer（ALB）間の通信をHTTPS化してみた)[https://dev.classmethod.jp/articles/cloudfront-alb-https-enabled/] です。ざっと要約すると、

1. ALBの証明書を、ALBをホストしたリージョンに作る
2. CloudFrontのディストリビューションの証明書を「us-east-1」に作成する
3. Amazon Route 53で