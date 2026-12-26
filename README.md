Блок 4: Безопасность системы и файловые системы

ФИО студента: Резунов Александр Станиславович 

<div align="center">
 
 # 1. Настройка файрвола
  
<p>1.1. Установка и настройка UFW<p>

<p>Устанавливаем UFW и разрешаем только необходимые порты (SSH и HTTP/HTTPS):<p>

<img width="353" height="164" alt="скрин 1" src="https://github.com/user-attachments/assets/d5cfe779-aec6-49d9-8578-a4890a2917e4" />
<img width="317" height="120" alt="скрин 2" src="https://github.com/user-attachments/assets/4296ef62-cb74-44b3-8988-f00444356114" />


<p>1.2. Проверка правил файрвола<p>

<p>Проверяем статус UFW и правила iptables:<p>
 <div>
 <img width="279" height="100" alt="скрин 3" src="https://github.com/user-attachments/assets/95857f66-9b9f-4c3d-9ed7-3e0b91cb56f9" />
  </div>
<br>
 <div>
 <img width="365" height="244" alt="скрин 4" src="https://github.com/user-attachments/assets/5c0dd9db-7b38-4c56-9daf-17511dedb585" />
  </div>
<br>
 <div>
 <img width="344" height="59" alt="скрин 5" src="https://github.com/user-attachments/assets/34886baf-63d8-44a9-b322-90dde8360be3" />
 </div>
<br>


</div>

<div align="center">

 # 2. Обеспечение безопасности системы
<p>2.1. Настройка автоматических обновлений безопасности<p>

<p>Устанавливаем и настраиваем пакет unattended-upgrades:<p>

    sudo apt install unattended-upgrades -y
    sudo dpkg-reconfigure --priority=low unattended-upgrades

<img width="638" height="383" alt="скрин 6" src="https://github.com/user-attachments/assets/b56f3e20-cfee-49bb-a376-a1cfb3898ed4" />

В результате создаётся файл `/etc/apt/apt.conf.d/20auto-upgrades`.

<p>2.2. Установка и настройка fail2ban<p>

<p>Устанавливаем fail2ban для защиты от брутфорс-атак:<p>

    sudo apt install fail2ban -y
    sudo systemctl enable fail2ban
    sudo systemctl start fail2ban

<p>Создаём локальную конфигурацию:<p>

    sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local
    sudo nano /etc/fail2ban/jail.local

<p>В файле jail.local убеждаемся, что включена защита SSH:<p>

    [sshd]
    enabled = true
    port = ssh
    maxretry = 3
    bantime = 1h

<p>Перезапускаем сервис и проверяем статус:<p>

    sudo systemctl restart fail2ban
    sudo fail2ban-client status sshd

<img width="493" height="102" alt="скрин 7" src="https://github.com/user-attachments/assets/c4382fb8-725c-4b44-8107-a8c85fd79a13" />

 # 3. Управление файловыми системами

<p>3.1. Создание и подключение нового виртуального диска<p>

<p>В настройках VirtualBox добавляем новый виртуальный диск. После запуска ВМ проверяем, что диск виден:<p>

<img width="238" height="75" alt="скрин 8" src="https://github.com/user-attachments/assets/0dd30daf-98cc-4494-bb1f-8ed262b4d21b" />

<p>3.2. Форматирование в ext4 и монтирование<p>

<p>Форматируем диск в ext4 и монтируем в /mnt/storage и проверяем монтирование:<p>

<img width="357" height="183" alt="скрин 9" src="https://github.com/user-attachments/assets/15e36818-323e-4572-8709-3060755fcf9e" />
<p>3.3. Автоматическое монтирование при загрузке<p>

<p>Получаем UUID диска и добавляем запись в /etc/fstab:<p>

    sudo blkid /dev/sdb
    sudo nano /etc/fstab

<p>Добавляем строку:<p>

<p>UUID=<ваш-UUID> /mnt/storage ext4 defaults 0 2<p>

<img width="465" height="189" alt="скрин 10" src="https://github.com/user-attachments/assets/f25389c7-3133-47a6-84de-be4d385d3474" />


<p>Проверяем корректность fstab:<p>

    sudo mount -a

 # 4. Мониторинг дискового пространства

<p>4.1. Анализ использования диска<p>

<p>Используем команды du, df, lsblk, fdisk:<p>

<img width="522" height="190" alt="скрин 11" src="https://github.com/user-attachments/assets/397e44ca-1ddf-4b47-8b03-36424b00a023" />
<img width="488" height="182" alt="скрин 12" src="https://github.com/user-attachments/assets/6962954f-8922-4a71-bf85-0708d517ea02" />


<p>4.2. Автоматическое оповещение при достижении 80% использования<p>

<p>Создаём скрипт /usr/local/bin/disk_check.sh:<p>

    sudo nano /usr/local/bin/disk_check.sh

<p>Содержимое скрипта:<p>

<img width="469" height="126" alt="скрин кода" src="https://github.com/user-attachments/assets/abdd60d2-34e2-43ff-b63b-6d4650199e18" />

<p>Делаем скрипт исполняемым:<p>

    sudo chmod +x /usr/local/bin/disk_check.sh

<p>Добавляем задание в cron (проверка каждый час):<p>

    sudo crontab -e

<p>Добавляем строку:<p>

    0 * * * * /usr/local/bin/disk_check.sh

<img width="419" height="230" alt="скрин 13" src="https://github.com/user-attachments/assets/783a8cc2-bced-419e-b725-874d1b9242f2" />

 # Вывод

<p>
В ходе выполнения четвёртого блока обеспечена базовая защита сервера и настроено управление хранилищем: сконфигурирован файрвол UFW (порты SSH, HTTP/HTTPS) с проверкой iptables, активированы автообновления безопасности (unattended-upgrades) и защита от брутфорса (fail2ban). Дополнительно подключён и отформатирован в ext4 новый виртуальный диск с автомонтированием в /mnt/storage через /etc/fstab, освоены утилиты анализа дисков (df, du, lsblk, fdisk) и настроен cron-скрипт для уведомления при заполнении диска на 80%. Цель работы достигнута.<p>

</div>
