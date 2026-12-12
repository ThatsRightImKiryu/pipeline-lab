# Занятие 1. Отчет

## Шаг 0.

![1797083608431](image/1797083608431.png)

Репозиторий [github.com/ThatsRightImKiryu/pipeline-lab](https://github.com/ThatsRightImKiryu/pipeline-lab)

![1797083666338](image/1797083666338.png)

![alt text](image/image.png)

![alt text](image/image-1.png)

Надеюсь, токеном светить необязательно

![alt text](image/image-2.png)

![alt text](image/image-3.png)


# Шаг 1

Не особо зеленое

![alt text](image/image-4.png)

![alt text](image/image-5.png)

Приложение живое, при запросе через браузера нет favicon, но вроде в данном случае ок

![alt text](image/image-6.png)

# Шаг 2

![alt text](image/image-7.png)

# Шаг 3

![alt text](image/image-8.png)

# Шаг 4

Хорошо, что пайплайн упал

![alt text](image/image-9.png)

После фикса версии питона в докере все зеленое

![alt text](image/image-10.png)

## Шаг 5

Опубликованный образ в GHCR из пайплана

https://github.com/ThatsRightImKiryu/pipeline-lab/pkgs/container/pipeline-lab

![alt text](image/image-11.png)

Теперь образ есть в packages репозитория

![alt text](image/image-12.png)

## Шаг 6

![alt text](image/image-14.png)

![alt text](image/image-13.png)

## Шаг 7

Я работа/учусь на macos, поэтому пришлось пересобрать образ для arm64, а еще пока в начале делал, то пуллил для amd64 и это записалось в кэш. Нужно было переткнуть кэш, а то выдавало ошибку пула, а при запуске ожидаемо несовместимость платформы

Переделал from на ubuntu-arm

![alt text](image/image-15.png)

После махинаций все ок

![alt text](image/image-16.png)

Приложение отдает хэш коммита

![alt text](image/image-18.png)