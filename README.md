# 🧑‍💼 HRMS - Dockerized CodeIgniter Application (DevOps Project)

This project is a **containerized HRMS (Human Resource Management System)** built using **PHP (CodeIgniter)**, **MySQL**, and **phpMyAdmin** — deployed using **Docker Compose**.

It demonstrates real-world DevOps practices such as:
- Environment automation with Docker
- Multi-container networking (web + db + phpMyAdmin)
- Environment configuration via `.env`
- Containerized PHP web server setup (Apache + PHP extensions)
- Persistent storage volumes for MySQL and sessions

---

## 🏗️ Architecture

```plaintext
[ PHP-Apache (CodeIgniter) ]  <-->  [ MySQL ]  <-->  [ phpMyAdmin UI ]
Frontend: CodeIgniter (PHP)

Backend: MySQL (5.7)

Management UI: phpMyAdmin

Orchestration: Docker Compose

🚀 Deployment Steps
bash
Copy code
# 1. Clone this repo
git clone https://github.com/<your-username>/hrms-dockerized.git
cd hrms-dockerized

# 2. Build and run the containers
docker compose up -d --build

# 3. Access the app
# HRMS Application
http://localhost:8080
# phpMyAdmin
http://localhost:8081
#   - Server: db
#   - Username: hrmsuser
#   - Password: hrmspass
🧩 Tech Stack
Component	Version	Description
PHP	7.4	Application runtime
Apache	2.4	Web server
MySQL	5.7	Relational database
phpMyAdmin	latest	DB admin console
Docker	24.x+	Container runtime

🧠 Skills Demonstrated
Containerization of legacy PHP app

Docker Compose orchestration

Network linking and environment management

Apache + PHP configuration in container

MySQL persistent volume mapping

CI/CD-ready folder structure

Open-source license compliance
