# Setup

### 1. Clone the project.
```bash
git clone git@github.com:mennohie/wdm-project-group-9.git
```

### 2. Open the project.
```bash
cd wdm-project-group-9
```

### 3. Build and Run with Docker Compose.
Assuming you have Docker installed.
```bash
docker-compose up --build
```
You should now also be able to see the project inside Docker Desktop.

# RabbitMQ

* After launching the project with Docker Compose, you can open the RabbitMQ management UI through `http://localhost:15672/`
* You will be asked for credentials, which by default are: Username: `guest`, Password: `guest`.

# Automated Testing

### 1. Install all dependencies.
```bash
pip install -r requirements.txt
```

### 2. Unit Tests.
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

# Manual Testing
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

### Deleting a database inside Docker Desktop

![image](https://github.com/mennohie/wdm-project-group-9/assets/83027725/186206f0-09ed-4f0d-a227-38330102764f)
