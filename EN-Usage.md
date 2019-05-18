1. Download https://github.com/admin-ll55/SDGO_DB/archive/master.zip .
2. Copy ```sdgo``` to ```www``` under web server.
3. Import ```sdgo.sql``` to ```sdgo``` database via phpmyadmin or mysql shell.
4. Execute the following code via phpmyadmin or mysql shell.
```sql
GRANT USAGE ON *.* TO 'sdgo_user'@'localhost' IDENTIFIED BY 'abcd';
GRANT SELECT ON `sdgo`.* TO 'sdgo_user'@'localhost';
```
5. Open ```http://localhost/sdgo/search_v2``` via web browser.