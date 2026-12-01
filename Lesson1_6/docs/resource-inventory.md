```markdown
# Інвентар ресурсів Cloud Operations Portal

Усі ресурси розгорнуті в регіоні `us-east-1` та промарковані тегом `Project=cloud-operations-portal`.

| Назва ресурсу | Тип | ID або ARN | Регіон | AZ | Призначення | Залежності |
|---|---|---|---|---|---|---|
| `cloud-portal-vpc` | VPC | `vpc-0d490ae1bcecb8109` | `us-east-1` | Регіональний | Ізольована мережа `10.0.0.0/16` | Регіон `us-east-1` |
| `cloud-portal-igw` | Internet Gateway | `igw-02f82153bc96eda19` | `us-east-1` | Регіональний | Вихід VPC в інтернет | `vpc-0d490ae1bcecb8109` |
| `cloud-portal-subnet-a` | Subnet | `subnet-072e4f7c5d3c41ac4` | `us-east-1` | `us-east-1a` | Публічна підмережа `10.0.1.0/24` | `vpc-0d490ae1bcecb8109` |
| `cloud-portal-subnet-b` | Subnet | `subnet-0ff192d087f216ed4` | `us-east-1` | `us-east-1b` | Публічна підмережа `10.0.2.0/24` | `vpc-0d490ae1bcecb8109` |
| `cloud-portal-public-rt` | Route Table | `rtb-0635cd1c95c5d7f22` | `us-east-1` | Регіональний | Маршрут `0.0.0.0/0` на IGW | VPC, IGW, Subnets A/B |
| `cloud-portal-nacl` | Network ACL | `acl-0d584492f19fc4a70` | `us-east-1` | Регіональний | Stateless-фільтр підмереж | VPC, Subnets A/B |
| `cloud-portal-sg` | Security Group | `sg-0a6e68f76b35a9850` | `us-east-1` | Регіональний | Stateful-фаєрвол (TCP 80) | `vpc-0d490ae1bcecb8109` |
| `cloud-portal-web-a` | EC2 Instance (`t3.micro`) | `i-0deb21f7d4388f141` | `us-east-1` | `us-east-1a` | Вебсервер Apache (вузол A) | Subnet A, `sg-0a6e68f76b35a9850` |
| `cloud-portal-web-b` | EC2 Instance (`t3.micro`) | `i-094644acdf341488a` | `us-east-1` | `us-east-1b` | Вебсервер Apache (вузол B) | Subnet B, `sg-0a6e68f76b35a9850` |
| `cloud-portal-tg` | Target Group | `arn:aws:elasticloadbalancing:us-east-1:517851986003:targetgroup/cloud-portal-tg/92c3b73a7cd99d43` | `us-east-1` | Регіональний | Перевірка здоров'я та маршрутизація на EC2 | VPC, EC2 A/B |
| `cloud-portal-alb` | Application Load Balancer | `arn:aws:elasticloadbalancing:us-east-1:517851986003:loadbalancer/app/cloud-portal-alb/65b07cb52dd9654d` | `us-east-1` | `us-east-1a`, `us-east-1b` | Балансування HTTP-навантаження | Subnets A/B, SG, Target Group |
| `cloud-portal-frontend-1796153952` | S3 Bucket | `cloud-portal-frontend-1796153952` | `us-east-1` | Регіональний | Хостинг статичного HTML-фронтенду | Сервіс Amazon S3 |
| `cloud-portal-health-status` | Lambda Function | `arn:aws:lambda:us-east-1:517851986003:function:cloud-portal-health-status` | `us-east-1` | Регіональний | Перевірка стану порталу (`status: ok`) | IAM роль `LabRole` |
