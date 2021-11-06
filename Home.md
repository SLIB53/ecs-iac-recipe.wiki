# Snippets

## Build & Deploy

### Fish

```fish
# Build

begin
    ./app

    pack build my-service --builder paketobuildpacks/builder:base

    ..
end

# Deploy

begin
    ./infra

    ## create infrastructure

    terraform init
    terraform apply -auto-approve

    ## push image

    docker tag my-service:latest (terraform output -raw my_service_repository_url):latest    
    docker push (terraform output -raw my_service_repository_url):latest    

    ..
end
```

## Build & Deploy (locust branch)

### Fish

```fish
# Build

begin
        ./app

        docker build -t local/generic-uat:latest .

        ..
end

# Deploy

begin
        ./infra

        ## create infrastructure

        terraform init
        terraform apply -auto-approve

        ## push image

        docker tag generic-uat:latest (terraform output -raw generic_uat_repository_url):latest    
        docker push (terraform output -raw generic_uat_repository_url):latest    

        ..
end
```
