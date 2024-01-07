## Buckets

全球唯一的，會撞名，所以後面加上自己名字。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/0a020fb7-6cf6-4871-8ad0-9d786437abd8)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/abe230e7-ea53-471d-b4f5-db04d629430f)

先用預設值，version可以做出歷史紀錄檔，如果啟用，同樣的東西會被蓋掉。

buckets policy可以設定存取權限。 IAM針對使用者。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/88d9c0b0-3bdf-47ee-bd7b-2e61704f7432)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/ee6af77a-0dde-4d84-bca1-b1781c90ee10)

丟一張圖片，開啟他給的網址存取會被拒絕。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/c583dc36-e31f-480d-80ae-b1ec7ba921bd)

若是點擊上面的open則可以被開啟，但他只是預覽，幾個小時以後就會被關閉。

如果我們要讓他可以直接點網站存取，則需要做設定。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/f0675f17-3445-4618-a3a2-460d513ec817)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/d35c985a-944b-4b9d-ad77-722d0da7ae23)

要讓buckets裡的東西直接被存取這樣還是不行，只是讓bucket被別人存取而已。

接著打開同樣的位置下的bucket policy，輸入以下指令。

```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "PublicReadGetObject",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::tests3-patrick/*"
        }
    ]
}
```

做完後，就能直接存取容器內的東西。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/e3967b77-9160-427a-bbf2-008cf3b99a7b)

## 刪除

bucket裡面有東西就不能刪除，因此我們可以先將他empty bucket。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/29f81a0c-2b1d-464b-af3b-da87c9dc7468)

這時候裡面是空的，bucket就可以刪除了。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/bb00f553-d316-4ab4-a85e-76c8e4377df3)

## bucket version

這次我們把bucket version打開，來測試跟不開啟有什麼差別。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/93bc21e5-5fe5-4c29-8189-b0368fdd49e5)

將show version打開，他會把歷史版本存取下來，這樣就可以看到歷史版本，可以利用在寫code上，如果有bug可以回溯到上一版。

### 提高可靠度

創建兩個容器，一個叫source，一個叫target。將兩個bucket放置在不同區域。記得開啟版本。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/4d946e4a-3c8e-499c-ad28-bb01824b3d57)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/eb12ac90-1871-46b0-bd2a-90dd2353c50e)

接著我們開啟source -> management -> Replication rules

![](https://cdn.discordapp.com/attachments/1171363645259784222/1193540917227946025/image.png?ex=65ad1699&is=659aa199&hm=695c6ec20e4e6bbe43152f51c4b1ed1a9d1de9f2ad787ff261f44674610be4df&)


