## Target Group

網址列後面會加參數，根據這個參數不一樣，Target Group所分配的流量可以分配的不一樣。

創建四台虛擬機，名字分別為www-1a-tg1,www-1c-tg1,www-1a-tg2,www-1c-tg2，網路配置到testvpc下，1a的主機就對1a 1c的主機就對1c，sg則選擇ssh和http的。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/1b9361d9-d728-44a1-b3ec-287e1d156e12)

userdata內填入：

```
#!/bin/bash

########################################
##### USE THIS WITH AMAZON LINUX 2 #####
########################################

# get admin privileges
sudo su

# install httpd (Linux 2 version)
yum update -y
yum install -y httpd.x86_64
systemctl start httpd.service
systemctl enable httpd.service
echo "Hello World from $(hostname -f) 填入機器名稱" > /var/www/html/index.html
```

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/564e35c6-c4ac-4cbc-871e-9ad556f19fb3)

接下來進入Target Group，創建新的TG

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/2b309513-b6a7-4a84-8b5f-b757d31b8716)

把兩個tg1丟入

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/64bb156b-00bd-4825-8633-831065b95e5b)

依照上面所做的，做一個給tg2用的，完成後會如下

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/35e0428a-7137-4e7a-befd-2c5e0c1f4f01)

由於tg和new balance還沒有平衡，因此要創建一個新的負載均衡器。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/be0e1715-4c38-4b97-ad8a-da78afecdbf4)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/522bacdc-edef-4f91-b62e-de979ebf14bf)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/98b5bb9a-6591-46b8-9ba1-950a8680c6c1)

創建好後，可以和[上週](https://github.com/Vialbum/awsclassnote/wiki/week7.md)一樣測試看看，能否使用他的DNS位置來連結兩台EC2(顯示訊息不一樣)。

結果

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/537eb568-03a7-47ab-9d05-b92bfc5ffe3b)

再加入另外兩台機器，這次可以選擇第二個，和已經存有的負載均衡器進行存取。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/37941e8c-e8c9-4229-8531-9ad030fe0511)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/dd164daf-4126-466b-b69e-18577bfb989f)

點選edit rules，進入後往下會看到add target group，點選後，點擊tg2

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/04e9896e-3362-4d90-bcdf-9ae4e0f69c43)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/ff0f8bbb-caa8-4625-9215-6e0246944469)

Weight 為 權重 可以調整給予資源量。

Percent則是用機率來表明當前出現的機率。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/6d7ce7d9-8263-458f-81bb-3cc0ca977602)

結果

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/495d039e-5158-4298-ada2-6c977e6132ed)



