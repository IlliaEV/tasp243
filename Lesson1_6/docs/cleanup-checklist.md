# Чекліст та порядок видалення ресурсів (Cleanup)

Видалення ресурсів виконується у зворотному порядку до їхніх залежностей, щоб уникнути помилок блокування (наприклад, неможливо видалити Target Group, поки до нього прив'язаний ALB, або видалити VPC, поки в ній є активні мережеві інтерфейси ALB/EC2).

## Порядок видалення

1. **Application Load Balancer (`cloud-portal-alb`)** — звільняє мережеві інтерфейси ENI у підмережах та відв'язує Target Group.
2. **Target Group (`cloud-portal-tg`)** — видаляється після зупинки ALB.
3. **EC2 інстанси (`web-a`, `web-b`)** — повне знищення (`terminate-instances`) разом із прикріпленими EBS-дисками.
4. **S3 Bucket (`cloud-portal-frontend-1796153952`)** — попереднє очищення об'єктів (`aws s3 rm --recursive`) і видалення самого бакета.
5. **Lambda Function (`cloud-portal-health-status`)** — видалення функції та її лог-груп у CloudWatch.
6. **Мережева інфраструктура VPC (якщо не передається в наступний модуль):** Security Group → Network ACL → Route Table → Subnets → Internet Gateway (detach + delete) → VPC.

## Команди очищення в AWS CloudShell

```bash
source ~/cloud-portal.env

# 1. Видалення ALB
aws elbv2 delete-load-balancer --load-balancer-arn "$ALB_ARN"
sleep 15

# 2. Видалення Target Group
aws elbv2 delete-target-group --target-group-arn "$TG_ARN"

# 3. Знищення EC2 інстансів та очікування завершення
aws ec2 terminate-instances --instance-ids "$INSTANCE_A_ID" "$INSTANCE_B_ID"
aws ec2 wait instance-terminated --instance-ids "$INSTANCE_A_ID" "$INSTANCE_B_ID"

# 4. Очищення та видалення S3 bucket
aws s3 rb "s3://$BUCKET_NAME" --force

# 5. Видалення Lambda
aws lambda delete-function --function-name "$FUNCTION_NAME"
