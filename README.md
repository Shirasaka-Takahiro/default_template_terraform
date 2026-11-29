■Set-Up
1. Create S3 for tfstate ex)example-dev-tfstate-bucket
2. mv ./.env_default ./.env
2. Install aws-cli in local
3. Create aws-profile ex) aws configure --profile profile-name

If you use Idc, run the command below

```
aws configure sso
```

■Resources
<br />
Network
<br />
EC2
<br />

■terraform
```
Run docker-compose run --rm terraform-dev init
Run docker-compose run --rm terraform-dev plan
Run docker-compose run --rm terraform-dev apply
```

```
Run docker-compose run --rm terraform-stg init
Run docker-compose run --rm terraform-stg plan
Run docker-compose run --rm terraform-stg apply
```

```
Run docker-compose run --rm terraform-prd init
Run docker-compose run --rm terraform-prd plan
Run docker-compose run --rm terraform-prd apply
```
<br>

■tflint
<br>
・initial set-up
```
Run docker-compose run --rm terraform-prd tflint --init
```

・Execute analysis
```
Run docker-compose run --rm terraform-prd tflint --recursive
```