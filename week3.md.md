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






