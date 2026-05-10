# Auto Deploy Website to EC2 using GitHub Actions + Docker

Automated CI/CD pipeline that deploys a Dockerized website to AWS EC2 on every GitHub push — zero manual deployment!

## 🚀 Pipeline Flow

GitHub Push → GitHub Actions → Docker Build → Docker Hub Push → EC2 Auto Update → Website Live

## 🛠️ Tech Stack

| Technology | Usage |
|---|---|
| Git & GitHub | Version control & remote repository |
| Docker | Containerize the application |
| Docker Hub | Store & manage Docker images |
| GitHub Actions | Automate CI/CD pipeline |
| AWS EC2 | Linux server to host the website |
| GitHub Secrets | Store credentials securely |

## 📁 Project Structure

my-website/
├── index.html
├── Dockerfile
└── .github/
    └── workflows/
        └── deploy.yml

## ⚙️ How It Works

1. Code push karo main branch pe
2. GitHub Actions automatically trigger hoti hai
3. Docker image build hoti hai
4. Image Docker Hub pe push hoti hai
5. GitHub Actions SSH karta hai EC2 pe
6. EC2 new image pull karta hai aur container restart karta hai
7. Website live! 🌐

## 🔐 GitHub Secrets Required

| Secret | Description |
|---|---|
| DOCKER_USERNAME | Docker Hub username |
| DOCKER_PASSWORD | Docker Hub Access Token |
| EC2_HOST | EC2 Public IP address |
| EC2_SSH_KEY | Private key (.pem file content) |

## 📋 Setup Steps

### 1. Clone the repo
git clone https://github.com/Mitesh307/my-website.git
cd my-website

### 2. EC2 Setup
ssh -i your-key.pem ubuntu@<EC2-IP>
sudo apt update
sudo apt install docker.io -y
sudo usermod -aG docker ubuntu

### 3. Add GitHub Secrets
Go to: Repo → Settings → Secrets → Actions → New secret
Add all 4 secrets mentioned above.

### 4. Deploy
git add .
git commit -m "your message"
git push origin main

That's it — pipeline will handle the rest! 🚀

## 📄 Dockerfile

FROM nginx:alpine
COPY . /usr/share/nginx/html
EXPOSE 80

## 👨‍💻 Author

Mitesh Baikar
LinkedIn: https://linkedin.com/in/mitesh-baikar-3004a22a0
GitHub: https://github.com/Mitesh307
Portfolio: https://miteshbaikar-portfolio.netlify.app/
