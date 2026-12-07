# mysql

_Port: 3306_

## Service Usage

basic sign-in, will prompt for password
```bash
mysql --user=user_name --password $db_name
```

pw on interaction
```bash
mysql -u $user -p'nds@0000'
```

sign-in with current user
```bash
mysql $db_name
```