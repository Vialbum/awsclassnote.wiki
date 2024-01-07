## Buckets

全球唯一的，會撞名，所以後面加上自己名字。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/9a0862f6-a1ce-472c-a21c-80264e1e7fa8)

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

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/9911b0e7-b3a7-4db8-af76-02b911e839c0)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/36f4ccd6-6887-4323-a6b0-cddcfb83aec3)

接著，由於資源在共享時需要有角色，因為IAM role沒有角色，因此生成一個。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/2610f78c-a005-47f6-a20a-b711f62a0ce3)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/0c7cfb4c-4789-4d60-b549-aaedb681c341)

按下save後會跳出上圖，圖中的意思是舊有的東西要不要複製過去(要花0.25美)，因此這邊先選擇NO。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/15dffd69-fa2c-41dc-aa92-ec5cb55c8e3d)

target,source都是空的，來到source上，給予他三個檔案。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/7cb6d67b-73be-4493-8356-bb4905305ee4)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/44eecac2-da09-48ed-8982-91219eee1d99)

經過一段時間後，他就會由source bucket共享到target bucket。

## 創立網頁

創立一個新的Bucket，名稱為web-你的名字，由於是網頁，要開公開，因此將他打勾取消，其餘的東西都不用動。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/0f93571e-2680-4b8a-8b66-f032c03961e8)

之後的bucket policy也要調整成剛剛設定的樣子

選擇properties，找到Static website hosting，將它開啟

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/5fd0e31d-9dba-4391-b363-3b392224014e)

將準備好的index.html和404.html丟入(還有含圖片的資料夾)bucket內，依照剛剛的方式把他打開，就會看到這些網頁了。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/18b7b592-cc24-4873-84a8-d58d4b8a56ed)

## IAM使用者權利

我們開啟之前的tom，會發現剛才做的Bucket藉由tom是無法讀取的。這時切換回使用者帳號，增加他的權限。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/ac5c91bb-f1e7-402a-b56d-4cbacb3ea2e0)

create inline policy

選擇S3 -> allbucketlist

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/bd099a6d-7b88-45e0-b422-d7b9e5296d6f)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/125f294e-8546-4ea2-a298-30640bf21cf4)

完成後，開啟Tom那隻帳號開啟S3，就會看的到剛剛操作的容器了。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/6f733412-e5e6-40d3-8055-88611a090d8e)

但現在容器內部的東西還是看不到，因此要新增這些功能(open、上傳等也是)。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/92206def-c714-4537-b9f2-1f80232ea46c)

打開剛剛操作的POLICY，新增這幾個權限。

```
{
	"Version": "2012-10-17",
	"Statement": [
		{
			"Sid": "VisualEditor0",
			"Effect": "Allow",
			"Action": [
				"s3:ListAllMyBuckets",
				"s3:ListBucket",
				"s3:GetObject"
			],
			"Resource": "*"
		},
		{
			"Sid": "VisualEditor1",
			"Effect": "Allow",
			"Action": [
				"s3:ListAllMyBuckets",
				"s3:ListBucket",
				"s3:GetObject",
				"s3:PutObject"
			],
			"Resource": "arn:aws:s3:::tests3-patrick/*"
		}
	]
}
```

這個權限是讓上面的容器全部都有觀看權限，但沒有新增權(對於tom來說)，但在tests3-patrick這裡面，tom則有新增object的權限。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/e0f56b8b-b648-44fe-80a2-c929c9d73ce3)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/13cb9091-9547-4897-90b2-0a2dbaa136b8)

## IAM - role

for service的角度去看，不是像剛剛一樣for 使用者的。

IAM - role - create role 選擇EC2

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/db9dee99-df69-4eb4-995c-14d309d45eac)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/44f94ce5-638a-4661-9baf-ca4f9e214db3)

回到ec2 去security裡面選擇 IAM ROLE，將剛剛的EC2fors3role丟上去。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/9e8c5a18-2f04-4a7b-b5bb-fa9488cf16d0)

就可以用指令在EC2上，觀察S3的bucket情況。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/7fe0c540-f1e9-4168-89cc-fe510262f001)

也可以在EC2上傳檔案給bucket，打以下指令，來進行將檔案丟進bucket內的操作。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/1feed37b-8bd4-46b6-808a-1e9c9b9f8b10)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/e87ce2ee-2e03-45a7-8abc-5969a0cc5b88)


