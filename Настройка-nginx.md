1. Обновить локальный список пакетов
* ```sudo apt-get update```
* ```sudo apt-get install nginx```
2. Настроить файрвол
* Показать настройки файрвола
* ```sudo ufw app list```
* Разрешить трафик только для порта 80.
* ```sudo ufw allow 'Nginx HTTP'```
* Проверить изменения
* ```sudo ufw status```
3. Проверить работу веб-сервера
* ```systemctl status nginx```
