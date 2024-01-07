## 網頁伺服器

透過public連結到private虛擬機上

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/7e295c7e-0bb9-4d26-8b66-7150e9a08411)


資料庫操作

```
/* 顯示目前有的資料庫 */
show databases;   
/* 創建資料庫 */
create database testdb;   
/*  使用資料庫 */
use testdb;  
/* 創建資料表 */
create table addrbook(name varchar(50) not null, phone char(10));
/* 加入資料 */
insert into addrbook(name, phone) values ("tom", "0912123456");
insert into addrbook(name, phone) values ("mary", "0912123567");
/* 選擇資料 */
select name,phone from addrbook;
/* */
update addrbook set phone="0987465123";
```
![image](https://github.com/Vialbum/awsclassnote/assets/81508614/98e99d85-ece3-4e6e-a9cc-956629e1ba34)

## 連結DB

回到public虛擬機，確認可以連線至private的DB

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/db9e0359-3fd6-4094-bbe1-7d6e9e7fc104)

安裝網頁伺服器

```
sudo yum install httpd -y
```

安裝php

```
sudo yum install php8.1 php8.1-fpm.x86_64 php8.1-mysqlnd.x86_64 -y
```

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/2fd5f445-a52b-4f44-8ce3-89477df4f766)

進入網頁伺服器的資料夾/var/www/html，設置密碼123456

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/f2c769b0-58eb-4733-b657-ade14251e9c6)

測試php安裝是否成功，創建一個test.php，內容為下，然後重啟網頁伺服器。

```
vim test.php (內容為<?php phpinfo() ?>)
cat test.php
systemctl restart httpd
```

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/711e2b94-f4a3-48a3-a817-862d5b174261)

連線測試

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/d71612e9-4c78-45c3-b685-f8efae4c0087)

設定網頁連結到資料庫

```
<?php
$servername="your db IP";
$username="user";    
$password="user";
$dbname="testdb";

$conn = new mysqli($servername, $username, $password, $dbname);

if($conn->connect_error){
    die("connection failed: " . $conn->connect_error);
}
else{
    echo "connect OK!" . "<br>";
}

$sql="select name,phone from addressbook";
$result=$conn->query($sql);

if($result->num_rows>0){
    while($row=$result->fetch_assoc()){
        echo "name: " . $row["name"] . "\tphone: " . $row["phone"] . "<br>";
    }
} else {
    echo "0 record";
}
?>
```

創建並命名為index.php

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/6d5482d6-cdf2-45d1-8045-3a0f116236f3)

## 鏡像IMAGE

創建subnet

VPC -> Subnets -> Create Subnets

設定如下

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/63f744ba-4378-46bc-a4d4-33b65141d466)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/e0a9eb86-940b-4bf8-824b-d5f8ffc033db)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/700a92db-3c10-4c5c-80e9-2e291613a31c)

預設的subnet不會自動配置ipv4，因此我們要修改他

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/235dcbfd-64fa-4bf5-bc32-addbaf522a3e)

修改rouge tables，使其通過igw

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/9ac7d050-5f86-4f21-a467-b7b4e4afe7c1)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/e9e33984-0f92-4c1d-8e78-f8adbca7d8b1)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/66405724-bde6-460d-b191-8ca6f05a4567)

## 測試subnet可不可以連外

創建虛擬機

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/079c1c33-ace6-43d6-8843-dcc0976f3662)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/50c00b76-83a8-443e-b1c3-2b5ac634ae87)


cmd測試此可否連結

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/0954aec4-1644-429e-9f2f-a0227bb12fb1)


## 創建Image

先將要創建鏡像的ec2關閉(stop)，問題會減少許多。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/5164e0bc-a7b2-4725-926f-37e2cfaa76f0)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/452718b7-240c-448f-a1cd-b95df5ce36b7)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/c3de5927-49e3-4b63-b8f0-e1294daf0d29)

創建成功後，到ec2 > Images > AMIs 就會看到剛剛創建的鏡像。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/7ac03388-df62-48b1-841a-ccccb5e27d5b)

Launch instance from AMI 點擊後會到平常常見的創立EC2畫面。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/e4391085-2a5a-4b4a-89fc-fd4303ca42e5)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/a0acdf4c-637a-4b1a-a92f-3435740aff61)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/2afd4984-a4e9-4cb2-b332-e1c3490ba433)

測試連線

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/2fa53d16-6566-4bee-a4bc-fe946d1452fb)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/d4d7675d-5da9-4cdb-9904-1c9f660d16f3)




