## AWS CLI

開啟虛擬機(linux)系統，下載安裝參考資料裡的CLI。

指令(for x86)

```
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install
```

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/b2945cdb-f704-48f5-b588-8a3465976bb8)

完成步驟後，輸入aws --version，如果有跳出類似訊息就可以

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/528b6a81-71e6-4092-93c4-6f6b1344d16e)

接著要創建Access key(ID)和secret key(PW)，先到之前測試帳號Tom上，增加權限。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/3f540cfd-9a8f-4158-9910-471d095f5292)

將之前創建的S3policy刪除掉。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/d2a10b0b-f795-4a27-a752-b68f0a80cbf7)

### 生成access key後，要記得把兩個鑰匙記憶起來，不然之後看不到，就要重新做。

接著我們到剛剛安裝CLI的機器上，打上指令aws configure後，輸入剛才的兩個鑰匙，地區輸入常用的us-east-1後，按enter，他就會把我們這組資訊記憶起來。

再輸入上個禮拜學習過的aws s3 ls，他也可以瀏覽到這些容器。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/cf780d20-2dad-4f7b-9bdb-9fa2c45a652c)

## 隱藏資料夾

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/d82cf133-7f70-4744-aa10-4bedfcf5f763)

## CLI基本操作

建立容器，指令為

```
aws s3 mb s3://test-patrick1218
```

其中的mb 就等於我們之前在圖形化介面上操作的create bucket。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/fb08ec72-b290-4602-a941-b176c1a559b4)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/ed68adfd-07a8-4a06-8695-6037433efe9f)

複製檔案 指令為

```
aws s3 cp hi.txt s3://test-patrick1218
```

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/27180152-e093-4eb2-a2d5-a71cc79eb4d3)

亦可以從雲端cp到本地端，其中指令不變，只是後面要加你所指定的地方，如本地區資料夾

就是aws s3 cp hi.txt s3://test-patrick1218 

上傳多個檔案(資料夾)，指令為

```
aws s3 cp testdir s3://test-patrick1218 --recursive
```

此處已經建立一個資料夾testdir，裡面有a~d四個txt檔案，輸入上面的指令，就可以上傳四個檔案到bucket裡面。

但如果要連資料夾一起上傳，指令則須修改為

```
aws s3 cp testdir s3://test-patrick1218/testdir --recursive
```

這樣就會連資料夾一起上傳

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/dd65fd8d-b0a8-4749-9097-a380c8662fc5)

更名使用mv，刪除使用rm。

刪除bucket

刪除bucket使用指令

```
aws s3 rb s3://test-patrick1218
```

不過就像之前操作的一樣，裡面還有東西是不可以直接刪除容器的，因此需要先將裡面的東西刪除。

刪除bucket裡的物件我們使用

```
aws s3 rm s3://test-patrick1218 --recursive
```

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/6ba0b60d-fdb9-437e-99dc-65e6c809db3d)

## python3

假如自己的機器上還沒有安裝python3，先隨著參考資料安裝python3。

指令

```
import boto3

s3 = boto3.resource("s3")

# 获得所有的 bucket, boto 会自动处理 API 的翻页等信息。
for bucket in s3.buckets.all():
    print([bucket.name](https://bucket.name/))
```

虛擬機中創建一個python檔案後，使用python執行上述這串指令。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/bf6714fc-32c4-4076-919a-bc5d8a82feac)

這串指令可以讓我們看到我們的容器名稱(現有的)

## 申請網域

到了網站上後，打上自己想要申請的網域名稱，找到心儀的按下購買。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/ff7228b9-13fd-4d58-9314-548c7ad53ec5)

## rouge 53

來到hosted zone裡，將剛剛申請的網域丟入domain name中，隨後create他(記得選擇public)。

他會跳到一個畫面中，將剛剛申請網域的DNS > 名稱伺服器中，新增畫面內的四個伺服器。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/47050305-9d09-468c-9d41-b0e175922dbd)

複製來的記得要把後面的 . 刪除，否則會無法使用。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/e760a765-e85c-4ae8-bf98-5ae35de08c4f)

接著按下方的create record。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/860cd28b-70d0-4fd9-8987-bb8fcb625fa8)

設定完後他需要一點時間配置

```
nslookup test.patrick1218.store
```

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/8736b75a-c970-411e-a120-35f6f8afaf3c)

## cross-origin resource sharing(CORS)

origin = 通訊協定+網域名稱 如: http://test.a.com 和 http://test.b.com 為兩個origin。

首先，先進入S3，建立兩個bucket。一個叫做test1，一個叫做test2。(要開公開{取消勾選})

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/40ed393b-dc2b-4543-95d6-7add9346ffbe)

兩個都將Static website hosting改為enable，Index document設為index.html。

Bucket policy則是設定為下面指令

```
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Sid": "PublicReadGetObject",
            "Effect": "Allow",
            "Principal": "*",
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::test1-patrick1218/*"
        }
    ]
}
```

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/579d40da-59ab-43b0-8053-a020bc2fb11a)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/8dea9d18-9fee-4c25-b52f-a52d9252db66)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/7fd4e4f9-bc61-4f3a-ac9c-237c9b7129d6)

調好這些設定後，做出來的網站才能給別人看到。

把網頁(老師給的檔案)，上傳到test1的容器裡。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/7828256a-6dff-4af5-9a4b-d95e8bd48307)

使用老師給的index2，將內文修改成自己的名字後，丟上test1和test2，在test1看到的畫面如圖。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/9ff6d75e-00cd-4669-ab0d-2f571fd9054d)

在test2也可以看到圖片，但看不到最下面的小字，因為沒有與test1做連通

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/08396989-b82c-4674-9f05-b69b35a48a8c)

要到Test2上，選擇Permissions > Cross-origin resource sharing (CORS)。

利用老師給的JSON檔案，進去更改資訊。

```
[
 {
	 "AllowedHeaders": [
	   "Authorization"
	 ],
	 "AllowedMethods": [
	   "GET"
	 ],
	 "AllowedOrigins": [
	   "http://test1-patrick1218.s3-website-us-east-1.amazonaws.com"
	 ],
	 "ExposeHeaders": [],
	 "MaxAgeSeconds": 3000
 }
]
```

圖中連結的區域在 test1 -> properties -> Static website hosting

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/39ac6ab7-4733-44ea-9339-d3fb136d1b65)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/78f5a401-a2c3-4ee2-bffe-5167a4d94ead)

接著我們去讀取test1下的index2.html，應該就能看到以下畫面。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/03e3e3cd-389f-4aeb-b2db-da6ee71fbfea)

test2有extra html，test1有蘋果跟index,index2

### 參考資料
[AWS CLI](https://docs.aws.amazon.com/zh_tw/cli/latest/userguide/getting-started-install.html)

[AWS CLI操作](https://blog.gtwang.org/linux/linux-aws-command-upload-download-s3-file-tutorial-examples/#google_vignette)

[安裝python3.1](https://zhuanlan.zhihu.com/p/590965831)

[選購網域名稱](https://tw.godaddy.com/offers/godaddy?isc=sem1year&countryview=1&currencyType=TWD&cdtl=c_20012948307.g_146146597897.k_kwd-93455629.a_655882536885.d_c.ctv_g&bnb=b&gad_source=1)