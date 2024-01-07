## subnets自動申請IP

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/f385280b-34a2-45e7-9079-c8e6f1922885)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/01a09b6a-6636-4571-a487-203dc7300a9e)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/dfebc9e8-7f07-477e-ba12-4ee55e115bcd)

以後建立的虛擬機，便可以自動分配IP。

## EC2 - Private for mysql

創建虛擬機，配置如下

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/b3f6fa1b-d1ee-4565-ae95-209ce93430f1)
![image](https://github.com/Vialbum/awsclassnote/assets/81508614/09f93c95-2514-49aa-b97f-541436816896)

使用[上週](https://github.com/Vialbum/awsclassnote/wiki/week3.md)的VPC

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/c159e473-f828-431f-8d68-8692536b377a)
![image](https://github.com/Vialbum/awsclassnote/assets/81508614/95d5eaa8-01d2-4438-8bad-733812d27237)

便有兩台虛擬機(上週那台改名為www-testvpc-public)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/956d259f-a63a-4308-b151-60f9d5c7ed22)

開啟本地端虛擬機，將自己的keypair上傳至www-testvpc-public

```
scp -i ./newkey.pem newkey.pem ec2-user@107.23.145.192:/home/ec2-user
```

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/16364ff5-407d-49a9-b6ea-ec253af4eba7)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/6d8cd9ce-9a07-4b8c-8509-0085d7e03083)

然後使用相同方式，便可連結至db-testvpc-private

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/beda9d2f-362a-4502-91cc-b4e9b8cc3dd9)

## NAT Gateway

使內網能向外取得資料，但外網進不來

VPC -> NAT Gateway -> Create NAT gateway

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/2785fc4c-3e06-40c0-9502-d6db8d61d250)

記得點選Allocate Elastic IP(會花錢)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/85df8c50-2c8d-43e2-8775-b840aadb7b52)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/6b9b1788-0431-43f9-82e5-8282105dc0c6)

接著設置路由表

VPC -> Route tables -> Create route table

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/e4632fe2-5531-4a96-8626-c30d767bfea4)

編輯VPC -> Route tables -> rtb-02c5c0ab9cc193d0f

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/541b21ec-cc95-4468-9770-c2e1e7f66402)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/6d0d4d94-4bff-48d3-b91a-69b2e3422c43)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/57a030ca-c04e-44f4-818a-10967f3eaa69)

路由設置完畢，連結subnet (Subnet associations)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/e72cf60d-e2b2-4794-980d-14e2fa94063c)
![image](https://github.com/Vialbum/awsclassnote/assets/81508614/f102ecfe-b279-487f-8fed-7bf48bd12575)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/20072428-e390-40c7-bda8-0ef33cc2f256)

連結完成

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/b9093a58-297f-4398-ab03-b95875b33606)

## 測試

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/fe0b0c8f-812a-4552-9f72-c2019d07d473)

## 刪除路由表與NAT GW

刪除時若無法刪除，可能為依賴關係尚未解除，解除關係後即可正常刪除

## 安裝DB

內網的主機上安裝db，注意IP是否為內網主機

```
sudo dnf install mariadb105-server
```

```
sudo systemctl start mariadb
```

```
sudo systemctl enable mariadb  (開機時主動開啟Db)
```

```
sudo systemctl status mariadb
```

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/d956ab2c-6e59-4f01-aa9d-f86346f5e682)

```
sudo mysql_secure_installation (DB安全設置)
```
root > enter

socket > n

change root pw > Y > 123456 > 123456

anonymous user > Y

Disallow root login remotely > n

database and access to it > Y

Reload privilege tables now? > Y

登入root 帳號 ： mysql -u root -p 密碼為自己設定的，此處為123456

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/3febdafe-84d8-46fc-8557-579bc9770896)

創建db使用者

```
CREATE USER user@'%' IDENTIFIED BY 'user';
```

給予權限

```
GRANT ALL PRIVILEGES ON * . * TO 'user'@'%';
```

更新權限
```
FLUSH PRIVILEGES;
```

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/ac85b887-391c-4ca4-8c6f-11e1cefdf184)

## 測試db user

回到www-testvpc-public虛擬機上

下載maria db客戶端

```
sudo yum install mariadb105
```

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/2b2dcacf-9619-42a6-8d4d-7dd07b54eb29)

測試登入，IP為private那台，密碼為user

```
mysql -u user -p -h 192.168.1.210
```

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/e7c61d15-31d0-4724-b5fe-a334a55ae505)



