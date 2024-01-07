## EBS

記得要和EC2放在同一個AZ上，才能掛載

## Elastic File System(EFS)

讓EC2可以共享相同的儲存媒介，很像NFS。EFS可以分享給不同的AZ，如一台ec2在1a，一台ec2在1c，它們可以共享同一個EFS。記得VPC要選擇。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/719ff6b3-a67c-4887-a697-755b81976393)

創建一個ec2在1a區域的，另一台在1c上，其餘設定都不用給(sg可以給ssh,http的)。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/349828cb-961d-4b10-9eea-72eecbc8e34c)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/416fa94d-2995-41b5-a98b-a6f59106ac77)

設定EFS的存取點(Access point)，輸入好了後調整參數，都沒問題就可以創建。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/78c09e80-d6fd-49b4-ac4d-a2bee82de0a7)

進入兩台ec2，開啟後確認nfs是否安裝，若是安裝，則開始步驟。

安裝指令

```
sudo yum install -y amazon-efs-utils
```

將一個要掛載的地方創建出來

```
mkdir test-efs
```

將參考資料的指令打上去，裡面的dns要換為efs給你的dns，後面的目的地資料夾則是換成剛剛生成的test-efs。

指令

```
sudo mount -t nfs -o nfsvers=4.1,rsize=1048576,wsize=1048576,hard,timeo=600,retrans=2,noresvport Your DNS:/  ~/test-efs/
```

如果卡了很久還是不能成功，要去兩台EC2的設定裡，將NFS調成Anywhere。(ec2 > inbound rules。)

EFS裡的設定，也要將SG改成剛剛調整的

再次輸入一次指令，應該就可以成功了

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/172384e6-42cf-459d-b9af-868b5e0c8034)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/732b94e4-0cfa-4b6c-a168-c858693a8968)

再來測試在兩台不一樣的EC2上可以看到剛才新增的東西，EFS成功使用。

## 無法存取

進去我們的VPC(testvpc)，點擊VPC ID進入。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/df10775a-c621-4a90-9f2e-4dbee284155a)

選擇edit setting，把enable DNS hostnames打勾。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/525ea84b-01e8-49fb-9ae6-9f3a1470080a)

## IAM

使用者存取權限，我們現在的帳號是類似超級使用者，權限很大，但如果是在企業上使用，不可能這樣做，因此我們要針對不同使用者給予不同權限。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/2317fcd5-5e64-4a85-87f7-ecb7379363c8)

打勾代表說他也可以用AWS提供的圖形化界面等

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/6d347023-ab59-493f-b104-b5f7495b717f)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/3f3a4770-774d-475a-a8dc-0766828c572f)

創建完成(給予administoraccess權限) 

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/4852a96c-770c-40d4-becf-0d3ca8db494a)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/4345bbc8-8118-46a8-8cb4-fb2793057f4f)

ARN = 識別用，獨一無二的， 接著記得去複製網址，隨後就可以登出帳號來測試。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/82b3f647-14a1-435c-8434-a4bc9ef8a9b8)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/c9ae0af6-56bd-4c9c-9d39-45b346dd7475)

雖然我們給予了tom這個帳號很大的權限，但其中看帳單是沒有權限看的，所以我們進入帳單的地方觀看，如果存取被拒絕，那就是成功了。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/af80184e-5aaa-4f76-aa54-a0b2aa62a61a)

### 官方參考資料
[NFS](https://docs.aws.amazon.com/zh_tw/efs/latest/ug/wt1-test.html)






