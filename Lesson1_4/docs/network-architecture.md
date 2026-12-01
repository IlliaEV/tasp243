# Мережева архітектура Cloud Operations Portal

## Схема

```mermaid
flowchart TB
    Internet[Інтернет] --> IGW[Internet Gateway\nigw-02f82153bc96eda19]

    subgraph VPC[VPC: vpc-0d490ae1bcecb8109 / 10.0.0.0/16]
        RT[Public route table: rtb-0635cd1c95c5d7f22\n0.0.0.0/0 -> igw-02f82153bc96eda19]
        NACL[Network ACL: acl-0d584492f19fc4a70\nInbound HTTP 80, Ephemeral 1024-65535]
        ALB[Майбутній ALB]

        subgraph AZ1[Availability Zone: us-east-1a]
            SubnetA[Subnet A: subnet-072e4f7c5d3c41ac4\n10.0.1.0/24]
            WebA[Майбутній EC2 web-a]
        end

        subgraph AZ2[Availability Zone: us-east-1b]
            SubnetB[Subnet B: subnet-0ff192d087f216ed4\n10.0.2.0/24]
            WebB[Майбутній EC2 web-b]
        end

        SG[Security Group: sg-0a6e68f76b35a9850\nInbound HTTP 80]

        IGW --> RT
        RT --> SubnetA
        RT --> SubnetB
        NACL --> SubnetA
        NACL --> SubnetB
        SubnetA --> ALB
        SubnetB --> ALB
        ALB --> WebA
        ALB --> WebB
        SG -. застосовується до .-> ALB
        SG -. застосовується до .-> WebA
        SG -. застосовується до .-> WebB
    end
