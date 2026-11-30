# SSH

_Port: 22_

## Service Usage

Connect with ssh
```bash
ssh -i keyfile $un@$ip
```
Create ssh key
```bash
ssh-keygen -t rsa -f mykey -N ''
```
Public key scumming
```bash
echo "public_key" > /root/.ssh/authorized_keys
```