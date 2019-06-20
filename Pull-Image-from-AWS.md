# Pull the image from AWS

## AWS Login
```
$(aws ecr get-login --no-include-email --region eu-west-1)
```
The output of this command has to contain the string
```
Login Succeeded
```
to be considered successfully

## Pull the image
```
docker pull 560078195495.dkr.ecr.eu-west-1.amazonaws.com/hydra-debug
```

## Run the Register command
```
docker run -t -v  /home/stephen/.hydra/:/root/.hydra 560078195495.dkr.ecr.eu-west-1.amazonaws.com/hydra-debug hydra-debug register 560078195495.dkr.ecr.eu-west-1.amazonaws.com/hydra-debug
```