📚 Полезные ссылки
Подробнее про проект moby [на GitHub](https://github.com/moby/moby), который используется для сборки Docker Engine и Docker Desktop.
runC:
  
[подробнее про runC](https://github.com/opencontainers/runc);
функционал, заложенный в runC, [в анонсе в официальном блоге Docker](https://www.docker.com/blog/runc/).
containerd:
  
[подробнее про containerd](https://containerd.io/);
подробнее про containerd [в официальном анонсе](https://www.docker.com/blog/introducing-containerd/).
Union File Systems:
  [Документация Docker про устройство OverlayFS](https://docker-docs.uclv.cu/storage/storagedriver/overlayfs-driver/).
seccomp:
  [Документация по использованию seccomp в Docker.](https://docs.docker.com/engine/security/seccomp/)
capabilities:
  
[документации по безопасности Docker](https://docs.docker.com/engine/security/#linux-kernel-capabilities);
[документация по параметрам запуска контейнера](https://docs.docker.com/engine/reference/run/#runtime-privilege-and-linux-capabilities).








Рассмотрим по шагам, что происходит после того, как вы ввели команду docker run и нажали Enter:
1️⃣ Docker-CLI отправляет команду run и все её аргументы dockerd посредством вызова REST API.  
2️⃣ dockerd верифицирует корректность запроса, после чего проверяет, что образы доступны локально.
3️⃣ Когда образ готов, dockerd делегирует контроль containerd для создания контейнера из образа.
4️⃣ containerd настраивает окружение контейнера: создаёт файловую систему контейнера, сетевые интерфейсы и прочие способы изоляции.
5️⃣ containerd делегирует создание и запуск контейнера runC.
6️⃣ Когда контейнер запущен, containerd наблюдает за статусом контейнера и управляет его жизненным циклом.





Ссылки на полезные материалы
Все команды Docker [в официальной документации](https://docs.docker.com/reference/cli/docker/).
Команды для остановки контейнеров: 
команда docker stop [в документации](https://docs.docker.com/reference/cli/docker/container/stop/);
команда docker kill [в документации](https://docs.docker.com/reference/cli/docker/container/kill/).
Подробнее про сигналы команд docker stop и docker kill [в Linux man pages](https://man7.org/linux/man-pages/man7/signal.7.html).
Параметры команды docker exec в [официальной документации](https://docs.docker.com/reference/cli/docker/container/exec/).
В следующем уроке подведём итоги темы.


[документации](https://docs.docker.com/reference/cli/docker/image/build/).

![Image-9](https://github.com/user-attachments/assets/7691f155-5639-40cf-b110-31885bb1683a)


📚 Полный список вы можете найти в [документации Docker](https://docs.docker.com/reference/dockerfile/).


📚 Полезные ссылки на документацию Docker
Про [инструкции](https://docs.docker.com/reference/dockerfile/#add).
Про [совместное использование CMD и ENTRYPOINT](https://docs.docker.com/reference/dockerfile/#understand-how-cmd-and-entrypoint-interact).
Про [опции при сборке образа контейнера.](https://docs.docker.com/reference/cli/docker/image/build/#options)
Реестр образов 
[Docker Hub](https://hub.docker.com/).


📚 [Удобная утилита dive](https://github.com/wagoodman/dive) для анализа слоёв сборки:



# Добавляем пользователя и назначаем его на каталог приложения
RUN addgroup --system app \
  && adduser --system --group app \
  && chown -R app:app /app/
USER app




Теперь для сервисного аккаунта нужны ключи авторизации, чтобы использовать на виртуальной машине yc-toolbox.  Удобнее всего воспользоваться утилитой yc, чтобы сохранить ключи сразу на виртуальной машине. Для этого на виртуальной машине yc-toolbox создайте ключи авторизации и сохраните их в файл ~/toolbox-sa-key.json:

yc iam key create --service-account-name toolbox-sa -o ~/toolbox-sa-key.json

Выполните команду, чтобы аутентифицироваться в Yandex Container Regity на виртуальной машине yc-toolbox:
cat ~/toolbox-sa-key.json | docker login \
  --username json_key \
  --password-stdin \
  cr.yandex 

 


Как работает плагин Docker Buildx

Чтобы посмотреть, какие платформы доступны для сборки с помощью Buildx выполните команду:
docker buildx ls 

Чтобы установить дополнительные эмуляторы на yc-toolbox, необходимо выполнить команду, которая установит дополнительные эмуляторы QEMU:
docker run --privileged --rm tonistiigi/binfmt --install all 


Сборка образа с помощью Buildx
Перед тем, как создать мультиплатформенный образ, необходимо создать новый Buildx сборщик:
docker buildx create --name mybuilder --bootstrap --use 

📚 Полезные ссылки на документацию Docker
Эмуляция QEMU — не самый быстрый способ сборки мультиплатформенных образов. Можно почитать о [дополнительных способах сборки](https://docs.docker.com/build/building/multi-platform/).
Подробнее про [Docker Container](https://docs.docker.com/build/drivers/docker-container/).
Подробнее про [Docker Driver](https://docs.docker.com/build/drivers/docker/).


📚 Дополнительные [примеры манифестов](https://github.com/docker/awesome-compose).

📚 Полезные ссылки на документацию
[Описание спецификации манифеста Docker Compose](https://docs.docker.com/compose/compose-file/)
[История развития Docker Compose](https://docs.docker.com/compose/intro/history/)



📚 Если вы хотите подробнее разобраться в параметрах Nginx, то посмотрите [документацию](https://nginx.org/ru/docs/).



📚 Как переопределяются переменные при использовании нескольких манифестов, рекомендуем подробнее изучить в [документации](https://docs.docker.com/reference/cli/docker/compose/#specifying-multiple-compose-files).


