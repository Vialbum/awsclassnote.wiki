# EC2

## 創建虛擬機

EC2 -> Instances -> Launch instances

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/9347f172-dfac-48e5-b953-bd7e670eb25f)

設置

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/51e01769-2109-40b4-9704-92922cdc97b8)
![image](https://github.com/Vialbum/awsclassnote/assets/81508614/02d2bb44-1899-4086-a030-96a716f8fff1)
![image](https://github.com/Vialbum/awsclassnote/assets/81508614/e0551313-82bd-48d6-bc9e-96ea96955584)

創建key pair(創建的檔案請妥善保存)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/4882c830-08b2-4006-a5c2-a0ec47707faa)
![image](https://github.com/Vialbum/awsclassnote/assets/81508614/f1b06078-d6a8-4a81-a3ee-ffb48926a96c)

Network settings

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/3a142ee8-db94-42f5-8041-5500e0ac9073)
![image](https://github.com/Vialbum/awsclassnote/assets/81508614/69267c08-fdbe-4a13-bbdf-6c31129f61df)

創建

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/83ad7d68-cfbf-4fcf-8a17-f37774a3ad0a)

running創建完成

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/b61ffe8e-62b9-476b-9005-62c42a968303)

## 連線測試

打勾選取 -> Instance ID(i-081ed29ff48681a82)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/27950880-ac20-463e-8857-9ab31c8927d3)

選取右上Connect

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/e6414df8-7b01-4248-b9c3-3c14e5cda37e)

直接Connect

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/ad2e2135-97ac-46dc-809b-cd1bf98915ef)

輸入ifconfig，確認虛擬機，ip相同，成功進入虛擬機

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/9ba8dfb8-9ac0-4ffb-9b3c-4cca322a49fe)
![image](https://github.com/Vialbum/awsclassnote/assets/81508614/ded9ac13-985e-497b-b009-f0dbbd6d61e3)


## ICMP連線

選取虛擬機

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/2c62e570-085b-40e8-8bf6-72d1ff21c8b0)

Security -> Security groups -> sg-08f52eb7cab1de483 (sg_ssh_http)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/cda28a92-090e-4a26-b0c7-597e12e4cec7)

Edit inbound rules

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/fc1d33fc-28e7-442e-b2f9-ea53c4ec856b)

新增rules規則如下(Anywhere-IPv4)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/e3a0b1c9-8461-4642-8594-0735f435b39c)

測試連線

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/f80ed0cd-9091-45a0-bbfa-b929fb6685bf)

# 終止虛擬機

勾選要關閉的虛擬機 -> Instance state -> Terminate instance

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/0e2528d9-a43e-40a0-ac49-c1f5ff8ee73a)

刪除完成

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/43bbeb0d-1e19-44e6-92a9-7a79636032a7)

