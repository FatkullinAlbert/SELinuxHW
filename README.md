# SELinuxHW
Домашнее задание на тему: "Работа с SELinux"
Задание:
Запустить nginx на нестандартном порту 3-мя разными способами:
переключатели setsebool;
добавление нестандартного порта в имеющийся тип;
формирование и установка модуля SELinux.
2. Обеспечить работоспособность приложения при включенном selinux.
развернуть приложенный стенд https://github.com/mbfx/otus-linux-adm/tree/master/selinux_dns_problems;
выяснить причину неработоспособности механизма обновления зоны (см. README);
предложить решение (или решения) для данной проблемы;
выбрать одно из решений для реализации, предварительно обосновав выбор;
реализовать выбранное решение и продемонстрировать его работоспособность.
Для начала надо установить Vagrant, VirtualBox для разворачивания ОС с примеров
И Ansible для реализации playbook во 2 задании.
Установка VirtualBox:
apt install virtualbox
Установка Vagrant:
wget -O - https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(grep -oP '(?<=UBUNTU_CODENAME=).*' /etc/os-release || lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list
sudo apt update && sudo apt install vagrant
Установка Ansible:
apt install software-properties-common
sudo add-apt-repository --yes --update ppa:ansible/ansible
sudo apt install ansible
В 1 задании мы запускаем nginx на нестандартном порту. Проблема заключается в том, что SELinux блокирует необычный (для nginx) порт.
Есть 3 способа запустить nginx.
1 способ: использование булевой переменной setsebool:
sudo setsebool -P nis_enabled on
sudo systemctl start nginx
sudo systemctl status nginx
После чего отключаем переменную и возвращаемся ко 2 способу
2 способ: добавление порта 4881 в тип http_port_t
sudo semanage port -a -t http_port_t -p tcp 4881
sudo systemctl start nginx
sudo systemctl status nginx
Удалем порт и идём к 3 способу
3 способ: создание и установка модуля SELinux
sudo semodule -i nginx_local.pp
sudo systemctl start nginx
sudo systemctl status nginx
На этом мы завершаем 1 часть
Во 2 части мы разворачиваем стенд из 2 машин и решаем проблемы SELinux:
SELinux блокирует запись в файлы зон, потому что они имеют неправильный контекст безопасности.
Для динамических обновлений процесс named должен иметь доступ на запись к файлам зон, что разрешено только для типа named_zone_t
Есть несколько решений:
-Изменить политику SELinux (создать модуль), разрешающий named запись в директории с типом named_conf_t. Это более сложно, но даёт постоянный эффект без изменения расположения файлов.
-Переместить файлы зон в каталог, который по умолчанию имеет тип named_zone_t (например, /var/lib/bind или /var/named) и настроить BIND на использование этого каталога.
Это самое правильное решение с точки зрения соответствия политике.
-Изменить контекст временно с помощью chcon. Это быстро, но после перезагрузки или перемаркировки (restorecon) контекст вернётся к исходному.
В рамках данного задания выберу 3 вариант:
На ns01 выполняем:
chcon -R -t named_zone_t /etc/named
-laZ /etc/named/dynamic
Перезапускаем BIND:
systemctl restart named
На client делаем:
nsupdate -k /etc/named.zonetransfer.key
> server 192.168.56.10
> zone ddns.lab
> update add www.ddns.lab. 60 A 192.168.56.15
> send
> quit
И проверяем результат:
dig @192.168.56.10 www.ddns.lab
Для сохранения изменений после перезагрузки добавим правило в файл контекстов:
sudo semanage fcontext -a -t named_zone_t "/etc/named(/.*)?"
sudo restorecon -Rv /etc/named
Домашнее задание выполнено!
