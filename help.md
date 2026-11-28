# Инструкция по развёртыванию ЛР4 в Kubernetes

Эта инструкция описывает локальное развёртывание приложения в кластер `kind`. На этом этапе приложение уже было перенесено из ЛР3: сервисы для автомобилей, аренды, оплат, Gateway и Redis оставлены рабочими через Docker Compose.

## 1. Подготовка Docker образов

Был создан бесплатный аккаунт Docker Hub с Docker ID `dockerlesa`.

В [docker-compose.yml](docker-compose.yml) для сервисов приложения добавлены имена образов:

- `dockerlesa/car-service:lab4`
- `dockerlesa/rental-service:lab4`
- `dockerlesa/payment-service:lab4`
- `dockerlesa/gateway-service:lab4`

Образ Gateway используется также для worker, поэтому отдельный образ worker не создавался.

Для входа в Docker Hub использовалась команда:

```bash
docker login -u dockerlesa
```

Затем образы собрали и опубликовали:

```bash
docker compose build
docker compose push car-service rental-service payment-service gateway-service
```

Синтаксис Compose проверяли командой:

```bash
docker compose config -q
```

Предупреждение об устаревшем поле `version` в Compose не мешает запуску.

## 2. Установка kind

На машине сначала проверили наличие Docker и клиентских утилит:

```bash
uname -m
command -v docker
command -v kubectl
command -v helm
```

Установлены были Docker, `kubectl` и `helm`, а `kind` отсутствовал.

Через пользователя без системных прав `kind` установили в `~/.local/bin`:

```bash
mkdir -p "$HOME/.local/bin"
wget --no-check-certificate -q -O "$HOME/.local/bin/kind" \
  https://kind.sigs.k8s.io/dl/latest/kind-linux-amd64
chmod +x "$HOME/.local/bin/kind"
export PATH="$HOME/.local/bin:$PATH"
kind --version
```

Была установлена версия `kind version 0.34.0-alpha+688af97dff2a4d`.

## 3. Создание kind-кластера

Добавлен файл [kind.yml](kind.yml). Это конфиг-файл для **kind** (Kubernetes in Docker) — инструмента, который поднимает локальный кластер Kubernetes внутри Docker-контейнера. Кластер будет из **одной ноды**, и она будет одновременно control plane и worker (классика для локальной разработки). Каждая нода kind — это отдельный Docker-контейнер. Также он пробрасывает порты (так как нода kind — это Docker-контейнер, и порты внутри него по умолчанию недоступны с твоей машины):

- контейнерный порт `80` на host-порт `8081`;
- контейнерный порт `443` на host-порт `8443`.

Внутри ноды на порты 80/443 как раз смотрит Ingress Controller (kind-версия манифеста использует `hostPort: 80/443`. Переназначение host-портов потребовалось, потому что порт `80` уже был занят. Первую попытку создания кластера с портом `80` Docker отклонил из-за сообщения `address already in use`.

Кластер создали командой:

```bash
export PATH="$HOME/.local/bin:$PATH"
cd /media/olesya/Learn/MAGA/сем_1/rsoi/lab_04/my_git_lab4
kind create cluster --name lab4 --config kind.yml
```

После создания переключение kubectl выполнялось на context `kind-lab4`. Готовность проверяли так:

```bash
kubectl get nodes
kubectl wait --for=condition=Ready nodes --all --timeout=120s
```

Нода должна перейти в состояние `Ready`.

## 4. Установка Ingress Controller

**Установить Ingress Controller** — значит развернуть в кластере Kubernetes программу-трафик-маршрутизатор, которая принимает входящие запросы из интернета и раздаёт их внутренним сервисам согласно правилам, записанным в ресурсах `Ingress`.

**Проблема, которую он решает.** По умолчанию поды в кластере — «внутренние»: к ним нельзя обратиться снаружи напрямую, у каждого свой IP внутри кластерной сети. Чтобы пользователи могли открыть твой gateway-сервис по `http://<адрес-кластера>/cars`, нужен Ingress Controller, который:

* примет трафик снаружи (на порт 80/443 балансировщика или ноды);
* посмотрит на путь и хост запроса;
* направит его в нужный сервис внутри кластера.

Обычно это обычный под с прокси-сервером (чаще всего NGINX, отсюда и название `ingress-nginx`), который публикуется наружу (через LoadBalancer или hostPort в kind). Сам по себе он ничего не знает о твоих сервисах.



Для публикации Gateway через Ingress установлен ingress-nginx:

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/main/deploy/static/provider/kind/deploy.yaml
kubectl wait --namespace ingress-nginx \
  --for=condition=Ready pod \
  --selector=app.kubernetes.io/component=controller \
  --timeout=180s
```

Проверка:

```bash
kubectl get pods -n ingress-nginx
```

Контроллер должен находиться в состоянии `1/1 Running`.



Полная цепочка трафика для запроса из твоего браузера или Postman:

<pre class="FuturisMarkdown-Pre"><div data-testid="codeblock" class="CodeBlock CodeBlock_overflow_visible CodeBlock_highlight"><div class="CodeBlock-StickyWrapper"><div class="CodeBlock-Header" data-testid="codeblock-header"><div class="CodeBlock-HeaderTitle" data-testid="codeblock-language">text</div><div class="CodeBlock-HeaderActions"></div></div><div class="CodeBlock-Stopper"></div></div><div class="CodeBlock-Content" data-testid="codeblock-content"><pre class="CodeBlock-ContentPre" data-testid="codeblock-code"><code class="hljs language-text">твоя машина :8081 → Docker-контейнер ноды :80 → под ingress-nginx-controller
→ согласно Ingress-правилам → сервис gateway → микросервисы
</code></pre></div></div></pre>

То есть после деплоя твои сервисы будут доступны по адресам вида `http://localhost:8081/cars` (HTTP) и `https://localhost:8443/...` (HTTPS). Именно поэтому в тестовом скрипте и Ingress-манифестах порт наружу — 80/443, а «снаружи» кластера ты стучишься на 8081/8443.

## 5. Общий Helm chart

Создана папка [helm/service](helm/service). Она содержит универсальный chart для всех микросервисов.

Представь, что ты печёшь торт по рецепту, но для разных гостей нужно чуть разное: у одного без орехов, у другого двойная порция. Рецепт один, а **блокнот с настройками** разный.

Chart — это и есть «рецепт + блокнот настроек»:

* **templates/** — рецепт: шаблоны, где на месте изменяемых вещей стоят плейсхолдеры вида `{{ ... }}`;
* **values.yaml** — блокнот с настройками по умолчанию;
* **Chart.yaml** — обложка рецепта: название и версия.

Когда ты запускаешь `helm install`, Helm берёт шаблоны, подставляет туда значения из values.yaml (и из того, что ты передала через `--set`), и получает на выходе **готовые YAML-манифесты Kubernetes** — именно их он отправляет в кластер. Сам Helm ничего в кластере не создаёт — он просто «пекарь», который рендерит текст.

Почему файлов 5, а не один: в Kubernetes нельзя одним объектом описать и «как запустить программу», и «как до неё достучаться по сети», и «как пустить наружу трафик» — это три разных типа объектов (Deployment, Service, Ingress). Поэтому три шаблона + два служебных файла.

Теперь по каждому файлу буквально:

- [helm/service/Chart.yaml](helm/service/Chart.yaml) описывает тип и имя chart;

  Ничего не исполняет. Это «паспорт» («обложка») чарта. Единственное, что важно запомнить: `version` — версия чарта, `appVersion` — версия того, что внутри. Они независимы.
- [helm/service/values.yaml](helm/service/values.yaml) содержит параметры образа, порта, переменных окружения, probes и Ingress;

  Это как «блокнот настроек по умолчанию».

  Почему два «порта»: один принадлежит программе внутри контейнера, второй — виртуальному «адресному столу» Service. Обычно их делают равными, чтобы не путаться.
- [helm/service/templates/deployment.yaml](helm/service/templates/deployment.yaml) создаёт Deployment и контейнер с probes;

  Это «как запустить программу».

  Deployment — это объект Kubernetes, который следит: «должно работать N копий вот такой программы».

  Имя объекта = **имя релиза**. Релиз — это то, что ты пишешь в команде: `helm install car-service helm/service`. Вот это `car-service` и есть Release.Name. Поэтому один чарт даёт объекты с разными именами — гениально просто.

  Значения в такие поля `{{ .Values.* }} подставляются из values.yaml (или то, что передали через --set).`
- [helm/service/templates/service.yaml](helm/service/templates/service.yaml) создаёт внутренний ClusterIP Service;

  Service — стабильный внутренний адрес и балансировщик. Поды умирают и меняют IP, а Service — нет. Соседние сервисы стучатся на `car-service:8070` — это имя Service, а не пода.
- [helm/service/templates/ingress.yaml](helm/service/templates/ingress.yaml) создаёт Ingress только когда параметр `ingress.enabled=true`.

  Всё обёрнуто в условие: создай Ingress только если включён. Для gateway ты передаёшь `--set ingress.enabled=true`, для остальных — не передаёшь, и файла в кластере просто не существует.

  Это «пропуск наружу». Ingress описывает, как обеспечить доступ к сервису из вне кластера.

### Как это собирается для одного сервиса

Берём твой вызов для car-service:

<pre class="FuturisMarkdown-Pre"><div data-testid="codeblock" class="CodeBlock CodeBlock_overflow_visible CodeBlock_highlight"><div class="CodeBlock-StickyWrapper"><div class="CodeBlock-Header" data-testid="codeblock-header"><div class="CodeBlock-HeaderTitle" data-testid="codeblock-language">bash</div><div class="CodeBlock-HeaderActions"></div></div><div class="CodeBlock-Stopper"></div></div><div class="CodeBlock-Content" data-testid="codeblock-content"><pre class="CodeBlock-ContentPre" data-testid="codeblock-code"><code class="hljs language-bash">helm upgrade --install car-service helm/service --set image.repository=dockerlesa/car-service ...
</code></pre></div></div></pre>

Helm мысленно делает так:

1. Берёт имя релиза → `car-service` → подставляет во все `{{ .Release.Name }}`.
2. Берёт values.yaml, поверх накладывает всё, что ты дала через `--set` (образ, порты, env).
3. Рендерит deployment.yaml → получается Deployment с образом `dockerlesa/car-service:lab4`, портом 8070 и пятью переменными DB\_\*.
4. Рендерит service.yaml → Service на порту 8070.
5. Ingress НЕ рендерит (enabled: false) — в кластере его не будет.
6. Отправляет результат в kubectl.

Для gateway всё то же самое, но с его значениями и с созданным Ingress.

### Проверка chart:

```bash
helm lint helm/service
```

`lint` — это «прогони синтаксическую проверку»: чарт валиден, шаблоны рендерятся без ошибок, типичные косяки (несовпадение отступов, забытые значения) будут подсвечены. А чтобы увидеть готовый результат глазами, до установки — `helm template car-service helm/service --set ...` выведет итоговый YAML прямо в терминал.

## 6. Развёртывание PostgreSQL

Создана папка [k8s](k8s). В ней размещены манифесты базы и Redis.

### Файл [k8s/postgres.yaml](k8s/postgres.yaml)

В файле на самом деле лежат **три отдельных манифеста**, склеенных в один файл через `---`. Это просто разделитель документов YAML. Когда ты пишешь `kubectl apply -f k8s/postgres.yaml`, Kubernetes создаст все три объекта: PVC (`PersistentVolumeClaim`), Deployment и Service. Один файл — три вещи.

#### **Манифест 1: PersistentVolumeClaim**

**Зачем это.** База данных должна хранить данные. Если бы Postgres писал их просто в файловую систему контейнера, то при перезапуске пода (а контейнер пересоздаётся — это норма жизни k8s) **все данные исчезли бы**. PVC — это «заявка на диск»: «дайте мне постоянное хранилище объёмом 1 Гб».

Порядок важен: PVC должен существовать **до** запуска Deployment, который его использует. Поэтому в инструкции сначала применяют `postgres.yaml` (в нём PVC идёт первым документом), а потом Helm-релизы сервисов, которые в базу пишут.

#### Манифест 2: Deployment Postgres

Deployment описывает, как запустить под с PostgreSQL и как его проверять на готовность.

Шапка и скелет те же, что в твоём chart'е — `apiVersion: apps/v1`, `kind: Deployment`, `selector`/`labels` с биркой `app: postgres`, `replicas: 1`. Новое здесь это переменные окружения. Официальный образ `postgres:13` при первом старте читает эти переменные: создаёт супер-пользователя `postgres` с паролем `postgres` и базу по умолчанию `postgres`. Это не настройка Kubernetes — это договорённость самого образа.

Здесь проба (`readinessProbe`) не HTTP (как у твоих сервисов), а **exec**: Kubernetes запускает команду `pg_isready` внутри контейнера — это штатная утилита Postgres, которая «проверяет, готова ли база принимать подключения». Код возврата 0 — под готов. `initialDelaySeconds: 10` — первые 10 секунд после старта не проверяем (базе надо успеть инициализироваться), `periodSeconds: 5` — потом проверяем каждые 5 секунд. Логика: пока проба не прошла, Service будет считать под неготовым и не отправлять на него трафик — твои микросервисы не начнут стучаться в ещё поднимающуюся базу.

Хранилище: две точки монтирования. Обрати внимание на элегантность: `volumeMounts` — это «где внутри контейнера подключить», а `volumes` — «что именно подключить». Том `data` — постоянный диск (PVC). Том `init` — это файлы из ConfigMap, смонтированные как будто это обычная папка на диске.

`/docker-entrypoint-initdb.d` — ещё одна договорённость официального образа: при первом запуске (когда база пустая) Postgres выполняет все скрипты из этой папки по алфавиту. Отсюда и имена файлов `10-create-user.sql`, `20-create-databases.sh` — чтобы порядок был предсказуемым.

#### Манифест 3: Service Postgres

```
# Service описывает, как обеспечить доступ к подам PostgreSQL в Kubernetes

```

Service описывает, как обеспечить доступ к подам PostgreSQL в Kubernetes

Самое важное здесь — `name: postgres`. Kubernetes создаёт внутренний DNS: в пределах кластера имя `postgres` разрешается в адрес этого Service. Поэтому в Helm-установках сервисов ты пишешь `DB_HOST=postgres` — это не произвольная строка, а буквальное имя этого Service. Так же работает `redis:6379` для worker'а.

Итого файл содержит:

- `PersistentVolumeClaim` объёмом `1Gi`;
- Deployment Postgres `13`;
- переменные `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`;
- readiness-probe через `pg_isready`;
- ClusterIP Service с именем `postgres`.

### Файл [k8s/postgres-init-configmap.yaml](k8s/postgres-init-configmap.yaml)

Файл создаёт:

- роль PostgreSQL `program` с паролем `test`;
- базы `cars`, `rentals`, `payments`;
- права на эти базы для роли `program`.

ConfigMap — это «папка с конфигами» в Kubernetes: набор текстовых файлов, которые можно монтировать в поды. Здесь ключи — имена файлов, значения — их содержимое. Именно эти два файла и окажутся в `/docker-entrypoint-initdb.d` благодаря тому второму тому из Deployment.

Что делают скрипты:

* `10-create-user.sql` — создаёт пользователя `program` с паролем `test`. Это тот самый `DB_USER`/`DB_PASSWORD`, который ты передаёшь микросервисам через `--set-string env[3]...`.
* `20-create-databases.sh` — bash-скрипт, который через `psql` создаёт **три базы** — `cars`, `rentals`, `payments` — и выдаёт пользователю `program` права на каждую. Это ровно требование лабы: «один физический instance, но у каждого сервиса своя виртуальная база». У всех сервисов общий Postgres, но car-service подключается к `cars`, rental — к `rentals`, payment — к `payments`, друг друга они не видят.

### Манифесты применили так:

```bash
kubectl apply -f k8s/postgres-init-configmap.yaml
kubectl apply -f k8s/postgres.yaml
kubectl wait --for=condition=Ready pod -l app=postgres --timeout=180s
```

В логах Postgres должно появиться создание роли и всех трёх баз.


Важно именно в таком порядке! Так как ConfigMap нужно создать **до** запуска Deployment — иначе под не сможет смонтировать несуществующий том и зависнет в статусе `ContainerCreating`/`PodInitializing`. А `kubectl wait` с `-l app=postgres` ждёт, пока под с биркой `app: postgres` станет готовым (пройдёт та самая проба `pg_isready`) — максимум 3 минуты.

Проверка через логи — потому что скрипты инициализации выполняются только при **первом** запуске, когда диск пустой. Если ты пересоздашь Deployment, но PVC останется, скрипты уже **не выполнятся** — база просто подхватит старые данные. Это нормально, но знай: «а давай добавлю ещё одну базу в скрипт и переапплаяну» не сработает без очистки тома.

## 7. Развёртывание Redis

Файл [k8s/redis.yaml](k8s/redis.yaml) создал Deployment и ClusterIP Service для Redis `7-alpine` на порту `6379`. В нём опять же 2 манифеста:

* [ ] Deployment описывает, как запустить под с Redis и как его проверять на готовность
* [ ] Service описывает, как обеспечить доступ к подам Redis в Kubernetes


```bash
kubectl apply -f k8s/redis.yaml
kubectl wait --for=condition=Ready pod -l app=redis --timeout=120s
```

Redis нужен Gateway worker для очереди отложенных операций.

Тут тот же скелет, что у Postgres, только проще — и в этом самое полезное для понимания:

* **Нет PVC.** Redis здесь используется как очередь задач для worker'а, данные не обязаны переживать перезапуск. Потеряли очередь — задание заново поставится. Поэтому хранения не нужно (в проде, для кэша, часто тоже живут без тома; том нужен, если Redis используется как хранилище).
* **Нет ConfigMap.** Образ redis из коробки работает с настройками по умолчанию — пей-пейнг и очередь работают и так.
* **Readiness-проба** — `redis-cli ping`: если ответит `PONG`, под готов. Тот же паттерн «специализированный healthcheck-инструмент», что и `pg_isready`.
* **Service** — снова `name: redis`, `ClusterIP`, порт 6379. Поэтому в worker'е адрес очереди — `redis://redis:6379`: схема `redis://` + DNS-имя Service + порт.

## 8. Развёртывание микросервисов через Helm

Вот несколько ключевых идей для понимания следующих команд:

### Идея 1: что делает `helm upgrade --install`

Эта составная команда — «установи, а если уже установлен — обнови»:

* если релиза `car-service` в кластере ещё нет — Helm делает `install` (просто ставит);
* если есть — делает `upgrade`: сравнивает старый набор манифестов с новым и аккуратно вносит изменения, не удаляя ничего лишнего (и не теряя данные, если бы они были).

Такой вариант удобен тем, что одну и ту же команду можно безбоязненно запускать хоть пять раз подряд: первый вызов ставит, остальные обновляют. В GitHub Actions это стандарт — там ты не знаешь заранее, первый это деплой или двадцатый. Чистый `helm install` при повторном запуске упал бы с ошибкой «release already exists».

### Идея 2: `--set` — как мы «заговариваем зубы» values.yaml

Каждый флаг `--set` переопределяет одно значение из `values.yaml`. Например:

<pre class="FuturisMarkdown-Pre"><div data-testid="codeblock" class="CodeBlock CodeBlock_overflow_visible CodeBlock_highlight"><div class="CodeBlock-StickyWrapper"><div class="CodeBlock-Header" data-testid="codeblock-header"><div class="CodeBlock-HeaderTitle" data-testid="codeblock-language">bash</div><div class="CodeBlock-HeaderActions"></div></div><div class="CodeBlock-Stopper"></div></div><div class="CodeBlock-Content" data-testid="codeblock-content"><pre class="CodeBlock-ContentPre" data-testid="codeblock-code"><code class="hljs language-bash">--set containerPort=8070
</code></pre></div></div></pre>

означает «возьми `containerPort` из values (там было 8080) и подставь 8070». Helm иерархия в пути разделяется точками: `image.repository=dockerlesa/car-service` — это «внутри блока image поле repository». Итого шаблон получит `dockerlesa/car-service:lab4` вместо дефолтного gateway-образа — тот самый универсальный чарт, о котором говорит задание.

### Идея 3: как устроен синтаксис `env[0].name=...`

<pre class="FuturisMarkdown-Pre"><div data-testid="codeblock" class="CodeBlock CodeBlock_overflow_visible CodeBlock_highlight"><div class="CodeBlock-StickyWrapper"><div class="CodeBlock-Header" data-testid="codeblock-header"><div class="CodeBlock-HeaderTitle" data-testid="codeblock-language">bash</div><div class="CodeBlock-HeaderActions"></div></div><div class="CodeBlock-Stopper"></div></div><div class="CodeBlock-Content" data-testid="codeblock-content"><pre class="CodeBlock-ContentPre" data-testid="codeblock-code"><code class="hljs language-bash">--set-string env[0].name=DB_HOST --set-string env[0].value=postgres
--set-string env[1].name=DB_PORT --set-string env[1].value=5432
</code></pre></div></div></pre>

`env` в values — список (`env: []`), а `[0]`, `[1]` — индексы его элементов. Две строки `--set-string` заполняют один элемент списка: первая — поле `name`, вторая — поле `value`. После рендеринга шаблоном `{{- with .Values.env }} ... toYaml` это превращается в знакомую по манифесту Postgres структуру:

<pre class="FuturisMarkdown-Pre"><div data-testid="codeblock" class="CodeBlock CodeBlock_overflow_visible CodeBlock_highlight"><div class="CodeBlock-StickyWrapper"><div class="CodeBlock-Header" data-testid="codeblock-header"><div class="CodeBlock-HeaderTitle" data-testid="codeblock-language">yaml</div><div class="CodeBlock-HeaderActions"></div></div><div class="CodeBlock-Stopper"></div></div><div class="CodeBlock-Content" data-testid="codeblock-content"><pre class="CodeBlock-ContentPre" data-testid="codeblock-code"><code class="hljs language-yaml">env:
  - name: DB_HOST
    value: postgres
  - name: DB_PORT
    value: "5432"
  - name: DB_NAME
    value: cars
  - name: DB_USER
    value: program
  - name: DB_PASSWORD
    value: test
</code></pre></div></div></pre>

Ровно то, что приложение читает при старте, чтобы подключиться к своей базе.


Сервисы установили следующим образом:

### Car Service

```bash
helm upgrade --install car-service helm/service \
  --set image.repository=dockerlesa/car-service \
  --set image.tag=lab4 \
  --set containerPort=8070 --set service.port=8070 \
  --set-string env[0].name=DB_HOST --set-string env[0].value=postgres \
  --set-string env[1].name=DB_PORT --set-string env[1].value=5432 \
  --set-string env[2].name=DB_NAME --set-string env[2].value=cars \
  --set-string env[3].name=DB_USER --set-string env[3].value=program \
  --set-string env[4].name=DB_PASSWORD --set-string env[4].value=test
```

### Rental Service

```bash
helm upgrade --install rental-service helm/service \
  --set image.repository=dockerlesa/rental-service \
  --set image.tag=lab4 \
  --set containerPort=8060 --set service.port=8060 \
  --set-string env[0].name=DB_HOST --set-string env[0].value=postgres \
  --set-string env[1].name=DB_PORT --set-string env[1].value=5432 \
  --set-string env[2].name=DB_NAME --set-string env[2].value=rentals \
  --set-string env[3].name=DB_USER --set-string env[3].value=program \
  --set-string env[4].name=DB_PASSWORD --set-string env[4].value=test
```

### Payment Service

```bash
helm upgrade --install payment-service helm/service \
  --set image.repository=dockerlesa/payment-service \
  --set image.tag=lab4 \
  --set containerPort=8050 --set service.port=8050 \
  --set-string env[0].name=DB_HOST --set-string env[0].value=postgres \
  --set-string env[1].name=DB_PORT --set-string env[1].value=5432 \
  --set-string env[2].name=DB_NAME --set-string env[2].value=payments \
  --set-string env[3].name=DB_USER --set-string env[3].value=program \
  --set-string env[4].name=DB_PASSWORD --set-string env[4].value=test
```

### Gateway Service

```bash
helm upgrade --install gateway-service helm/service \
  --set image.repository=dockerlesa/gateway-service \
  --set image.tag=lab4 \
  --set containerPort=8080 --set service.port=8080 \
  --set-string env[0].name=CAR_SERVICE_URL \
  --set-string env[0].value=http://car-service:8070 \
  --set-string env[1].name=RENTAL_SERVICE_URL \
  --set-string env[1].value=http://rental-service:8060 \
  --set-string env[2].name=PAYMENT_SERVICE_URL \
  --set-string env[2].value=http://payment-service:8050 \
  --set ingress.enabled=true \
  --set-string ingress.host=lab4.local \
  --set-string ingress.path=/
```

Здесь две новые вещи:

**1. Первая:** вместо DB\_\* он получает адреса соседей:

<pre class="FuturisMarkdown-Pre"><div data-testid="codeblock" class="CodeBlock CodeBlock_overflow_visible CodeBlock_highlight"><div class="CodeBlock-StickyWrapper"><div class="CodeBlock-Header" data-testid="codeblock-header"><div class="CodeBlock-HeaderTitle" data-testid="codeblock-language">bash</div><div class="CodeBlock-HeaderActions"></div></div><div class="CodeBlock-Stopper"></div></div><div class="CodeBlock-Content" data-testid="codeblock-content"><pre class="CodeBlock-ContentPre" data-testid="codeblock-code"><code class="hljs language-bash">--set-string env[0].value=http://car-service:8070
</code></pre></div></div></pre>

Это снова DNS-магия кластера: `car-service` — имя Service, которое создал Helm-релиз car-service (помнишь, `metadata.name: {{ .Release.Name }}`?). Gateway делает обычные HTTP-запросы на `http://car-service:8070`, и Kubernetes сам разруливает, на какой под это попадёт. В Docker Compose то же самое работало через имена контейнеров — в k8s механизм тот же по смыслу, только DNS внутрени кластера.

**2. Вторая:** у него единственного включён Ingress:

<pre class="FuturisMarkdown-Pre"><div data-testid="codeblock" class="CodeBlock CodeBlock_overflow_visible CodeBlock_highlight"><div class="CodeBlock-StickyWrapper"><div class="CodeBlock-Header" data-testid="codeblock-header"><div class="CodeBlock-HeaderTitle" data-testid="codeblock-language">bash</div><div class="CodeBlock-HeaderActions"></div></div><div class="CodeBlock-Stopper"></div></div><div class="CodeBlock-Content" data-testid="codeblock-content"><pre class="CodeBlock-ContentPre" data-testid="codeblock-code"><code class="hljs language-bash">--set ingress.enabled=true \
--set-string ingress.host=lab4.local \
--set-string ingress.path=/
</code></pre></div></div></pre>

Наличие этих строк — единственная причина, по которой для gateway отрендерится `ingress.yaml`. Остальные четыре релиза его не создадут. Весь трафик снаружи приходит на `lab4.local` и уходит в gateway, а дальше gateway уже сам раздаёт запросы соседям по их внутренним адресам. Так «снаружи торчит только Ingress» — прямо требование лабы.

### Worker

Worker использует тот же Gateway образ (это часть того же кода, просто запускается с другой командой), но запускает RQ worker:

```bash
helm upgrade --install worker helm/service \
  --set image.repository=dockerlesa/gateway-service \
  --set image.tag=lab4 \
  --set containerPort=8080 --set service.port=8080 \
  --set livenessProbe.enabled=false \
  --set readinessProbe.enabled=false \
  --set-string command[0]=rq \
  --set-string command[1]=worker \
  --set-string command[2]=--with-scheduler \
  --set-string command[3]=--url \
  --set-string command[4]=redis://redis:6379 \
  --set-string env[0].name=RENTAL_SERVICE_URL \
  --set-string env[0].value=http://rental-service:8060 \
  --set-string env[1].name=PAYMENT_SERVICE_URL \
  --set-string env[1].value=http://payment-service:8050
```



В YAML `command` — это список аргументов, который **полностью заменяет** команду по умолчанию из Dockerfile. В итоге контейнер запустится не как HTTP-сервер gateway, а так:

<pre class="FuturisMarkdown-Pre"><div data-testid="codeblock" class="CodeBlock CodeBlock_overflow_visible CodeBlock_highlight"><div class="CodeBlock-StickyWrapper"><div class="CodeBlock-Header" data-testid="codeblock-header"><div class="CodeBlock-HeaderTitle" data-testid="codeblock-language">text</div><div class="CodeBlock-HeaderActions"></div></div><div class="CodeBlock-Stopper"></div></div><div class="CodeBlock-Content" data-testid="codeblock-content"><pre class="CodeBlock-ContentPre" data-testid="codeblock-code"><code class="hljs language-text">rq worker --with-scheduler --url redis://redis:6379
</code></pre></div></div></pre>

Это запуск RQ-воркера (Redis Queue) — процесса, который слушает очередь в Redis и выполняет отложенные задачи (отсюда `redis://redis:6379` — протокол + DNS-имя Service Redis + порт). `--with-scheduler` включает планировщик для задач по расписанию. Worker получает в env адреса rental и payment, чтобы по ходу дела дёргать их API.

**И два отключения probes:**

<pre class="FuturisMarkdown-Pre"><div data-testid="codeblock" class="CodeBlock CodeBlock_overflow_visible CodeBlock_highlight"><div class="CodeBlock-StickyWrapper"><div class="CodeBlock-Header" data-testid="codeblock-header"><div class="CodeBlock-HeaderTitle" data-testid="codeblock-language">bash</div><div class="CodeBlock-HeaderActions"></div></div><div class="CodeBlock-Stopper"></div></div><div class="CodeBlock-Content" data-testid="codeblock-content"><pre class="CodeBlock-ContentPre" data-testid="codeblock-code"><code class="hljs language-bash">--set livenessProbe.enabled=false --set readinessProbe.enabled=false
</code></pre></div></div></pre>

Логика та же, что мы обсуждали: воркер — не веб-сервер, эндпоинта `/manage/health` он не поднимает. Без отключения liveness-проба стучалась бы на несуществующий порт, не получала ответ — и Kubernetes вечно перезапускал бы под по кругу (CrashLoopBackOff... точнее, с liveness — вечные рестарты). Отключаем — и под просто спокойно работает. Service при этом для worker'а бесполезен (к нему никто не ходит), но чарт универсальный, так что Service создаётся и просто никого не ждёт — не страшно.


При первоначальной установке переменные порта передавались через обычный `--set`, что создавало число вместо обязательной строки Kubernetes. Для исправления использовали `--set-string` для всех полей `env` и `command`. Отсюда правило, которое стоит запомнить: **числовые настройки портов — `--set`, всё, что попадает в env и command, — `--set-string`**.

Это классический сценарий отладки: сервисы падали с `CreateContainerConfigError` или деплой не применялся, причина находилась через `kubectl describe pod` (там API-сервер честно ругается на тип). Если столкнёшься с чем-то похожим, `kubectl describe pod <имя>` — первое, куда смотреть.

### Итоговая картина после всех пяти команд

<pre class="FuturisMarkdown-Pre"><div data-testid="codeblock" class="CodeBlock CodeBlock_overflow_visible CodeBlock_highlight"><div class="CodeBlock-StickyWrapper"><div class="CodeBlock-Header" data-testid="codeblock-header"><div class="CodeBlock-HeaderTitle" data-testid="codeblock-language">text</div><div class="CodeBlock-HeaderActions"></div></div><div class="CodeBlock-Stopper"></div></div><div class="CodeBlock-Content" data-testid="codeblock-content"><pre class="CodeBlock-ContentPre" data-testid="codeblock-code"><code class="hljs language-text">твоя машина → :8081 → ingress-nginx → gateway-service :8080
                                          ├── http://car-service:8070    → база cars
                                          ├── http://rental-service:8060 → база rentals
                                          ├── http://payment-service:8050→ база payments
                                          └── Redis :6379 ←── worker (rq worker)
</code></pre></div></div></pre>

Пять релизов одного чарта, три базы в одном Postgres, один Redis, один вход наружу.

## 9. Проверка состояния Kubernetes

```bash
kubectl get nodes
kubectl get pods,svc,ingress
kubectl wait --for=condition=Ready pod \
  -l 'app.kubernetes.io/name in (car-service,rental-service,payment-service,gateway-service,worker)' \
  --timeout=300s
```

Ожидаемый результат: нода `Ready`, Postgres, Redis, все приложения и worker имеют состояние `Running`/`Ready`, а Gateway опубликован Ingress с host `lab4.local`.

## 10. Проверка приложения через Ingress

```bash
curl -i -H 'Host: lab4.local' \
  http://127.0.0.1:8081/manage/health

curl -i -H 'Host: lab4.local' \
  'http://127.0.0.1:8081/api/v1/cars?page=1&size=10&showAll=false'
```

При успешной проверке:

- `/manage/health` возвращает HTTP `200` и `{"status":"ok"}`;
- `/api/v1/cars` возвращает HTTP `200` и список машин из базы `cars`.

## 11. Запуск отказоустойчивого теста ЛР4

Для Newman открыт port-forward Gateway:

```bash
kubectl port-forward service/gateway-service 8080:8080
```

В другом терминале тестовый скрипт сделали исполняемым и запустили:

```bash
cd /media/olesya/Learn/MAGA/сем_1/rsoi/lab_04/my_git_lab4
chmod +x scripts/test-script.sh
./scripts/test-script.sh v3 payment-service default
```

Скрипт выполняет последовательность:

1. запускает обычную коллекцию `success`;
2. масштабирует `payment-service` до `0` реплик;
3. запускает группу `step1` и проверяет ответ `503` при недоступном сервисе;
4. масштабирует сервис до `1` реплики;
5. запускает `step2` и проверяет восстановление бронирования;
6. повторно уменьшает реплики до `0` для сценария отмены;
7. увеличивает реплики до `1` и проверяет возврат состояния оплаты.

Полный локальный сценарий завершился успешно за 1 минуту 12 секунд: все Newman assertions прошли.

## 12. Текущее состояние

### Про ноды и поды:

Тут важно разделить два уровня: нода — это «компьютер» (у тебя это Docker-контейнер, внутри которого живёт весь кластер), а поды — это запущенные в нём программы. На одной ноде спокойно могут крутиться десятки подов.

#### Сколько у тебя подов

Посчитаем по всему, что мы развернули:

| Что                             | Deployment                   | Подов |
| ---------------------------------- | ---------------------------- | ---------- |
| ingress-nginx (Ingress Controller) | `ingress-nginx-controller` | 1          |
| Postgres                           | `postgres`                 | 1          |
| Redis                              | `redis`                    | 1          |
| Car Service                        | `car-service`              | 1          |
| Rental Service                     | `rental-service`           | 1          |
| Payment Service                    | `payment-service`          | 1          |
| Gateway Service                    | `gateway-service`          | 1          |
| Worker                             | `worker`                   | 1          |

Каждый Deployment у тебя создан с `replicaCount: 1`, то есть один Deployment = один под. Плюс ingress-nginx из манифеста. Итого **8 подов на одной ноде**.

#### Как посмотреть самому

<pre class="FuturisMarkdown-Pre"><div data-testid="codeblock" class="CodeBlock CodeBlock_overflow_visible CodeBlock_highlight"><div class="CodeBlock-StickyWrapper"><div class="CodeBlock-Header" data-testid="codeblock-header"><div class="CodeBlock-HeaderTitle" data-testid="codeblock-language">bash</div><div class="CodeBlock-HeaderActions"></div></div><div class="CodeBlock-Stopper"></div></div><div class="CodeBlock-Content" data-testid="codeblock-content"><pre class="CodeBlock-ContentPre" data-testid="codeblock-code"><code class="hljs language-bash">kubectl get pods -o wide
</code></pre></div></div></pre>

Ключ к пониманию — колонка `NODE` в выводе: у всех подов она покажет одно и то же имя (`lab4-control-plane`) — это и есть твоя единственная нода. А `kubectl get nodes` покажет одну строку.

#### Почему поды не «одна штука на кластер»

Под — это минимальная единица запуска, не машина. Аналогия: нода — это здание, под — квартира. В одном здании может быть сколько угодно квартир.

Собственно, именно на этом строится вся Kubernetes-логика:

* **Масштабирование:** если сделать `kubectl scale deployment payment-service --replicas=3`, подов станет три — на той же самой одной ноде (или раскидаются по нескольким, если нод больше — в managed-кластере с 2–3 нодами из README планировщик сам разложит их по разным машинам, и это как раз про отказоустойчивость из шага 11).
* **Перезапуск:** когда test-script убивает payment-service (`--replicas=0`) и возвращает его (`--replicas=1`), под создаётся и удаляется, а нода как была, так и остаётся.

Кстати, именно поэтому Managed-кластер с 2–3 нодами — следующий этап лабы: сейчас поды сидят все на одном «здании», и падение ноды роняет всё сразу. С несколькими нодами Kubernetes раскидает копии сервисов по разным — и это уже настоящая отказоустойчивость.



### После выполнения всех шагов готово:

- локальный Kubernetes-кластер `lab4`;
- ingress-nginx;
- Postgres с отдельными логическими базами;
- Redis;
- один универсальный Helm chart;
- четыре приложения и worker;
- Ingress для Gateway;
- локальный сценарий отказоустойчивости ЛР4.

Этого достаточно для локальной проверки Kubernetes и тестов. Следующий этап для полного выполнения задания: managed-кластер, внешний доступ через Ingress и обновление GitHub Actions для сборки образов и Helm-деплоя.
