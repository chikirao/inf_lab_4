# Лабораторная работа 4

## Подготовка образа

1. Создаём `Dockerfile` на базе `ubuntu:24.04`. Устанавливаем пакеты `libaa-bin` (в нём есть `aafire`) и `iputils-ping` (для `ping`). Команду по умолчанию задаём как запуск `aafire`.

```Dockerfile
FROM ubuntu:24.04
RUN apt-get update && apt-get install -y libaa-bin iputils-ping
CMD ["aafire"]
```

![1](./imgs/image1.png)

2. Собираем образ с тегом `chikiraofire`.

![2](./imgs/image2.png)

## Запуск контейнеров с aafire

3. Запускаем первый контейнер `mycontainer1`. Из-за `CMD ["aafire"]` приложение стартует сразу.

`sudo docker run --name mycontainer1 -it chikiraofire`

4. В другом окне терминала запускаем второй контейнер `mycontainer2`.

`sudo docker run --name mycontainer2 -it chikiraofire`

5. Скриншот работающего `aafire` (контейнер не завершается сам, т.к. приложение бесконечное).

![3](./imgs/image3.png)

6. Проверяем список запущенных контейнеров, оба контейнера в статусе `Up`.

![4](./imgs/image4.png)

## Настройка сети между контейнерами

7. Создаём отдельную сеть `chikiraoNetwork`.

![5](./imgs/image5.png)

8. Подключаем оба контейнера к созданной сети.

![6](./imgs/image6.png)

9. Смотрим настройки сети. Контейнеры получили адреса в подсети сети: `mycontainer1` – `10.200.1.2/24`, `mycontainer2` – `10.200.1.3/24`.

`docker network inspect chikiraoNetwork`

![7](./imgs/image7.png)

## Проверка соединения ping

10. Пингуем контейнеры через `docker exec`. В первом запуске (`mycontainer1` -> `mycontainer2`) потерь нет. Во второй команде у меня в выводе видно, что `ping` пошёл на `1 (0.0.0.1)` (обрезалось имя хоста), из-за этого статистика показывает 100% потерь. Для проверки без таких эффектов удобнее пинговать по IP из `docker network inspect`.

![8](./imgs/image8.png)

Готово.