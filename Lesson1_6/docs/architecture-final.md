# Фінальна архітектура Cloud Operations Portal

## Архітектурна схема

```mermaid
flowchart TB
    User[Користувач] -.заблоковано політикою Lab.-> CF[CloudFront]
    User --> S3[S3: cloud-portal-frontend-1796153952]
    User --> ALB[ALB: cloud-portal-alb]
    ALB --> TG[Target Group: cloud-portal-tg]
    TG --> A[EC2 web-a / us-east-1a]
    TG --> B[EC2 web-b / us-east-1b]
    CLI[AWS CloudShell] --> Lambda[Lambda: cloud-portal-health-status]
    VPC[VPC: vpc-0d490ae1bcecb8109] --> A
    VPC --> B
    VPC --> ALB
    SG[Security Group: sg-0a6e68f76b35a9850] -.контроль.-> A
    SG -.контроль.-> B
    SG -.контроль.-> ALB
    NACL[Network ACL: acl-0d584492f19fc4a70] -.контроль subnet.-> VPC
