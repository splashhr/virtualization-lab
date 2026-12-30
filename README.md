# Notes App в Docker на виртуальном сервере

Лабораторная работа № 5 «Виртуализация и контейнеризация», дисциплина «Операционные системы».

## Состав команды

| Участник | Группа | Вклад |
|---|---|---|
| Владимиров Савелий Олегович | ИТ-1 | Подготовка ВМ и сети, SSH-доступ по ключу, установка Docker с автозапуском, проверка восстановления после перезагрузки ВМ, отчёт |
| Пустосмехов Михаил Сергеевич | ИТ-10 | `Dockerfile`, `.dockerignore`, `.gitignore`, сборка и запуск контейнера с томом и лимитами, обновление до версии 2.0, README |
| Захаров Михаил Александрович | ИТ-10 | Проверка приложения: работа в браузере, заметка `volume-test`, `/health`; проверка контейнера: логи, пользователь, том и лимиты через `docker inspect` и `docker stats`, сравнение контейнера с ВМ |

## Виртуальный сервер

Используется уже подготовленная учебная ВМ (VPS на гипервизоре KVM).

| Параметр | Значение |
|---|---|
| Гипервизор | KVM (`systemd-detect-virt` → `kvm`) |
| Гостевая ОС | Ubuntu 26.04 LTS, ядро 7.0.0, без графической оболочки |
| vCPU | 1 (AMD EPYC 9354) |
| RAM | 955 МиБ |
| Диск | 15 ГиБ, ext4 |
| Пользователь | `student`, входит в группу `sudo` |
| ПО | OpenSSH Server, Docker Engine 29.10, Git, curl |

Ресурсов меньше, чем в задании (2 vCPU, 2–4 ГиБ RAM, диск от 20 ГиБ): для приложения с лимитами 0,5 CPU и 256 МиБ этого достаточно.

## Сеть и доступ

Сервер находится в интернете, поэтому порт приложения опубликован только на loopback-интерфейсе ВМ, а с основного компьютера к нему ходят через SSH-туннель. Так сервис недоступен извне, а в основной ОС он открывается по тому же адресу, что и в стандартной схеме с NAT.

| Назначение | Основная ОС | ВМ |
|---|---|---|
| SSH | — | `85.31.148.156:22` |
| HTTP | `127.0.0.1:8080` (SSH-туннель) | `127.0.0.1:8080` → контейнер `8000` |

```text
Основная ОС (Windows 11)
├── SSH → 85.31.148.156:22
└── 127.0.0.1:8080 ──SSH-туннель──► ВМ 127.0.0.1:8080
                                    └── Docker: 127.0.0.1:8080 → 8000
                                        └── контейнер notes-app
                                            └── /app/data ← том notes-data
```

## Подключение по SSH

Ключ создаётся в основной ОС, на сервер добавляется только публичная часть (`~/.ssh/authorized_keys` пользователя `student`):

```bash
ssh-keygen -t ed25519 -f ~/.ssh/lab5_ed25519
ssh -o PreferredAuthentications=publickey -o IdentitiesOnly=yes -i ~/.ssh/lab5_ed25519 student@85.31.148.156
```

Туннель для доступа к приложению из основной ОС:

```bash
ssh -N -L 8080:127.0.0.1:8080 -i ~/.ssh/lab5_ed25519 student@85.31.148.156
```

После этого приложение открывается в браузере основной ОС по адресу http://127.0.0.1:8080.

## Установка Docker

По [официальной инструкции](https://docs.docker.com/engine/install/ubuntu/):

```bash
sudo apt-get update
sudo apt-get install -y ca-certificates curl git
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "$VERSION_CODENAME")
Components: stable
Signed-By: /etc/apt/keyrings/docker.asc
EOF
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo docker run --rm hello-world
systemctl is-active docker
systemctl is-enabled docker
```

## Сборка и запуск

```bash
git clone https://github.com/splashhr/virtualization-lab.git
cd virtualization-lab
git checkout v1.0
sudo docker build -t notes-app:v1 .
sudo docker volume create notes-data
sudo docker run -d --name notes-app \
  -p 127.0.0.1:8080:8000 \
  -v notes-data:/app/data \
  -e APP_NAME="Заметки" \
  --cpus=0.5 --memory=256m \
  --restart=unless-stopped \
  notes-app:v1
```

## Проверка состояния

```bash
curl -i http://127.0.0.1:8080/health
sudo docker ps
sudo docker logs notes-app
sudo docker exec notes-app id
sudo docker inspect -f '{{.HostConfig.NanoCpus}} {{.HostConfig.Memory}} {{.HostConfig.RestartPolicy.Name}}' notes-app
sudo docker stats --no-stream notes-app
```

## Обновление до версии 2.0

Версия 1.0 отмечена тегом `v1.0`, версия 2.0 — тегом `v2.0`.

```bash
git checkout v2.0
sudo docker build -t notes-app:v2 .
sudo docker stop notes-app
sudo docker rm notes-app
sudo docker run -d --name notes-app \
  -p 127.0.0.1:8080:8000 \
  -v notes-data:/app/data \
  -e APP_NAME="Заметки" \
  --cpus=0.5 --memory=256m \
  --restart=unless-stopped \
  notes-app:v2
```

Том `notes-data` при этом не удаляется, поэтому заметки сохраняются. После `sudo reboot` контейнер поднимается сам благодаря `--restart=unless-stopped` и автозапуску службы Docker.

## Структура репозитория

```text
virtualization-lab/
├── app/
│   ├── app.py
│   └── requirements.txt
├── Dockerfile
├── .dockerignore
├── .gitignore
└── README.md
```
