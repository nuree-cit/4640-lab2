# 4640-lab2

### Part 1 - Create a new SSH key pair in your local development environment.
```bash
ssh-keygen -t ed25519 -f $HOME/.ssh/wkone -C "week2_lab2_key"
```
`-t` assign the key type to ed25519

`-f` give a file path and name

`-C` make a comment to identify the key


### Part 3 - Write two scripts that will connect to your remote server via SSH using the key you created in part 1.

another file that will create environment variables for your 
- username
- IP address
- SSH key path

#### `another_file`
```bash
export ENV_USERNAME="admin"
export ENV_IP="54.187.189.8"
export ENV_SSH="$HOME/.ssh/wkone"
```

#### script 1 - `nginx-install`
```bash
#!/usr/bin/env bash

# sourcing file to get environment variables
source another_file

# connecting to remote server via ssh with the varialbes we called, and using heredoc to run commands to install nginx
# using option -y to avoid being prompted for confirmation
# using option --now to enable and start the nginx
ssh -i "$ENV_SSH" "$ENV_USERNAME@$ENV_IP" << EOF
sudo apt update -y && \
sudo apt install -y nginx
sudo systemctl enable --now nginx
EOF
```

#### script 2 - `document-write`
```bash
#!/usr/bin/env bash

# sourcing file to get environment variables
source another_file

# connecting to remote server via ssh with the varialbes we called, and using heredoc to run commands inside the remote server
# run chmod to change permission to overwrite the html file
# using the second heredoc to write the html file with multiple lines of new contents
# using \ before the dollar sign for date, to provide the command from being executed on local machine instead of remote server
# using % formatting to format the date as dd/mm/yy
# reloading nginx to apply the changes after overwriting the html file
ssh -i "$ENV_SSH" "$ENV_USERNAME@$ENV_IP" << EOF
sudo chmod 777 /var/www/html/index.nginx-debian.html
cat << EOF2 > /var/www/html/index.nginx-debian.html
<!DOCTYPE html>
<html lang='en'>
<head>
  <meta charset='UTF-8'>
  <meta name='viewport' content='width=device-width, initial-scale=1.0'>
  <title>Hello World</title>
</head>
<body>
  <h1>Hello World!</h1>
  <p>Today's date is: \$(date +"%d/%m/%Y")</p>
</body>
</html>
EOF2
sudo systemctl daemon-reload nginx
EOF
```

### Screenshot
![haha](image.png)
