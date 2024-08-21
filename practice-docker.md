Как запустить приложение
Для примера возьмём простое приложение — API на Python, которое будет использовать в некоторых запросах Postgres. 
1️⃣ Запустите Postgres из уже готового образа:
docker run --name postgres-db \
-e POSTGRES_PASSWORD=apipass \
-e POSTGRES_DB=api \
-e POSTGRES_USER=apiuser \
-p 5432:5432 \
-d postgres:16.2-alpine 
2️⃣ Создайте директорию simple_python_app в домашнем каталоге и перейдите в него:
mkdir ~/simple_python_app
cd ~/simple_python_app 
3️⃣ Создайте файл ~/simple_python_app/app.py со следующим содержимым:
☝️ Вам необязательно понимать то, что написано на языке Python, достаточно просто скопировать содержимое в файл.
from fastapi import FastAPI
import psycopg2
import os

app = FastAPI()

DATABASE_HOST = os.getenv("API_DB_HOST", "localhost")
DATABASE_PORT = os.getenv("API_DB_PORT", "5432")
DATABASE_NAME = os.getenv("API_DB_NAME", "api")
DATABASE_USER = os.getenv("API_DB_USER", "apiuser")
DATABASE_PASS = os.getenv("API_DB_PASS", "apipass")

DATABASE_URL = f"postgresql://{DATABASE_USER}:{DATABASE_PASS}@{DATABASE_HOST}:{DATABASE_PORT}/{DATABASE_NAME}"

conn = psycopg2.connect(DATABASE_URL)
cursor = conn.cursor()

@app.get("/")
async def root():
    cursor.execute(
        "SELECT version();"
    )
    item = cursor.fetchone()
    return {"message": "Hello World",
            "postgres_version": item[0]}

@app.get("/hello/{name}")
async def say_hello(name: str):
    return {"message": f"Hello {name}"} 
4️⃣ Создайте файл ~/simple_python_app/requirements.dev.txt со следующим содержимым:
fastapi==0.110.2
uvicorn[standard]==0.29.0
psycopg2-binary==2.9.9 
5️⃣ Создайте файл ~/simple_python_app/requirements.txt со следующим содержимым:
fastapi==0.110.2
uvicorn[standard]==0.29.0
psycopg2==2.9.9 
6️⃣ Для локальной разработки Python разработчики иногда используют так называемый virtual env для установки зависимостей в выделенном окружении. Для примера создайте такое окружение и установите зависимости requirements.dev.txt:
Для этого выполните следующие команды в каталоге ~/simple_python_app/:
python3 -m venv venv 
Создание виртуального окружения
source ./venv/bin/activate 
Активация виртуального окружения
pip install -r requirements.dev.txt 
Установка зависимостей
7️⃣ Перед тем, как собрать образ приложения на Python запустите его локально:
uvicorn app:app --host 0.0.0.0 
8️⃣ Перейдите по ссылке http://<внешний IP yc-toolbox>:8000. 
Получите <внешний IP yc-toolbox> с помощью запроса к [сервису метаданных](https://yandex.cloud/ru/docs/compute/concepts/vm-metadata) из виртуальной машины:
curl -H Metadata-Flavor:Google 169.254.169.254/computeMetadata/v1/instance/network-interfaces/0/access-configs/0/external-ip 
9️⃣ В результате вы увидите ответ API:
{
message: "Hello World",
postgres_version: "PostgreSQL 16.2 on x86_64-pc-linux-musl, compiled by gcc (Alpine 13.2.1_git20231014) 13.2.1 20231014, 64-bit"
} 
🔟 Остановите приложение, нажав Ctrl+C.
Как создать образ приложения
Для того, чтобы создать Docker-образ с приложением, вам необходим Dockerfile.
1️⃣ Создайте файл ~/simple_python_app/Dockerfile со следующим содержимым:
FROM python

# Копирование кода приложения
COPY . /app/

# Установка системных зависимостей для сборки зависимостей python
RUN apt-get update \
    && apt-get install -y gcc

# Установка зависмостей python
RUN pip install -r /app/requirements.txt

# Установка рабочей директории
WORKDIR /app

CMD ["uvicorn", "app:app", "--host", "0.0.0.0"] 
2️⃣ Запустите сборку приложения из папки ~/simple_python_app/:
docker build -t simple_python_app . 
3️⃣ После успешной сборки запустите контейнер с приложением:
docker run -e API_DB_HOST=<внутрениий IP yc-toolbox> -p 8001:8000 simple_python_app 
4️⃣ Получите