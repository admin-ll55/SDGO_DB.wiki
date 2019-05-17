1. Copy ```sdgo``` to ```www/sdgo/``` under web server.
2. Import ```sdgo.sql``` to ```sdgo``` database via phpmyadmin or mysql shell.
3. Execute the following code via phpmyadmin or mysql shell.
```sql
GRANT USAGE ON *.* TO 'sdgo_user'@'localhost' IDENTIFIED BY 'abcd';
GRANT SELECT ON `sdgo`.* TO 'sdgo_user'@'localhost';
```