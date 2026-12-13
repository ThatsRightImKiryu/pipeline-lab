# Занятие 1. Отчет

## Шаг 0.

<p align="center">
  <img src="image/1797083608431.png" width="50%">
</p>

Репозиторий [github.com/ThatsRightImKiryu/pipeline-lab](https://github.com/ThatsRightImKiryu/pipeline-lab)

<p align="center">
  <img src="image/1797083666338.png" width="100%">
</p>

<p align="center">
  <img src="image/image.png" width="50%">
</p>

<p align="center">
  <img src="image/image-1.png" width="100%">
</p>

Надеюсь, токеном светить необязательно

<p align="center">
  <img src="image/image-2.png" width="100%">
</p>

<p align="center">
  <img src="image/image-3.png" width="50%">
</p>


# Шаг 1

Не особо зеленое

<p align="center">
  <img src="image/image-4.png" width="100%">
</p>

<p align="center">
  <img src="image/image-5.png" width="100%">
</p>

Приложение живое, при запросе через браузера нет favicon, но вроде в данном случае ок

<p align="center">
  <img src="image/image-6.png" width="50%">
</p>

# Шаг 2

<p align="center">
  <img src="image/image-7.png" width="100%">
</p>

# Шаг 3

<p align="center">
  <img src="image/image-8.png" width="100%">
</p>

# Шаг 4

Хорошо, что пайплайн упал

<p align="center">
  <img src="image/image-9.png" width="100%">
</p>

После фикса версии питона в докере все зеленое

<p align="center">
  <img src="image/image-10.png" width="100%">
</p>

## Шаг 5

Опубликованный образ в GHCR из пайплана

https://github.com/ThatsRightImKiryu/pipeline-lab/pkgs/container/pipeline-lab

<p align="center">
  <img src="image/image-11.png" width="100%">
</p>

Теперь образ есть в packages репозитория

<p align="center">
  <img src="image/image-12.png" width="50%">
</p>

## Шаг 6

<p align="center">
  <img src="image/image-14.png" width="100%">
</p>

<p align="center">
  <img src="image/image-13.png" width="100%">
</p>

## Шаг 7

Я работа/учусь на macos, поэтому пришлось пересобрать образ для arm64, а еще пока в начале делал, то пуллил для amd64 и это записалось в кэш. Нужно было переткнуть кэш, а то выдавало ошибку пула, а при запуске ожидаемо несовместимость платформы

Переделал from на ubuntu-arm

<p align="center">
  <img src="image/image-15.png" width="100%">
</p>

После махинаций все ок

<p align="center">
  <img src="image/image-16.png" width="100%">
</p>

Приложение отдает хэш коммита

<p align="center">
  <img src="image/image-18.png" width="50%">
</p>