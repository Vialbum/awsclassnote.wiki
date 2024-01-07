## route 53

先開啟EC2(www伺服器那台)。之前在做存取的時候，通常都是使用IP直接開啟網頁，但IP其實可以換成我們的domain name。

route 53 -> test.patrick1218.store -> value

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/697197be-1d57-42fe-99a8-9367dd8e075f)

將他配置上去後，這台EC2所架設的www就不只可以使用IP連結，亦可以使用domain name連結。(如圖)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/6010f7d6-e57d-4747-8aff-fe771beefa8a)

之後我們新增一個新的record ( route 53 > Host Zone > patrick1218 > create record)

名字叫做test2，type選擇CNAME。

type = CNAME = 同一台主機下的別名 如 [www.a.com](http://www.a.com/) 和 ftp.a.com。

TTL = 快取存取時間多久，300 = 5m，越久就可以減少再次查詢的時間，缺點就是伺服器IP不要亂變動，若是有變，則會無法及時反應伺服器IP。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/fcf5f43b-a2d4-48ed-ad69-9cf15f51d657)

配置完後去查詢他，就可以得到下圖的結果。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/d137c678-2beb-4a01-93bd-f87af684bd47)

若是有設負載均衡器或一些特別的機制 TTL就不要設太長。

## dig指令

使用dig指令可以看到一些藏的比較深的東西，顯示出的結果就有剛剛我們配置的test1。和TTL時間等。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/b8965766-f693-4c48-84b5-6c7db2738033)

## alias

alias 是 AWS 特有的功能，預設關閉，傳統使用的是domain name，在使用服務時，前面一定要加個文字(a..b..abc..)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/891c1e5a-d739-4951-928e-9c14d617980d)

但是對alias來講，跟下面的bucket一樣，要到bucket裡面創建一個與你的域名一模一樣的容器，並且照著步驟去做，就可以做出下圖。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/9005934b-af0e-4522-bba4-22c63afb7189)

alias應用的場合很多，例如期中前我們做的負載均衡器等，也可以綁在上面。

## bucket

創建一個bucket，來為了以後網頁要用的網址做準備(容器名稱要跟網址一樣，如老師的blog.smallko.online)

因為要開網頁，所以底下的設定要將他取消打勾(公開)，創建完後也要像上禮拜一樣去做新增(bucket policy)，允許其他地方做存取，並且要將靜態網頁設置成index.html

```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "PublicReadGetObject",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::blog.patrick1218.store/*"
        }
    ]
}
```

接著我們上傳給這個容器一個網頁。 index.html 裡面裝著 hello world 2023 12 12。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/aeb5eaef-d6d7-4ffe-85fd-653eaa633479)

這樣我們就像上圖中可以使用他提供網址開啟連結，但這樣不能跟我們的網域連結，因此我們需要去route 53裡create record

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/f27578af-bce2-4675-b223-1e447762e89c)

調整成上圖的設定後，他就可以使用blog.patrick1218.store來連結到剛剛的bucket了。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/b9117afe-0da0-4018-abef-b7f820611c05)

## 負載均衡

不一定只有負載均衡器才能做負載均衡，DNS也可以。

在create record處，將名字設為weighted

value則調為第一台ec2。TTL設成60，Routing policy設為Weight。

Geolocation 地區優先

Latency 會根據延遲較小的去回傳IP給使用者

Failover 會根據伺服器狀況來回傳數據，假設有兩台server，原本應該是S1回傳，因為S1掛了，這時就會回傳S2給使用者。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/947c1973-de97-4201-a4f6-ea95d94684d6)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/0443d641-148f-44f2-a63f-98d219155433)

第二台和第一台設定相同，vaule換為自己那台的IP。

這時就可以開啟自己的虛擬機，去打指令

```
curl weighted.patrick1218.store
```

他就會隨著TTL時間，去分配兩個伺服器工作

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/832be250-c3f4-49d0-9b46-7e51a2130092)

正常來說他會隨著時間兩個之間切換

## CloudFront

打開CloudFront並開啟創立頁面，將剛剛做的blog.patrick1218.store的static website hosting複製起來。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/df00f880-4dc1-485c-b9e1-c18eb25d8f6a)

複製下來後將前面的https://刪除掉。

下面的基本上都可以不用動，除了WAF(網路防火牆)，我們主動將這個關掉。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/34d1b66e-b8f0-4477-a394-5187df5fc842)

還有default root object，將他設成index.html。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/d43a603c-ae2f-457f-8a6f-8b3184a5cd09)

跑好之後，我們可以用他給的DNS位置去查詢。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/1c322dc0-f98c-4dca-a246-87da57302034)


和之前做的bucket一樣。

我們現在在做的是，透過CDN連結最近的網站，隨後去連結網站。

原本的容器是直接在加州(我們選擇的區域)。

## https

我們剛才架的站通常都只有http，沒有https，那如果我們要用https來加密一些比較隱密的文件，那我們也可以在AWS上完成。

首先進入 Certificate Manager -> Request a Certificate

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/2dc0e73a-fa61-4d2d-9101-ab21a930c3f1)

用剛剛的blog.patrick1218.store來測試，將他填入domain name的地方。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/0cee3976-a27a-4c42-88d5-b46822d6e39a)

下面選擇DNS驗證(另一個是email)，由於之前已經將godaddy上的放到AWS上，所以可以直接驗證(需要時間)。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/2ccd5938-ddfb-450c-9008-9e2bdac164cc)

使用他的create record。

這樣我們回到route 53上查看，會發現不用手動配置，他已經在上面了

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/c80c728e-e0b5-4410-ba54-2ccada420fab)

等到他issue，就是好了。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/e83170a1-592b-494f-a16f-c3c185bc9d5d)

接著去到cloudfront上，將blog.patrick1218.store加入，下面的選項也是一樣，只有幾個地方要特別注意。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/ad31a1dc-68d8-48b7-81ce-bb78357336c8)

要記得在viewer裡將HTTP轉為HTTPS。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/3f2e85c9-ae3d-4747-affc-7c2ba021faa5)

### 記得選擇證書，不然就白做了。Custom SSL certificate

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/60ef3992-5308-4b46-9e4d-fc6689fa9ea6)

都沒問題就可以create了。

接著我們等他部屬完，就可以藉由網址來連結(https安全性高)。

去Hosted Zone裡，新增一個CNAME的record。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/a2220105-dc73-46a1-bbfd-db05acff8b85)


value裡面的網址是cludefront給的DNS位址。

接著再把cloudfront裡的alternative domain name加入DNS，blog.patrick1218.store，之後按儲存。

接著直接輸入我們的https://blog.patrick1218.store，就可以開啟下圖的網站。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/42097285-69cc-49c2-9f8f-196487d05d70)


