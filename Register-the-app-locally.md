# Register the APP

## Run the Register command
```
docker run -t -v  /home/<username>/.hydra/:/root/.hydra 560078195495.dkr.ecr.eu-west-1.amazonaws.com/hydra-debug hydra-debug register 560078195495.dkr.ecr.eu-west-1.amazonaws.com/hydra-debug
```

where <username> is your current username

This command registers the app inside your local .hydra apps folder