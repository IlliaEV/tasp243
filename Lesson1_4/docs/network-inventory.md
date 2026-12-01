# Інвентар мережевих ресурсів

| Тип ресурсу | Назва | ID | CIDR або порт | AZ | Призначення | Залежності |
|---|---|---|---|---|---|---|
| VPC | `cloud-portal-vpc` | `vpc-0d490ae1bcecb8109` | `10.0.0.0/16` | Регіон `us-east-1` | Ізольована мережа проєкту | Регіон AWS (`us-east-1`) |
| Internet Gateway | `cloud-portal-igw` | `igw-02f82153bc96eda19` | IPv4 | Регіон `us-east-1` | Вихід public subnet до інтернету | `vpc-0d490ae1bcecb8109` |
| Subnet | `cloud-portal-subnet-a` | `subnet-072e4f7c5d3c41ac4` | `10.0.1.0/24` | `us-east-1a` | Перша public subnet | `vpc-0d490ae1bcecb8109` |
| Subnet | `cloud-portal-subnet-b` | `subnet-0ff192d087f216ed4` | `10.0.2.0/24` | `us-east-1b` | Друга public subnet | `vpc-0d490ae1bcecb8109` |
| Route table | `cloud-portal-public-rt` | `rtb-0635cd1c95c5d7f22` | `0.0.0.0/0` | Регіон `us-east-1` | Маршрутизація зовнішнього трафіку | `vpc-0d490ae1bcecb8109`, `igw-02f82153bc96eda19`, Subnets A і B |
| Network ACL | `cloud-portal-nacl` | `acl-0d584492f19fc4a70` | TCP `80`, `1024-65535` | Регіон `us-east-1` | Stateless-фільтрація на рівні subnet | `vpc-0d490ae1bcecb8109`, Subnets A і B |
| Security Group | `cloud-portal-sg` | `sg-0a6e68f76b35a9850` | TCP `80` | Регіон `us-east-1` | Stateful-доступ до web-сервісу | `vpc-0d490ae1bcecb8109` |
