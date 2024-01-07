# Relational Database Service(RDS)

之前在操作時，需要建立一個ec2，安裝mariadb，然後才能使用，但當資料庫需要進行更新等，就要自己手動進行維護，這種事情需要人力成本，因此，在雲端(AWS環境下)，他會提供資料庫給我們，我們只需要去使用就可以了，維護則交給AWS內部(只需要進行操作)。

不需要顧慮底層EC2的維護，只需要管理伺服器

支援 mysql / mariadb / aurora / ....

只需要選擇要使用哪種資料庫並進行運用就好了。

RDS > create database 選擇和之前練習時使用一樣的資料庫mariaDB。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/475217f2-4036-4856-894b-af06c0057fd4)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/b56eb8be-7f38-4ce3-be63-84115fd1256b)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/c24d0aa7-4023-42ee-a663-0a9447a691f8)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/431b7c15-69a1-446c-b10f-72fa012fa46f)

帳號密碼為了方便使用為user和12345678。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/a8685bd4-6e5a-44d2-9deb-10f476bf2244)

endpoint就是類似於這個東西的IP，在EC2上模擬登入時可以打入這串。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/546511be-653f-4eed-93f5-22a4e1e18c34)

使用幾周前的指令來將資料輸入進資料庫裡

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
update addrbook set phone="0987465123" 
```

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/956f0ac7-c72e-463a-82dc-608b89474962)

然後到/var/www/html資料夾裡，將內容更改

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/4bf74f0b-4e3f-4483-b01a-2ae5d2bf61a7)

server name=endpoint,password=12345678

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/b4fc77ce-9681-442e-b5bc-88eb5b1413b2)

刪除RDS

取消勾選生成快照(防呆)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/f9ab5213-7df2-4d48-9173-c45f716d946b)

## Elastic Block Service(EBS)

EC2上的資料在terminate後會消失，EBS的存在是用來存取這些資料，使其不會遺失，在之後，開啟一台新的EC2，只需要將資料掛載上去，就可以再次使用

EC2 -> EBS -> VOULMNS

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/0a455856-a072-4e66-87f0-ef1948643097)

綁定可用區，假如設定在1a上，則生成出來的就只能在1a使用

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/a46bf914-f0aa-4956-8be8-e4496c839de3)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/980113a6-44e3-402d-99af-7add4c4f230d)

接下來，將他attach到剛剛開啟的EC2上。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/dac16bd4-a201-4063-8360-6b615028a249)

開啟ec2的主控台，切換至超級使用者(需要超級使用者輸入指令)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/d482175d-1e66-4217-acc4-edddb49b6899)

指令為 

```
lsblk
```

會在最下面看到剛剛做的EBS，最下面 10GB。

由於我們的ebs現在還不能直接使用，需要先將其格式化，輸入下述指令。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/04cb63ab-d603-4b6c-8b2b-ee5bdfb3a4f1)

指令為

```
mkfs -t xfs /dev/xvdf
```

```
yum install xfsprogs
```

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/25d10ef7-6642-4546-8c48-71138b382e64)

接著，創建一個新資料夾，名字叫做/data，將剛剛的/dev/xvdf掛載到/data/上，指令為

```
mount /dev/xvdf /data
```

之後，打lsblk來確定是否掛載成功

進入/data/資料夾來驗證掛載是否成功，我們打指令創建10個.txt檔。

```
touch {1..10}.txt
```

雖然我們現在應該可以把虛擬機砍掉，來測試這十個檔案是否存在，但由於這台ec2有可能還會用到，因此我們創建新的虛擬機來測試，在此之前，我們要先卸載EBS(umount)。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/13536f76-f454-4ac1-a78a-5e9e2d86151c)

```
umount /data
```

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/7049ec5c-644d-4132-9f07-cef7968bf589)

隨後我們可以將EBS給Force attach掉，在重新Detach上

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/372167d7-d10f-4065-b955-debbda78302a)

接著創建一台虛擬機，其餘基本上都隨便設置，除了Subnet，配置區域必須和EBS同樣地區(1a)。

之後我們打開EBS，將testEBS attach到剛剛創建的虛擬機上(test1)。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/2ff23c60-677d-4286-919d-a7dd050ffceb)

在這裡就可以看到剛剛attach上的硬碟了，但在此處不需要再格式化一次，格式化只有第一次需要使用。

接著我們創立一個資料夾，讓我們有地方掛載後，掛載上他。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/4df8e4ef-8381-4ae7-b184-d1f4aa538eda)

成功後，這台ec2和EBS都可以刪除了。

## EIP

到EC2的分頁上，選擇elasticIPs。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/48850e1d-68d2-4014-964e-56eab704e434)

確認地區後直接按allocate就好。

接著我們可以assoicate這個EIP到我們剛剛開啟的EC2上。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/5b54048d-6d95-47d9-8a2e-77876a28bdb6)

回到ec2上，將它重新開機，此時就會發現他開機關機後的IP不會變動。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/7b3a7876-6091-4bd4-bb66-37eb838b3eee)

創立一台ec2，來模擬eip可以快速傳給另一台主機上的狀況。

先將Eip disassoiacate，並將他assoiacate到剛剛創建的ec2上。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/fc4c0806-a91e-46a9-9baa-9a9447b40a48)

會發現，他的IP變為了剛剛www1上的EIP，而www1上則另外配置了一個新ip。

可以用於機器維修，維持客戶端服務等。




