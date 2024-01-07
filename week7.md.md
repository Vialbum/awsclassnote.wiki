## ASG

scale up, scale down 擴張和縮小

假如伺服器其中有一台突然出事。無法附載，那麼ASG可以幫你生成新的機器來準備負載你的服務。幫你維持最基本的服務人數

EC2 > Auto scaling Group

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/a09f6e01-001e-4008-a409-61cac5dd9040)

建立啟動模板。(可以選擇自己的鏡像檔來供服務使用)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/01467632-5402-421b-8f3d-f5caf8b80563)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/17d46ead-dde6-4a9c-aa70-0b5b30a56314)

subnet 先不選，後面設置

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/3a5e57c5-5a57-45f0-98c5-26f550a541c1)

userdata內填入

```

#!/bin/bash
yum update -y
yum install -y httpd.x86_64
systemctl start httpd.service
systemctl enable httpd.service
echo “Hello World from $(hostname -f)” > /var/www/html/index.html
```

回到剛剛填範本的地方，將剛剛創建的範本丟入。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/b335d597-3f0f-4d62-bc3f-090d5a346190)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/03df5227-b184-43f4-b428-6cd7683d1a4d)

選擇testvpc，下面的地區選擇1a，1c。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/dd550ae6-5786-41b7-a3a0-d989bb01f69f)

直接按NEXT。

接著設定你要的大小，後面就可以全部按NEXT。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/c11be2b1-d377-4669-a8a9-9bd357f4ede0)

## 實驗

ASG創建完後，將一台他開啟的ec2關閉，他會偵測到情況並且自己在創立一個新的ec2

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/fb2e0af3-ebed-4600-a068-b0d80b172541)

回到剛才的範本，修改一下sg，因為剛才沒有開啟ssh權限

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/b1732b0f-ac5e-47e1-afa6-9fdb10d04539)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/86bcf7df-c6e2-4556-8c24-f009e537ebc8)

創建新的asg，template選擇剛剛生成的。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/3aac41c2-eb7f-49ac-939b-18ee2e2ac914)

設定同上

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/07e0a60d-c08f-4c18-b3fa-351357f83d6f)

唯一要設定的東西就是cpu target，設為70後就可以創立一個asg。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/e660c165-79f8-4fa1-bf53-cc465f24f03f)

然後測試網頁是否有自動開啟

接著要把cpu負載弄高，因此我們要開啟虛擬機來連線。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/a55ef7e3-0d88-455d-a3a0-f7f377778d02)

登入隨意一台由asg生成的主機，執行指令

```
sudo yum install stress -y
```
安裝完成後，可以使用指令，將cpu負荷量增高。

```
sudo stress --cpu 4
```

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/0622b2f8-c93b-4f71-9ae2-000446d291cb)

結果

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/bf17a3f0-886e-43cd-b8c9-78139920873e)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/17a00a52-d59b-4292-b307-284730ce36a6)

創立兩台ec2，其中sg選擇for http的，keypair也是可選可不選，因為沒有開ssh，subnet則是一個public，一個public2，userdata則使用上方的。

選擇EC2 -> Target Group

都使用預設選項，名字tg_testvpc，網路調整成testvpc。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/44ea9e83-bd44-4e2a-9890-ab01902edddf)

設定預設值後直接NEXT就好

勾選機器

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/1e08f090-57c1-4911-9773-ecff049a8f22)

進入 EC2 > Load Balnacers，創建一個

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/9f270889-360c-47b0-8c55-9e954304046a)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/0b14c1e1-2137-475f-9fd3-f3782348ed6c)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/856d3f9c-fd9c-496e-bc91-bcba56284650)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/bc47faab-5303-4518-8616-74fc003476e9)

做完上述的之後，負載均衡器就完成了，接著只要等待他State亮綠燈，就可以使用了

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/84a0a074-12ba-4f29-b52e-bfef71b3cd4e)


