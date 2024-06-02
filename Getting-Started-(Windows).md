# Setup

1. Clone Project
2. Open Project
3. Install Dependencies
4. Copy .env.example as .env and pick the amount of shards
5. Run `python generate_compose.py`
6. Build & Run Project (Docker Compose)

```bash
git clone git@github.com:mennohie/wdm-project-group-9.git
```

```bash
cd wdm-project-group-9
```

```bash
pip install -r requirements.txt
```

```bash
cp .env.example .env

# Change amount of shards
vi .env
```

```bash
python generate_compose.py
```

```bash
docker-compose -f docker-compose.yml -f consumer-compose.yml up --build
```


# RabbitMQ

* After launching the project with Docker Compose, you can open the RabbitMQ management UI through `http://localhost:15672/`
* You will be asked for credentials, which by default are: Username: `guest`, Password: `guest`.

# Unit Tests
```bash
cd test
```

Run all unit tests:
```bash
python -m unittest test_microservices.py
```

Or run them individually:
```bash
python -m unittest test_microservices.TestMicroservices.test_stock
```

```bash
python -m unittest test_microservices.TestMicroservices.test_payment
```

```bash
python -m unittest test_microservices.TestMicroservices.test_order
```


# Benchmark

1. Clone benchmark project
2. Open the project.
3. Install all dependencies.
4. Run the main project.

```bash
git clone https://github.com/delftdata/wdm-project-benchmark.git
```

```bash
cd wdm-project-benchmark
```

```bash
pip install -r requirements.txt
```

```bash
docker-compose up --build
```

To run the consistency-test:

```bash
cd consistency-test      
```

```bash
python run_consistency_test.py 
```

To run the stress-test:

```bash
cd stress-test      
```

```bash
python init_orders.py 
```

```bash
locust -f locustfile.py --host="localhost" 
```

Go to `http://localhost:8089/` to use the Locust.io UI.


# Postman Testing
In the project itself, under the test directory, you can find the file `postman.json`. \
Import this file as a collection inside Postman. \
Example workflow:
1. Create a new user by sending the `Create User` request.
2. Copy the returned `user_id`.
3. Find the user by sending the `Find User` request with the `user_id` from the previous step.
4. The response should tell you how much credit you have.
5. Add more credit by sending the `Add Funds` request.
5. The response should tell you how much credit you have.


# Redis

How to delete the content of a Redis database inside Docker Desktop:

![image](https://github.com/mennohie/wdm-project-group-9/assets/83027725/186206f0-09ed-4f0d-a227-38330102764f)
