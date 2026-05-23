# Домашнее задание к занятию 4 «Работа с ролями»

 Для выполнения задания первое я создала requirements.yml и скачала роль ClickHouse

 ![1](screenshots/1.png)

 далее создала vector-role

 ![2](screenshots/2.png)

 далее заполнила роли Vector, чтобы полностью заменить старые задачи из плейбука

 ![3](screenshots/3.png)

 ![4](screenshots/4.png)

 далее создала роль lighthouse-role, по такому же принципу что и vector-role

 ![5](screenshots/5.png)

 обновила inventory/prod.yml

 ![6](screenshots/6.png)

 плейбук запустила через 
 ansible-playbook -i inventory/prod.yml site.yml

 в итоге все 3 сервиса успешно установлены

 ![7](screenshots/7.png)


 ссылки на репозитории:
 
 https://github.com/Kaulina/vector-role

 https://github.com/Kaulina/lighthouse-role/tree/main

