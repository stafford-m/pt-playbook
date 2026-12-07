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

If no .ssh exists
```bash
mkdir -p /home/user/.ssh
chmod 700 /home/user/.ssh
echo "pub_key" >> /home/user/.ssh/authorized_keys
chmod 600 /home/user/.ssh/authorized_keys
chown -R user:user /home/user/.ssh
ls -la /home/user/.ssh/authorized_keys
ssh -i priv_key user@$ip
```

For when you need to access a remote service
SSH local port forwarding
```bash
ssh -L $lport_desired:127.0.0.1:$rport_toforward $sshuser@$rhost -N
```
example
```text
ssh -i ~/.ssh/haris_key -L 8000:127.0.0.1:1337 haris@10.129.239.191 -N 
```
