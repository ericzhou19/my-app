# ECS Nginx with ALB - CloudFormation Template

This repository contains a CloudFormation template to deploy:
- ECS Cluster
- Nginx service running on Fargate
- Application Load Balancer (ALB) to expose the nginx service

## Prerequisites

- AWS CLI configured with appropriate permissions
- Docker image for nginx (uses public `nginx:latest` by default)

## Deployment Steps

1. **Create the CloudFormation stack:**
   ```bash
   aws cloudformation create-stack \
     --stack-name ecs-nginx-alb \
     --template-body file://ecs-nginx-cloudformation.yaml \
     --parameters ParameterKey=VpcId,ParameterValue=your-vpc-id \
                  ParameterKey=SubnetIds,ParameterValue="subnet-1,subnet-2" \
     --capabilities CAPABILITY_IAM
   ```

2. **Monitor stack creation:**
   ```bash
   aws cloudformation describe-stacks --stack-name ecs-nginx-alb
   ```

3. **Get the ALB DNS name after successful deployment:**
   ```bash
   aws cloudformation describe-stacks --stack-name ecs-nginx-alb --query 'Stacks[0].Outputs'
   ```

## Parameters

- **VpcId**: The VPC ID where you want to deploy the resources
- **SubnetIds**: Comma-separated list of subnet IDs (at least 2 for ALB)
- **DesiredCount**: Number of nginx tasks to run (default: 1)
- **ContainerPort**: Port that nginx container listens on (default: 80)

## Outputs

- **LoadBalancerDNS**: The DNS name of the Application Load Balancer
- **TargetGroupArn**: ARN of the target group for the nginx service

## Customization

To use a custom nginx image, modify the `Image` parameter in the task definition or update the template to accept an image parameter.