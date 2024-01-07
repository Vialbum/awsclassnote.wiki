# VPC

## 創建VPC

VPC -> Your VPCs -> Create VPC

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/6cfdec8b-c4b3-4929-9f8c-453693d1e9f4)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/a11bb63d-0af1-4cbb-b923-a32e381e997b)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/c9f16eaf-f1da-44bd-ab24-eb6d8a712346)


## 創建子網路(Subnet)

VPC -> Subnets -> Create subnet

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/849f0b6f-8a81-4eef-9bc7-736eea789c1f)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/e2131ce5-5dbe-4f85-8d82-335106a5b7a5)

放置於不同Zone可以分散風險

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/9f41f191-24df-4c19-af77-16d932dda494)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/672ec090-5c32-4159-8dae-379c7414c9b6)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/187f076d-2b9e-4381-86db-c588158027ab)

由於創建時預設皆為private，若要對外還需要通過IGW，創建IGW，使我們的vpctest-public能向外連結。

## 創建Internet Gateway(IGW)

VPC -> Internet gateways -> Create internet gateway

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/14237c2d-ed54-4ac7-96e6-d1ba4f484216)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/5b501f7e-3747-429d-9def-9e3fcd21f1c9)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/e4d01519-9bdf-4a67-992c-7461acf4c80e)

進行連結

綠框右側Attach to a VPC

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/8c628f89-4b2f-415c-aeb0-66f2388930e8)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/42e7168e-a078-4890-a7c4-ff103ac112e7)

完成

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/f138bbeb-0ede-4dc3-b663-59b950514436)

## 處理路由表Route tables

VPC -> Route tables

找到剛才創建的並更改名稱

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/55f4d7bc-3864-483e-89d0-5c1035054e7b)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/9a8349bb-7ae1-4465-81c9-60586a4d7335)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/f0f1a99e-abba-41d5-84cd-d00d0bfdf812)

增加路由

Route tables ->  vpctest-rt -> Routes -> Edit routes

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/5c715878-0c1a-4b63-b0de-5e1273ffa162)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/918b538b-6a8f-4659-88f9-115029a10504)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/38d15ef2-4b6b-4016-8b57-2184f00acabc)


連結subnet

Route tables ->  vpctest-rt -> Subnet associations

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/a670b402-2b60-4ece-b109-581260e4295f)

Edit subnet associations選擇Subnets without explicit associations的

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/bebd3fe2-81a7-426b-b8f7-14071539f4be)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/d4cb2a9a-8520-4378-9adf-9fd9148ae76f)

完成

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/06bd90c5-c294-4457-a246-581ad5ac9d1b)

## 創建虛擬機

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/5aef008f-7cb4-467e-9620-af9397d821a5)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/8e138e45-47ea-451c-bff8-b7ab8ec962a9)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/83338f87-4cc1-43b7-8bf4-dea326af6fa5)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/fb275365-93b1-4eed-879c-e2e9923125f5)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/ac02277e-b20d-4b4e-a5ce-52eb92998a8d)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/79140425-fa4d-464c-a4b8-beedf3680e9b)


```
#!/bin/bash
yum update -y
yum install -y httpd.x86_64
systemctl start httpd.service
systemctl enable httpd.service
echo “Hello World from $(hostname -f)” > /var/www/html/index.html
```

測試

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/fcd5bd1e-2bb2-4876-900e-97cc5d31e194)

選Public IPv4 address -> open address 

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/e1003761-8039-42ec-b124-4055561919fb)

將網站預設https改成http

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/021f5193-19b2-4509-bf13-e56b23134015)

運用[第二週](https://github.com/Vialbum/awsclassnote/wiki/week2.md)的方式連結虛擬機

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/f2716562-8752-460d-a585-2913d29d9dc7)

此時便可在/var/www/html資料夾新增及修改，但此處我們不是超級使用者，因此需要將指令視為字串執行

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/4afd8768-c82d-442b-a6a9-4f43e1f26978)

結果

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/dfffeaea-6029-4cf1-a77e-93fdf2100f15)
