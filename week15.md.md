## CloudFront

先做一個簡單的儲存桶(bucket)，名稱隨意，但這次要通過cloudefront連結，因此不公開給別人連，下面要打勾。

接著create他，並將一個簡易的網頁放入其中。

例如放入index.html，直接存取他是肯定能存取的(open)，但如果像之前一樣，把他打在網址上，或直接打開他，會被拒絕。

這種時候要把他加入cloudfront。首先進入到Create distribution，選擇test-patrick1218.s3.us-east-1.amazonaws.com剛才創建的

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/40d84811-c8c6-41bf-9883-d1a019a0ae76)

其他地方基本上都不用動，記得要把防火牆關閉，以及預設index.html為自己的首頁

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/a8ee7317-eadd-4cc1-9433-dc98a416c3f2)

他會跳這個copy policy訊息，我們可以copy。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/76380800-c53d-4647-a629-7e54192b2f85)

接著回到S3 -> bucket -> permission -> bucket policy 將剛剛複製的policy貼上

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/e4024915-741b-42de-9449-023e0ed01f3d)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/c8786959-1d27-4bce-8765-be64e850af55)

這樣等他配置完後，就可以透過cloudfront給的DNS進行連結，而直接存取bucket就不能連線。

## Cloudfront2

Cloudfront不只能連結bucket，也能連結ALB之類的資源。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/1dfc91d5-d187-4254-b47b-f2bd71ff3a67)

AWS內部收集了很多攻擊者的網站，透過WAF攔截。

現在雖然做了一個cloudefront的網站，但完全沒做保護的，這時候要讓他受到保護，先去 AWS > WAF 裡。

創立一個rule，讓自己的IP連結不上那個網站，去[MYIP](https://www.whatismyip.com.tw/tw/)查詢自己的IP。

將自己的IP假設為惡意的IP位置，將他block掉，無法存取我們的網頁。

WAF > create Web ACL

Resource type > Amazon CloudFront distributions

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/38855aa5-2cd7-4100-b452-2e98b16060df)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/92deb952-96c4-40b4-a9da-d83b5b916fc1)

下面選擇剛剛製作的cloudefront，確認了之後就可以按NEXT了。

之後點擊自己的規則Add my own rules and rule groups，進去後先別操作，開啟另一個分頁， WAF > IP sets > create IP sets。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/d77c796d-8148-4dbd-82fc-abbef0a07956)

將你自己的上網IP加入value後，加入/32，如192.168.1.1/32。隨後就可以按下創建。(地區選擇創建Global，如果找不到，可以先在前面的步驟上輸入一下Rule名稱。)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/e672b4a1-6a7e-4a7d-badd-97dfb169cd7b)

回到剛剛的創建網頁，這邊就可以填入剛剛創建的IPSET

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/d227fa92-52c7-4aa9-94fd-12254044686f)

這樣設定代表，只要符合來源的IP，我們就會把他block掉(底下選擇block)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/66299e09-d78d-4a6a-b93c-eab637d848d4)

接著就可以一路NEXT，在規則加上去之後，我們在開啟DNS的網站，他就會跳出下圖。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/c87f9dc3-179f-4df3-b3ca-bcc7edf36c46)

手機則會正常顯示(ip不同)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/c682a0bf-75ed-4f2e-95d3-5681e97d27fb)

要刪除web acl，要記得把相關聯的資訊全部刪除，才能把WEB ACL刪除(IPSETS也可以刪除了)。

## cloudfront3

在一定的時間內存取過多次，我們會把他阻擋掉(認為他是DdoS攻擊)。

在創建一個WebACL，和剛剛設定都相似，要調整的只有RULE。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/ccc1947a-ea6e-41f0-9c0d-791b5f5e5b82)

一樣是選擇使用自己的RULE

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/23a27c22-693e-49a9-b890-f634e8e1740e)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/cd361eed-3087-4821-8a82-e8b44a0c345b)

Action 選擇 Block後，按Add rule。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/0ca75fbc-2115-49e4-95e1-c78128fbc10a)

後面的東西就是一直NEXT，隨後創建Web ACL。

創建完後，由於我們要在五分鐘內重複讀取100次(以上)，因此我們需要開啟一台虛擬機進行這些重複性的操作。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/9f40ea8e-e2f3-40b7-b175-6b7450b5f662)

```
for i in {1..110}
do
  echo $i
  result=`curl -o /dev/null -s -w %{http_code} https://d3vl4xokwzeark.cloudfront.net/`
  if [[ "$result" == "200" ]] ; then
    echo "ok"
  else
    echo "fail"
  fi
done
```

這個腳本我們需要改動的地方是網址處，這個腳本會重複執行110次，執行curl -o /dev/null -s -w %{http_code}

【https://d3vl4xokwzeark.cloudfront.net】，也會回傳狀態碼，可以藉由觀察狀態碼來觀察狀態。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/187d1cc9-1b6c-4ff6-9d17-e7ab71115b98)

將權限給與你創建的腳本。執行後。

![](https://cdn.discordapp.com/attachments/1171363645259784222/1193552775401984000/image.png?ex=65ad21a4&is=659aaca4&hm=6f7007c18874df593732076579071b305c7ba27f499f7908d8758d837ff21c8c&)

![](https://cdn.discordapp.com/attachments/1171363645259784222/1193553081703604254/image.png?ex=65ad21ed&is=659aaced&hm=7a025d4fa88b72050246ca9e02a68b19958916e612d45454b80677d00e11a49f&)

## DynamoDB(非關係型資料庫)

在裡面執行操作的時候，他只有table，沒有表格。

![](https://cdn.discordapp.com/attachments/1171363645259784222/1193553405113794690/image.png?ex=65ad223a&is=659aad3a&hm=ebbf14163301c633bc88c6cbda83615d8cb6652db2bee2cfc5df1631b864b575&)

只需要建立上面的東西，其餘的東西都不用動，直接建立。

接著選擇你剛剛創建的table -> actions -> Explore items -> create item

![](https://cdn.discordapp.com/attachments/1171363645259784222/1193553594763448370/image.png?ex=65ad2268&is=659aad68&hm=4c34af79a060025d66652d256d587233c4da1ed9a6310d0321afcad75db491c9&)

![](https://cdn.discordapp.com/attachments/1171363645259784222/1193553748736348360/image.png?ex=65ad228c&is=659aad8c&hm=3de45df1416671db1df5198f642b97603ecf93b49c076a5313c9034325ac18a9&)

![](https://cdn.discordapp.com/attachments/1171363645259784222/1193553867976233031/image.png?ex=65ad22a9&is=659aada9&hm=fc0ff308fb5f2a238d41cc1fc4ff8deaa040fdd476325d7aef62fc9f2207413b&)

![](https://cdn.discordapp.com/attachments/1171363645259784222/1193554056552140891/image.png?ex=65ad22d6&is=659aadd6&hm=985fd4b4ada17bcd06c5d7bba2a6477c236d8768e6963659d6143a4eb2ae435d&)

接著我們去把之前IAM內容的使用者(有超級使用者權限)，我們要用CLI在虛擬機內部執行操作，指令如下。

```
import boto3
import os
os.environ['AWS_DEFAULT_REGION'] = 'us-east-1'



_TableName_ = "addrbook"

client = boto3.client('dynamodb')

DB = boto3.resource('dynamodb')
table = DB.Table(_TableName_)

response = table.get_item(
    Key={
        'name': "mary"
    }
)
response["Item"]

print(response['Item'])
```

![](https://cdn.discordapp.com/attachments/1171363645259784222/1193554218003484672/image.png?ex=65ad22fc&is=659aadfc&hm=fc8baac79af95fc4277c2ec6f738655417727fd7df84a03dd3bfd92ef0d293a5&)







