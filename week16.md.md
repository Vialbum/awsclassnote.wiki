## Lambda roles

創建一個IAM 的 role，裡面長這樣，名稱LambdaRole

![](https://cdn.discordapp.com/attachments/1171363645259784222/1193555157221396590/image.png?ex=65ad23dc&is=659aaedc&hm=900912214aebf9f429af13f241317267ba0c107b053b97c7e34123397d69de03&)

serverless服務，可以讓你減少運維EC2成本

開啟AWS -> Lambda -> create Function

![](https://cdn.discordapp.com/attachments/1171363645259784222/1193555304122687509/image.png?ex=65ad23ff&is=659aaeff&hm=c8667c1a62ca3bd46a429308efc27e4f6d91b2f062200efdaa9c062ec28a6d73&)

裡面先這樣設定來測試，在跳出的程式碼處按下test，隨後會跳出下述的視窗。

![](https://cdn.discordapp.com/attachments/1171363645259784222/1193555622751391814/image.png?ex=65ad244b&is=659aaf4b&hm=8f91ee81f028cf74f4c1dd4bb4c9f6e3346cdccf5c395602dd16bcb4d507dac1&)

設定好後按下save，之後再壓一次test

![](https://cdn.discordapp.com/attachments/1171363645259784222/1193555761717063730/image.png?ex=65ad246c&is=659aaf6c&hm=2ae5ec06c2c485cb1a628b6cb8a501d01ade15da89b4b53b57c0e3e7b7072f2a&)

測試完成後，我們就可以把這個function給刪除了，要來真正的寫一個function和dynamodb做合作。(確認dynamodb上禮拜的內容是否存在，沒有的話要再去創建幾筆。)

接著我們一樣create function，照著下圖的設定後就可以create function了

![](https://cdn.discordapp.com/attachments/1171363645259784222/1193555973181284503/image.png?ex=65ad249f&is=659aaf9f&hm=82dcc4c3bf5ede2b529ea60af5eec34885244e0d9898dfdf4b8da3bcbf96a547&)

### 讀取dynamodb資料

```
import json
import boto3

client = boto3.client('dynamodb')

def lambda_handler(event, context):
  data = client.get_item(
    TableName='addrbook',
    Key={
        'name': {
          'S': 'tom'
        }
    }
  )
  print(data['Item'])
  response = {
      'statusCode': 200,
      'body': json.dumps(data['Item']),
      'headers': {
        'Content-Type': 'application/json',
        'Access-Control-Allow-Origin': '*'
      },
  }
  return response
```

下面的程式碼處填上上面的指令，若是dynamodb的table名字等不一樣，需要自己做改動。

'statusCode': 200 代表狀態碼。

打完程式後不能直接按執行，要先按deploy先部屬進去，若是程式碼有更改，也要重新執行這個操作。

在這個程式來說，test event裡面的沒有很重要，因此我們隨意填入名稱後，即可測試使用。

![](https://cdn.discordapp.com/attachments/1171363645259784222/1193556232758378586/image.png?ex=65ad24dd&is=659aafdd&hm=b35c5af25889c1c9b468b8fff348d0f4a62357870c928b6c4698fae4231008a5&)

按下test後，即可看到以下視窗

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/8ac85f8a-5666-4c7e-9d45-01b4f947e67a)

內容對比 ：

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/1be483be-f72c-47f5-85de-31eafd89d91e)

更換抓取的人為peter後，deploy，test。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/2ff7ac0e-03f7-45e7-8353-978616269a24)

## 寫入dynamoDB資料

將資料寫入dynamoDB，

先一樣開啟一個function(Lambda)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/57e9e475-6178-468e-ad13-b58db973c877)

接下來是code

```
import json
import boto3
client = boto3.client('dynamodb')
def lambda_handler(event, context):
    PutItem = client.put_item(
        TableName='addrbook',
        Item={
            'name': {
              'S': 'john'
            },
            'phone': {
              'S': '[0931987654](tel:0931987654)'
            }
        }
      )
    response = {
      'statusCode': 200,
      'body': json.dumps(PutItem)
    }
    return response
```

資料庫裡目前沒有john的名稱和他的phone

一樣選擇deploy後按下test，event的東西我們沒有要設定，因此可以隨便寫，之後再次按下test。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/527e5fb4-921b-47fe-b755-94b3fcc67561)

回到dynamodb，按下重整後就會發現，剛剛那筆由程式生成的john和他的手機，已經被程式生成進去了。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/6ef172ad-cfd0-471d-8d4c-3e93a4cd8430)

## Lambda Funtion 和 API GW

先建一個Lambda Funtion來進行測試。 指令

```
import json
import boto3
import logging

logger = logging.getLogger()
logger.setLevel([logging.INFO](https://logging.info/))

dynamodb = boto3.resource('dynamodb',region_name='us-east-1')

def lambda_handler(event, context):
  print(event)
  data = {
    'Items' : "Bad Request"
  }
  statusCode = 200
  path = event["path"]
  httpMethod = event["httpMethod"]
  table = dynamodb.Table('addrbook')
  if httpMethod == 'GET' and path == '/addrbook':
    data = table.scan()
  elif httpMethod == 'POST' and path == '/add_addrbook':
    if event['body'] is not None :
      body = json.loads(event['body'])

      table.put_item(
        Item={
          'name': body['name'],
          'phone': body['phone']
        },
      )

      data = {
        'Items' : "addrbook created statusCodeuccessfully"
      }
    else:
      data = {
        'Items' : "Invalid Payload"
      }
      statusCode = 400
  else:
    statusCode = 400

  print(data['Items'])
  response = {
    'statusCode': statusCode,
    'body': json.dumps(data['Items']),
    'headers': {
       'Content-Type': 'application/json',
    },
  }

  return response
```

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/689a8a1e-86ab-4013-a3fc-21f8dbeb97d8)

接著用和之前一樣的步驟，將程式碼貼上，並Deploy，但現在還不需要按下TEST，我們先去API Gateway裡面。

到了API Gateway裡面，我們選擇 Rest API -> Build

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/1f7b6157-4423-4f65-963d-8d4b85d67a3b)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/bfede2f7-690d-4e10-80f7-d7d3727a9bf0)

之後選擇create method

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/c1127761-4c07-43c3-94f1-5ed09c85207d)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/1531b7aa-087c-4848-8992-a60145db6903)

Lymbda function選擇你剛剛創建的那個Lambda_DynamoDB

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/2a008a0b-4659-4ac0-a563-6137b01b7142)

創建完後可以按test來進行測試。

通常就會出現如下圖

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/f2964eb8-330c-4ba0-b64a-525cc637be79)

將這個東西部屬起來，使用API Gateway裡的deploy API

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/20e50805-4493-4fd4-bad9-f0a11e2588e5)

部屬後會看到他給你一個Invoke URL，那個就是我們接下來要操作的地方，接下來去瀏覽器裡的擴充功能，尋找一個叫做Tabbed Postman - REST Client的擴充功能。

將他加入到你的擴充功能裡。

測試時，將剛剛的網頁丟到他的搜尋欄內，後方加入/addrbook，後面選擇GET。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/935616db-3b27-48c9-aca2-aa5bb179f3c3)

之後我們就可以送出，就會得到下方的結果

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/1493a463-d172-4c88-bd30-b756b671f680)

## Terraform

由於我們現在都在圖形化的介面上進行操作，若是要進行一些操作，會顯得很冗長，因此我們需要使用Terraform來進行操作。

開啟我們的虛擬機(centos)來進行安裝，把他給與的程式碼丟到我們的主機裡面。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/69e9491c-9bfa-430b-87f2-3b3491ffd562)

環境要做確認，他要待在一個能支援AWS CLI的環境內才能進行操作。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/b3f71429-4aa1-441a-83f1-0b12045fe3ac)

首先要來進行簡單的操作，我們先創立一個資料夾供練習。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/382c1147-d28a-4041-a359-42d048b7654f)

裡面創建兩個檔案。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/bc3aca86-e641-419e-a1c6-4112b46ee54d)

main.tf裡面的內容為

```
provider "aws" {
  region = var.region
}

resource "aws_instance" "mytest_vm" {
  ami = lookup(var.amis, var.region)
  instance_type=var.instance_type
  
  tags = {
   # Name = "mytest",
 }
}
```

variables.tf裡面的內容為

```
variable "region" {
    type = string
    default = "us-east-1"
    description="aws region"
}

variable "amis" {
    type=map
    default = {
        us-east-1 = "ami-06b09bfacae1453cb"
    }
    description = "ami id"

}

variable "instance_type" {
    type=string
    default = "t2.micro"
    description = "EC2 instance type"
}
```

裡面的default -> us-east-1 = 後面的東西，是要去自己找的。

他在 EC2 -> AMI -> AMI Catalog裡面。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/755b1716-8224-4017-9ef8-4f1b2c49608e)

先使用 terraform init，來初始化整個專案。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/826ec245-0bb3-4f29-90cf-b81bf0a318cf)

只要跳出綠色的字就算成功，之後我們可以使用terraform plan來觀看整個步驟。(非必要)

隨後，可以透過terraform apply來真正應用你的程式，他會跳出問題。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/052404e3-29a5-4fa4-8f40-e27355b41ba5)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/2d51712f-9067-4c3d-8e88-09a77f3b7230)

只要跳出這樣的圖片(apply cpomplete)，就可以回到EC2的Instance，就會發現他新增了一台ec2。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/1627e5bf-f503-4cb2-b407-7fab97b7fde6)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/f32cff55-b321-44d5-bd28-0c72ce6ab9f2)

只要輸入terraform destory，就可以把容器刪除。

這樣的操作，比起我們在圖形化介面上一個一個創立還快許多。

但是這樣我們設定出來的ec2，他所有都是預設值，包含sg,gw,名稱等等，並不能實際運用。

先將指令貼上，來創建一個vpc。

main.tf

```
provider "aws" {
  region = var.region
}

resource "aws_vpc" "testvpc"{
    cidr_block="192.168.0.0/16"
    tags = {
        Name = "testvpc"
    }
}

resource "aws_subnet" "testvpc-web" {
    vpc_id = "${aws_vpc.testvpc.id}"
    cidr_block = "192.168.1.0/24"
    tags = {
        Name = "testvpc-web"
    }
}
```

variables.tf

```
variable "region" {
    type = string
    default = "us-east-1"
    description="aws region"
}
```

透過這樣的方式，我們可以建立一個vpc Subnet。

(應用方式和上方一樣。)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/bab674a9-473a-4c88-984f-e2011b25cff0)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/72f5fbb2-c093-4a08-a40c-d469ff0cbe5e)

### 參考資料
[Terraform](https://www.terraform.io/)









