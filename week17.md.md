## Terraform

開啟上禮拜操作的虛擬機，我們創建另一個資料夾project2。

像上禮拜一樣，創建一個檔案，名為main.tf，

將內部貼上

```
provider "aws" {
  region = "us-east-1"
}

resource "aws_vpc" "testvpc"{
    cidr_block="192.168.0.0/16"
    tags = {
        Name = "testvpc"
    }
}
```

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/9a8415b6-4cfa-4d2d-b36e-bb7ea968677a)

部屬完後，我們就可以使用terraform apply來套用這串指令。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/72c4109f-1592-4674-bd2b-04fff8d74c85)

到網站看，就會發現myvpc。接著繼續往下做。

要創建subnet，貼上這串指令給剛剛的文件檔。

```
resource "aws_subnet" "testvpc-web" {
    vpc_id = "${[aws_vpc.testvpc.id](https://aws_vpc.testvpc.id/)}"
    cidr_block = "[192.168.1.0/24](https://192.168.1.0/24)"
    availability_zone = "us-east-1a"
    tags = {
        Name = "testvpc-web"
    }
}
```

上面的指令要自己做改動，改成自己的名字。

接著一樣使用terraform apply，之後我們會看到，我們在上面執行過的時候，已經創建myvpc，這次在執行一次，就算檔案裡面有要他創建，他也不會在創建一次。(會忽略)

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/38108d8a-4ff7-4050-87cc-4902be3e2ac5)

接著也是一樣，照著指令往下做，接下來是要創建igw，因此我們貼上指令(記得要改成自己的名字)

```
resource "aws_internet_gateway" "igw" {
    vpc_id="${aws_vpc.testvpc.id}"
    tags = {
        Name = "testvpc-igw"
    }
}
```

下面要貼上的是route table，指令在底下(記得要改成自己的名字)。

```
resource "aws_route_table" "myrt" {
    vpc_id="${aws_vpc.testvpc.id}"

    route {
        cidr_block="0.0.0.0/0"
        gateway_id = "${aws_internet_gateway.igw.id}"
    }

    tags = {
        Name = "testvpc-rt"
    }
}
```

接下來是創立連結，指令如下(名稱要記得改)

```
resource "aws_route_table_association" "myrt_assoc" {
    subnet_id = aws_subnet.testvpc-web.id
    route_table_id = aws_route_table.myrt.id
}

```

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/80e5aeb1-8347-4661-9155-400842e090a2)

創建完後大概會看到他有相依性。

接下來我們要創建一個SG，開啟HTTP、SSH、HTTPS等權限，指令在下面(記得要更名)。

```
resource "aws_security_group" "sg_testvpc" {
    name = "sg_testvpc"
    description="security group for testvpc"
    vpc_id="${aws_vpc.testvpc.id}"

    ingress {
       description = "HTTPS traffic"
       from_port = 443
       to_port = 443
       protocol ="tcp"
       cidr_blocks = ["0.0.0.0/0"]   
    }

    ingress {
       description = "HTTP traffic"
       from_port = 80
       to_port = 80
       protocol ="tcp"
       cidr_blocks = ["0.0.0.0/0"]   
    }

    ingress {
       description = "SSH traffic"
       from_port = 22
       to_port = 22
       protocol ="tcp"
       cidr_blocks = ["0.0.0.0/0"]   
    }

    egress {
        from_port = 0
        to_port = 0
        protocol ="-1"
        cidr_blocks= ["0.0.0.0/0"]  
    }

    tags = {
        Name = "sg_testvpc"
    }
}
```

創建一個網頁固定IP，指令

```
resource "aws_network_interface" "webserver-nic" {
    subnet_id = aws_subnet.testvpc-web.id
    private_ips=["192.168.1.100"]
    security_groups = ["${aws_security_group.sg_testvpc.id}"]  
}
```

EIP也要申請

```
resource "aws_eip" "web-eip" {
    vpc = true
    network_interface = aws_network_interface.webserver-nic.id
    associate_with_private_ip = "192.168.1.100"
    depends_on = [aws_internet_gateway.igw] 
}
```

創立EC2和創立網頁伺服器(裡面的資訊要記得更改)

```
resource "aws_instance" "webserver" {
  ami="ami-0261755bbcb8c4a84"
  instance_type = "t2.micro"
  availability_zone = "us-east-1a"
  key_name = "myAWS"

  network_interface {
    device_index = 0
    network_interface_id = aws_network_interface.webserver-nic.id
  }
  
  user_data = <<-EOF
              #!/bin/bash
              sudo apt update -y
              sudo apt install apache2 -y
              sudo systemctl start apache2
              sudo bash -c 'echo your very first web server > /var/www/html/index.html'
              EOF   
  tags ={
    Name = "web-server"
  }
}
```

完成後，就會和之前創立的網頁伺服器一樣，可以連結，裡面會顯示your very first web server。

![image](https://github.com/Vialbum/awsclassnote/assets/81508614/6fbcbe78-fb00-42e4-8304-de7e07f4e742)

### 全部的code

```
provider "aws" {
  region = "us-east-1"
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
    availability_zone = "us-east-1a"
    tags = {
        Name = "testvpc-web"
    }
}

resource "aws_internet_gateway" "igw" {
    vpc_id="${aws_vpc.testvpc.id}"
    tags = {
        Name = "testvpc-igw"
    }
}

resource "aws_route_table" "myrt" {
    vpc_id="${aws_vpc.testvpc.id}"

    route {
        cidr_block="0.0.0.0/0"
        gateway_id = "${aws_internet_gateway.igw.id}"
    }

    tags = {
        Name = "testvpc-rt"
    }
}

resource "aws_route_table_association" "myrt_assoc" {
    subnet_id = aws_subnet.testvpc-web.id
    route_table_id = aws_route_table.myrt.id
}

resource "aws_security_group" "sg_testvpc" {
    name = "sg_testvpc"
    description="security group for testvpc"
    vpc_id="${aws_vpc.testvpc.id}"

    ingress {
       description = "HTTPS traffic"
       from_port = 443
       to_port = 443
       protocol ="tcp"
       cidr_blocks = ["0.0.0.0/0"]   
    }

    ingress {
       description = "HTTP traffic"
       from_port = 80
       to_port = 80
       protocol ="tcp"
       cidr_blocks = ["0.0.0.0/0"]   
    }

    ingress {
       description = "SSH traffic"
       from_port = 22
       to_port = 22
       protocol ="tcp"
       cidr_blocks = ["0.0.0.0/0"]   
    }

    egress {
        from_port = 0
        to_port = 0
        protocol ="-1"
        cidr_blocks= ["0.0.0.0/0"]  
    }

    tags = {
        Name = "sg_testvpc"
    }
}

resource "aws_network_interface" "webserver-nic" {
    subnet_id = aws_subnet.testvpc-web.id
    private_ips=["192.168.1.100"]
    security_groups = ["${aws_security_group.sg_testvpc.id}"]  
}

resource "aws_eip" "web-eip" {
    vpc = true
    network_interface = aws_network_interface.webserver-nic.id
    associate_with_private_ip = "192.168.1.100"
    depends_on = [aws_internet_gateway.igw] 
}

resource "aws_instance" "webserver" {
  ami="ami-0261755bbcb8c4a84"
  instance_type = "t2.micro"
  availability_zone = "us-east-1a"
  key_name = "myAWS"

  network_interface {
    device_index = 0
    network_interface_id = aws_network_interface.webserver-nic.id
  }
  
  user_data = <<-EOF
              #!/bin/bash
              sudo apt update -y
              sudo apt install apache2 -y
              sudo systemctl start apache2
              sudo bash -c 'echo your very first web server > /var/www/html/index.html'
              EOF   
  tags ={
    Name = "web-server"
  }
}
```