■Set-Up
1. Create S3 for tfstate ex)example-dev-tfstate-bucket
2. mv ./.env_default ./.env
2. Install aws-cli in local
3. Create aws-profile ex) aws configure --profile [profile-name]

If you use Idc, run the command below

```
aws configure sso
```

```
aws sso login --profile [profile-name]
```

■Resources
<br />
Network
<br />
EC2
<br />

■terraform
```
docker-compose run --rm terraform-dev init
docker-compose run --rm terraform-dev plan
docker-compose run --rm terraform-dev apply
```

```
docker-compose run --rm terraform-stg init
docker-compose run --rm terraform-stg plan
docker-compose run --rm terraform-stg apply
```

```
docker-compose run --rm terraform-prd init
docker-compose run --rm terraform-prd plan
docker-compose run --rm terraform-prd apply
```
<br>

■tflint
<br>
・initial set-up
```
docker-compose run --rm terraform-tflint --chdir=/workdir/env/[env] --init
```

・Execute analysis
```
docker-compose run --rm terraform-tflint --chdir=/workdir/env/[env] --recursive
```