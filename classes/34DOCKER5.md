# CDE Bootcamp 3.0: Docker Networking, Container-to-Container ETL & Docker Compose Orchestration

> *"Two containers running on your laptop are like two people in a long-distance marriage—completely isolated inside their own rooms, each thinking `localhost` refers only to itself. A Docker Bridge Network puts them in the same shared house so they can talk directly by container or service name, and Docker Compose acts as the automated manager that spins up, orders, monitors, and tears down your entire multi-container stack with a single command."*
>
> — **Ayodeji Ajayi ("ID")**

**Duration:** ~137 Minutes

**Lead Instructor:** Ayodeji Ajayi ("ID") (with Teaching Assistants Leo, Chi, and Chaz)

**Curriculum Module:** Containerization & Orchestration — Dockerfiles as Image Recipes, Container Isolation & `localhost` Traps, Docker Bridge Networking (`docker network create`), Container-to-Container ETL Pipelines (Python + PostgreSQL), YAML Syntax Fundamentals, and Multi-Container Orchestration with Docker Compose (`docker-compose.yml`)

## Executive Overview & Class Atmosphere

Building on prior sessions covering Docker images, port forwarding (`-p`), and persistent volumes (`-v`), this fast-paced, no-nonsense masterclass bridged the gap between running a single container locally and **orchestrating multi-container production pipelines**.

Ayodeji opened with a quick warm-up review reinforcing that a **Dockerfile is like a baking recipe** (a step-by-step set of instructions starting from a base image like `python:3.10-slim` or `ubuntu` to build layered images) and clarifying that official base images (like `postgres` or `mysql`) are never "empty"—they come pre-packaged with OS binaries and startup entrypoints.

The session then tackled a classic real-world data engineering problem: **How does an ETL Python script running inside Container A talk to a PostgreSQL database running inside Container B?** Ayodeji demonstrated live why `localhost` fails across isolated containers, how **Docker Bridge Networks** resolve container names dynamically, why managing multi-container dependencies via raw Bash scripts becomes unmanageable, and how **Docker Compose** automates the entire stack declaratively using YAML.

## Part 1: Warm-Up Recap — Dockerfiles, Base Images & Ports vs. Volumes

Before diving into networking, the class reviewed three foundational Docker concepts:

1. **Dockerfile as a "Recipe":**

   * A `Dockerfile` is a declarative configuration file containing sequential build instructions (`FROM`, `WORKDIR`, `COPY`, `RUN pip install`, `ENTRYPOINT` / `CMD`) that assemble a Docker image in layers.

2. **Base Images Are Never "Empty":**

   * Pulling an official image from Docker Hub (e.g., `postgres` or `python:3.10`) gives you a pre-configured filesystem and runtime environment—you do not build an OS from scratch.

3. **Ports (`-p`) vs. Volumes (`-v`) — Never Confuse Them!**

   * **Ports (`-p 5435:5432`):** Used strictly for **network communication**—forwarding traffic from a port on your host laptop (`5435`) into the listening application port inside the container (`5432`).

   * **Volumes (`-v /local/path:/container/path`):** Used strictly for **persistent storage**—mapping a folder on your host machine to a directory inside the container so PostgreSQL database records survive after the container stops or is deleted.

## Part 2: Container Isolation & Docker Bridge Networking

### 1. The `localhost` Isolation Trap

Every Docker container is an isolated sandbox with its own filesystem, process tree, and **its own internal `localhost` (`127.0.0.1`)**.

```
+-----------------------------------------------------------------------------------------+
|                   THE CONTAINER `localhost` ISOLATION TRAP                            |
|                                                                                         |
|  [ Container A: ETL Python Script ]              [ Container B: PostgreSQL Database ]   |
|  - Internal localhost = Container A ONLY         - Internal localhost = Container B ONLY|
|  - Tries to connect to `localhost:5432`  ──❌──► - Listening on port 5432               |
|  - Error: "Connection refused" (No Postgres      - Unreachable without a shared         |
|    is running inside Container A!)                 Docker Network!                      |
+-----------------------------------------------------------------------------------------+

```

* When your Python ETL script ran directly on your laptop, `localhost:5435` worked because your laptop forwarded port `5435` into the Postgres container.

* However, in production, **your Python ETL script also runs inside its own Docker container**. If that container tries to connect to `localhost:5432`, it looks *inside itself*, finds no database, and crashes.

### 2. How Docker Networking Solves Isolation (The Shared Room Analogy)

Creating a custom **Docker Bridge Network** (`docker network create cde_network`) places both containers into a shared virtual network room:

```
+-----------------------------------------------------------------------------------------+
|                   DOCKER BRIDGE NETWORK (`cde_network`)                                 |
|                                                                                         |
|  [ Container A: `etl_container` ]                [ Container B: `postgres_cont` ]       |
|  - Connects using Host: `postgres_cont`  ──────► - Internal DNS resolves `postgres_cont`|
|  - Target Port: `5432`                           - Accepts connection on Port `5432`!   |
|  (No host `-p` port mapping needed for container-to-container traffic!)                 |
+-----------------------------------------------------------------------------------------+

```

* **Built-In Container DNS Resolution:** Once both containers attach to the same user-defined bridge network (`--network cde_network`), Docker's internal DNS automatically resolves container names (e.g., `postgres_cont`) to their internal container IP addresses.

* **The Front Door Analogy (Ports):** Think of the container name (`postgres_cont`) as the **person/house** you are looking for, and the port (`5432`) as the **VIP front door / receptionist** where PostgreSQL is actively listening for connections.

* **No Host `-p` Flag Needed:** Containers on the same Docker network communicate directly over internal container ports (`5432`), even if port `5432` is not exposed to your laptop's host network!

> 🔗 **Official Docker Docs:** [Docker Bridge Networking Overview](https://docs.docker.com/network/drivers/bridge/)

## Part 3: Why We Need Docker Compose (Bash Scripts vs. Orchestration)

Running two containers manually requires executing a chain of fragile CLI commands in exact order:
1. Create a Docker network (`docker network create ...`).
2. Start the PostgreSQL container (`docker run -d --name postgres_cont --network ... -e ... -v ... postgres`).
3. Wait until PostgreSQL finishes initializing its database tables.
4. Start the Python ETL container (`docker run --name etl_cont --network ... -e ... etl_image`).
5. Manually clean up exited containers (`docker rm -f ...`) before re-running.

To prove what happens under the hood, Ayodeji even generated and ran a custom Bash script (`manage_docker.sh`) simulating `up`, `monitor`, and `clean_up` functions—demonstrating that **Docker Compose is essentially an automated, declarative container manager** that executes all those `docker network`, `docker volume`, `docker run`, and cleanup steps behind the scenes from a single YAML file.

## Part 4: YAML Syntax Fundamentals (Dictionaries & Lists)

Docker Compose configurations are written in **YAML (`.yml` / `.yaml`)**, which represents the exact same key-value data structures as **JSON** or **Python Dictionaries**, using indentation (spaces, never tabs!) instead of curly braces:

```
# YAML Representation                        # Equivalent JSON / Python Dictionary
services:                                    # {
  postgres_db:                               #   "services": {
    image: postgres:15                       #     "postgres_db": {
    container_name: postgres_cont            #       "image": "postgres:15",
    ports:                                   #       "container_name": "postgres_cont",
      - "5434:5432"                          #       "ports": ["5434:5432"],
    environment:                             #       "environment": [
      - POSTGRES_USER=postgres               #         "POSTGRES_USER=postgres"
                                             #       ]
                                             #     }
                                             #   }
                                             # }

```

* **Key-Value Pairs (`key: value`):** Must have a space after the colon `:`.

* **Nested Dictionaries:** Indented by **2 spaces** under the parent key.

* **Lists / Arrays (`- item`):** Denoted by a hyphen followed by a space (`- "5434:5432"`).

## Part 5: Inside `docker-compose.yml` — Services, Networks & Dependencies

When you run `docker compose up`, Docker Compose automatically:
1. Creates a dedicated default **Bridge Network** for your project.
2. Creates any named **Volumes** declared under the top-level `volumes:` key.
3. Launches every container defined under `services:` attached to that shared network.
4. Registers **both the Service Name** (e.g., `postgres_db`) **and the Container Name** (`postgres_cont`) in internal DNS so sibling containers can connect using either name!

### Key Docker Compose Directives Covered:

* **`services:`** Top-level block listing each containerized application (`postgres_db`, `etl_pipeline`).

* **`image:` / `build: .`** Pulls a pre-built image from Docker Hub or builds a local `Dockerfile` from the current directory (`.`).

* **`environment:`** Injects environment variables (`POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_HOST=postgres_db`, `CSV_URL`) cleanly without messy `-e` CLI flags.

* **`volumes:`** Mounts persistent volumes (`postgres_data:/var/lib/postgresql/data`) to preserve database state across restarts.

* **`depends_on:`** Controls startup ordering (e.g., `etl_pipeline` depends on `postgres_db`, ensuring the database container starts first).

* **`healthcheck:`** Actively polls the container (using `interval`, `timeout`, and `retries`) to verify that the database engine inside is genuinely ready to accept SQL connections before dependent containers start.

> 🔗 **Official Docker Docs:** [Docker Compose File Reference](https://docs.docker.com/compose/compose-file/)
>
> 🔗 **Official Postgres Image Docs:** [Docker Hub Official PostgreSQL Image](https://hub.docker.com/_/postgres)

## Part 6: Comprehensive Student Q&A Index

| Student | Core Question | Ayodeji's Technical Clarification | 
| ----- | ----- | ----- | 
| **Chris** | *If two containers are connected via a Docker network and one crashes, does it crash the other container?* | **No.** Containers remain completely isolated processes. A Docker network simply provides a virtual communication pathway between them—if one crashes, the other continues running independently. | 
| **Josephine Adah** | *Do Python and PostgreSQL each have their own ports that meet at a third shared port in the middle?* | **No.** Only server applications (like PostgreSQL listening on `5432`) open a listening port. Your Python script is a client—it dials out to PostgreSQL's hostname and port (`postgres_cont:5432`) just like dialing a phone number (`911`). | 
| **Student** | *When we say `localhost` inside a container, does it refer to my laptop?* | **No.** Inside a container, `localhost` refers strictly to **that individual container's own isolated environment**, not your host laptop. | 
| **Student** | *Why can't we just put both Python and PostgreSQL inside one single container so we don't need networking?* | Combining multiple services into one container violates the core microservice principle of Docker—it creates a bloated container where a single failure or dependency conflict takes down both your database and your ETL application. | 
| **Student** | *How does port mapping (`-p 5434:5432`) differ from volume mapping (`-v`)?* | **Ports (`-p`)** handle **network traffic routing** between host and container. **Volumes (`-v`)** handle **file storage persistence** on disk so database data isn't wiped when containers stop. | 
| **Blessed Ebosele** | *With `docker-compose.yml`, do we no longer need manual `docker network` and `docker run` commands?* | **Correct!** Docker Compose automatically creates the shared network, configures volumes, injects environment variables, and launches all containers with a single `docker compose up` command. | 
| **Judith Ani** | *What does `version: '3'` at the top of older `docker-compose.yml` files mean?* | It specified the Compose file schema version for legacy Docker Engine APIs. In modern Docker Compose (`v2+`), the top-level `version` field is obsolete and can be safely omitted. | 
| **Judith Ani & Qudus** | *Why did we set `POSTGRES_HOST=postgres_db` instead of `localhost` inside `docker-compose.yml`?* | Because `etl_pipeline` and `postgres_db` run in separate containers on a shared Docker network. Setting `POSTGRES_HOST=postgres_db` tells the Python script to resolve the database container by its Compose service name over the internal Docker network. | 
| **Chris** | *Is there a hard limit to the number of containers Docker Compose can manage?* | *(Assigned as student research homework for Monday's session—bounded practically by host machine CPU, RAM, and network subnet IP limits).* | 

## Part 7: Hands-On Labs & Live Demos — Step-by-Step Execution Guide

This section provides complete, reproducible guides for both demonstrations executed during the class: first building the multi-container ETL pipeline manually using **Docker Bridge Networks**, and then automating the entire stack using **Docker Compose**.

### Demo 1: Container-to-Container ETL Pipeline via Manual Docker Networking

#### Objective:

Create a custom Docker Bridge Network (`cde_network`), launch a PostgreSQL database container attached to that network, build a Python ETL image (`etl_image`) that extracts a CSV from a URL, transforms column names to lowercase, and loads the records into the PostgreSQL container over the shared network.

#### Step 1: Prepare the ETL Project Files

Create a directory `docker-etl-demo` with the following files:

```
mkdir docker-etl-demo
cd docker-etl-demo

```

1. **`requirements.txt`:**

   ```
   pandas
   sqlalchemy
   psycopg2-binary
   requests
   
   ```

2. **`etl_pipeline.py`:**

   ```
   import os
   import pandas as pd
   from sqlalchemy import create_engine
   
   # Read environment variables injected into the container
   csv_url = os.getenv("CSV_URL")
   pg_user = os.getenv("POSTGRES_USER")
   pg_pass = os.getenv("POSTGRES_PASSWORD")
   pg_host = os.getenv("POSTGRES_HOST")
   pg_port = os.getenv("POSTGRES_PORT", "5432")
   pg_db = os.getenv("POSTGRES_DB")
   
   print(f"1. Extracting CSV data from {csv_url}...")
   df = pd.read_csv(csv_url)
   
   print("2. Transforming data (normalizing column names to lowercase)...")
   df.columns = [col.lower().strip() for col in df.columns]
   
   print(f"3. Connecting to PostgreSQL at {pg_host}:{pg_port}/{pg_db}...")
   engine = create_engine(f"postgresql://{pg_user}:{pg_pass}@{pg_host}:{pg_port}/{pg_db}")
   
   print("4. Loading data into data warehouse table 'trips_data'...")
   df.to_sql("trips_data", engine, if_exists="replace", index=False)
   print("✅ Done loading into the data warehouse!")
   
   ```

3. **`Dockerfile`:**

   ```
   FROM python:3.10-slim
   
   WORKDIR /app
   
   COPY requirements.txt .
   RUN pip install --no-cache-dir -r requirements.txt
   
   COPY etl_pipeline.py .
   
   ENTRYPOINT ["python", "etl_pipeline.py"]
   
   ```

#### Step 2: Build the Python ETL Docker Image

```
docker build -t etl_image .
docker image ls | grep etl_image

```

#### Step 3: Create the Shared Docker Bridge Network

```
docker network create cde_network
docker network ls | grep cde_network

```

#### Step 4: Launch the PostgreSQL Container on `cde_network`

```
docker run -d \
  --name postgres_cont \
  --network cde_network \
  -e POSTGRES_USER=postgres \
  -e POSTGRES_PASSWORD=postgres \
  -e POSTGRES_DB=cde_warehouse \
  -v postgres_data:/var/lib/postgresql/data \
  postgres:15

```

*(Wait 5 seconds for PostgreSQL to initialize. Verify with `docker ps`).*

#### Step 5: Run the Python ETL Container on `cde_network`

Notice that `POSTGRES_HOST` is set to **`postgres_cont`** (the container name on `cde_network`), **not** `localhost`:

```
docker run --rm \
  --name etl_cont \
  --network cde_network \
  -e CSV_URL="https://raw.githubusercontent.com/mwaskom/seaborn-data/master/tips.csv" \
  -e POSTGRES_USER=postgres \
  -e POSTGRES_PASSWORD=postgres \
  -e POSTGRES_HOST=postgres_cont \
  -e POSTGRES_PORT=5432 \
  -e POSTGRES_DB=cde_warehouse \
  etl_image

```

* **Expected Output:**
  `1. Extracting CSV data...`
  `2. Transforming data...`
  `3. Connecting to PostgreSQL at postgres_cont:5432/cde_warehouse...`
  `4. Loading data into data warehouse table 'trips_data'...`
  `✅ Done loading into the data warehouse!`

#### Step 6: Clean Up Manual Containers & Network

```
docker rm -f postgres_cont
docker network rm cde_network

```

### Demo 2: Orchestrating the Entire Stack with Docker Compose (`docker-compose.yml`)

#### Objective:

Replace all manual `docker network`, `docker volume`, and `docker run` commands with a single declarative **`docker-compose.yml`** file featuring service dependencies (`depends_on`) and database readiness checks (`healthcheck`).

#### Step 1: Create `docker-compose.yml`

Inside your `docker-etl-demo` directory, create `docker-compose.yml`:

```
services:
  postgres_db:
    image: postgres:15
    container_name: postgres_cont
    ports:
      - "5434:5432"
    environment:
      - POSTGRES_USER=postgres
      - POSTGRES_PASSWORD=postgres
      - POSTGRES_DB=cde_warehouse
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres -d cde_warehouse"]
      interval: 5s
      timeout: 5s
      retries: 5

  etl_pipeline:
    build: .
    image: etl_image
    container_name: etl_cont
    depends_on:
      postgres_db:
        condition: service_healthy
    environment:
      - CSV_URL=https://raw.githubusercontent.com/mwaskom/seaborn-data/master/tips.csv
      - POSTGRES_USER=postgres
      - POSTGRES_PASSWORD=postgres
      - POSTGRES_HOST=postgres_db
      - POSTGRES_PORT=5432
      - POSTGRES_DB=cde_warehouse

volumes:
  postgres_data:

```

#### Step 2: Spin Up the Entire Stack with One Command

```
docker compose up --build

```

* **What Happens Automatically:**

  1. Docker Compose creates a default bridge network (`docker-etl-demo_default`).

  2. Starts `postgres_db` and runs the `pg_isready` health check every 5 seconds until the database is ready.

  3. Builds and starts `etl_pipeline`, which resolves `POSTGRES_HOST=postgres_db` across the internal network, ingests the CSV, loads `trips_data`, and exits cleanly with code `0`!

#### Step 3: Verify Loaded Data Inside PostgreSQL

Open a second terminal and query the database container directly via `psql`:

```
docker exec -it postgres_cont psql -U postgres -d cde_warehouse -c "SELECT COUNT(*) FROM trips_data;"

```

* **Expected Output:** Returns `244` rows loaded cleanly into `trips_data`!

#### Step 4: Tear Down the Entire Stack Cleanly

```
docker compose down -v

```

*(Stops and removes all containers, the internal bridge network, and the test volume in one command).*