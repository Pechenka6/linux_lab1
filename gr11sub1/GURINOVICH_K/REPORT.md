# Лабораторная 1 - Анализ логов

## Цель
Освоить базовые инструменты командной строки для анализа логов в UNIX-подобных системах(для выполнения работы использовалась macOS).

## Решения и шаги

### Задание A: TOP-5 слов в системных логах
```
sudo cat /var/log/system.log | tr -cs '[:alnum:]' '\n' | tr '[:upper:]' '[:lower:]' | sort | uniq -c | sort -nr | head -n 5
```
[Вывод:](images/image1.png)

### Задание B: TOP-10 IP с неудачными попытками входа
```
cat logs/auth.log | grep -E '(Failed|Invalid)' | grep -oE '([0-9]{1,3}\.){3}[0-9]{1,3}' | sort | uniq -c | sort -nr | head -n 10 | sed -E 's/([0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.)[0-9]{1,3}/\1x/g'
```
[Вывод:](images/image2.png)

### Задание C: TOP-10 устанавливаемых пакетов

Логи Homebrew:
```
find brew_install.log -exec cat {} \; | grep -i "install" | grep -oE 'Installing [^ ]+' | cut -d' ' -f2 | sort | uniq -c | sort -nr | head -n 10
```
[Вывод:](images/image3.png)

## Как проверяли
Все команды тестировались на macOS с актуальной версией системы, проверялась работоспособность и корректность вывода.
