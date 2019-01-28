# Полезные команды для управления Docker и Docker Compose

* Очистить docker от мусора
```
docker system prune
```
* Собрать актуальные образы
```
docker-compose build
```
* Запустить контейнеры
```
docker-compose up
```
* Однострочник для очистки, сборки и запуска
```
docker system prune && docker-compose build && docker-compose up
```
* Остановить контейнеры
```
docker-compose down
```

Рекомендуется использовать `tmux` для разработки и тестирования с использованием`docker-compose`.

## Полезные команды и клавиатурные комбинации `tmux`
* Запуск 
```
tmux
```
* Отключение от сессии tmux
```
Ctrl-b d
```
* Подключение к отключенной сессии
```
tmux a
```
* Создать окно
```
Ctrl-b c
```
* Переключиться на окно 0..9
```
Ctrl-b 0..9
```