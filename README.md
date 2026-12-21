# Dynamic Node.js Application on AWS EC2

## Project Overview

This project demonstrates the deployment of a Dynamic Node.js Application on an AWS EC2 instance.

The application is hosted on an Amazon Linux EC2 instance and accessed through the public IP address using port 3000.

PM2 is used as a process manager to run the Node.js application in the background.

## Technologies Used

- AWS EC2
- Amazon Linux
- Node.js
- NPM
- Git & GitHub
- PM2
- Linux Commands

## AWS EC2 Configuration

- **Instance Name:** nodejs-app
- **Operating System:** Amazon Linux
- **Application Port:** 3000
- **Application File:** app.js

## Security Group Configuration

Configured an inbound security group rule to allow application traffic.

| Type | Port | Protocol |
|---|---:|---|
| Custom TCP | 3000 | TCP |
| SSH | 22 | TCP |

## Installation and Deployment Steps

### 1. Update System Packages

```bash
sudo yum update -y
```

### 2. Install Git and Node.js

```bash
sudo yum install git nodejs -y
```

### 3. Clone GitHub Repository

```bash
sudo git clone https://github.com/Rohit-jadhav-1208/nodejs.app-project
```

### 4. Navigate to Project Directory

```bash
cd nodejs.app-project
```

### 5. Install NPM Packages

```bash
sudo npm install
```

### 6. Run Node.js Application

```bash
node app.js
```

### 7. Access Application

Open the following URL in your browser:

```text
http://YOUR_PUBLIC_IP:3000
```

## Running Application in Background Using PM2

### 1. Install PM2 Globally

```bash
sudo npm install -g pm2
```

### 2. Start Application Using PM2

```bash
sudo pm2 start app.js
```

### 3. Check Application Status

```bash
sudo pm2 status
```

PM2 helps keep the Node.js application running in the background.

## Project Output Screenshots

### 1. Node.js Application Running in Browser

<img width="956" height="539" alt="Screenshot 2026-12-21 094950" src="https://github.com/user-attachments/assets/6ba57174-2b1e-4fd2-bfb6-134801cce533" />


### 2. PM2 Background Process Output

<img width="959" height="540" alt="Screenshot 2026-12-21 095624" src="https://github.com/user-attachments/assets/8e08f814-1599-4824-af3d-f763e70a54b2" />


## Conclusion

Successfully deployed a Dynamic Node.js Application on AWS EC2.

Configured the required security group, installed Node.js and NPM, deployed the application, and used PM2 to manage the application as a background process.

**Project Status: Successfully Deployed**
