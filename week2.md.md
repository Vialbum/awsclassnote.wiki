# Simple Notification Service(SNS)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/898b324a-c04b-465a-8ad6-7d04c5808520)

Topics -> Create topic

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/f9af1738-69cd-4eb5-a495-e04f85ec165e)

設置，並創建

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/813fd2ea-e223-4c29-ac3b-fd3333f79463)
![image](https://github.com/Vialbum/awsclassnote/assets/81508614/9eeb99b2-5a6c-4951-8c4b-cb98c563be07)

創建訂閱者Create subscription

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/bd4b37a0-2904-492f-bd50-054b404ba5fb)

email填自己的

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/3b9934bd-31c1-4e66-a5a4-f241caef902d)
![image](https://github.com/Vialbum/awsclassnote/assets/81508614/a6a4fd20-47e9-4774-8c95-a64e4d256572)

訂閱者確認(到email確認)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/fc2de9f0-4824-473b-bb32-46c61adfd60e)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/24e0fc60-9c73-4495-9af5-6212c7400306)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/3073f1fe-124b-4278-9a9e-6f4704bbe61f)


## 測試收信

Publish message

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/1e51cb18-ba52-4ef2-96ba-eb5139939efd)

填入主題與內容並寄出

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/0551099c-e83b-4ddb-839b-13b7538f79d5)

收信成功

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/fdd09860-2d8a-4879-b3ac-96c71d8b22d2)

# 帳單監控 CloudWatch 

CloudWatch -> Alarms -> Create alarm

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/e56d0f6d-427f-4554-9781-fec7ddd46a36)

Select metric -> Billing (如果沒找到Billing，要去帳單處開啟)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/64448fd8-b906-4757-9486-530e42a01af6)

Total Estimated Charge

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/4ea2d9c2-7c26-4914-b506-c6e301bfb288)

勾選 -> Select metric

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/0dd91713-af35-47e5-92f9-5f6cab3cff21)

配置，時間隨個人喜好，然後Next

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/7893a029-7d7d-4bcd-a932-914882d2b367)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/5085f281-976c-4a17-9a31-244cfa512df5)

將提醒傳送至自己的Email，然後Next

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/6b5a4648-4620-4cfa-b60a-8802b89ab135)

通訊信件設置

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/5b8e4cc2-9a49-4af7-9f27-4f3da9bc6934)

確認無誤就Create alarm

完成

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/c74a4c4f-aa41-4e88-acca-a1a8231a1ebf)

# Security Groups

EC2 -> Network & Security -> Security Groups -> Create security group

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/44504264-151c-4db6-bf02-e3cc3847e37c)
![image](https://github.com/Vialbum/awsclassnote/assets/81508614/2d5765a8-0aa6-462d-88f9-a21cb79a9f3e)
![image](https://github.com/Vialbum/awsclassnote/assets/81508614/c96c7e16-2829-42ad-8961-d842d5b6bd64)
![image](https://github.com/Vialbum/awsclassnote/assets/81508614/6cdc4a7c-19e3-4e9b-801a-a92e2cf08085)
![image](https://github.com/Vialbum/awsclassnote/assets/81508614/8a4691a1-acd5-4c38-9ccc-b3586bd51dbc)

# EC2

創建虛擬機，步驟同[第一週](https://github.com/Vialbum/awsclassnote/wiki/week1.md)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/5a2828a2-2b01-425b-957c-ed7f405249ef)
![image](https://github.com/Vialbum/awsclassnote/assets/81508614/52e847a3-7463-4620-bbf6-073f26a3eafa)

連線測試

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/3fb1545c-e401-404d-a345-122eccdb352b)

# ssh連線操控

開啟Linux將key傳送進去

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/720481ea-e57e-4dcf-86f2-5122ea6bc3c7)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/8d12afc7-f8dc-4a44-b353-81f8c7bce411)

修改權限

```
chmod 400 newkey.pem
```

連線(IP輸入自己的)
```
ssh -i newkey.pem ec2-user@3.236.92.80
```

若成功，如下

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/18dc5bb7-3ce0-4a6c-85a3-6660b01825bf)

## 上傳檔案

本地端

```
echo "test" > test.txt
scp -i newkey.pem test.txt ec2-user@3.236.92.80:/tmp
```

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/608bc8d3-4aad-4741-a53e-ae0a6c5c7ca5)


aws主機上 

```
cat /tmp/test.txt
```

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/4016c664-f766-4a2d-be08-bab466c6d4cd)

