# Launch Your First EC2 Instance — AWS Hands-On Lab

**Navaneeth Nandan** · Student Developer · Web Development & AWS Cloud Learner
[LinkedIn](https://www.linkedin.com/in/navaneeth2709/) · [GitHub](https://github.com/Navaneeth-2709)

> Building in public, one small step at a time. 🚀

A beginner-friendly, hands-on lab that takes you from an empty AWS Console to a live Linux terminal — and safely back again.

**Setup used in this lab:** Amazon Linux 2023 · t3.micro · Mumbai region (`ap-south-1`)

## Lab flow

**Build (Steps 1–9) → Connect (Steps 10–11) → Clean up (Step 12)**

## Steps

### 1. Open EC2
In the AWS Console, search for **EC2** and open it. Check your region first — this lab uses **Mumbai (ap-south-1)**. Click **Launch instance**.

> EC2 gives you virtual servers in the cloud, without buying or maintaining physical hardware.

### 2. Understand the launch form
One form collects everything: name, operating system, size, key pair, network, and storage. Nothing is created or billed until you click **Launch instance** at the end.

### 3. Name your server
Give the instance a clear name, for example `navaneeth-ec2-lab`. A good name makes it easy to find later in the Instances list.

### 4. Choose the operating system (AMI)
Select **Amazon Linux 2023** (marked Free tier eligible).

> AMI = Amazon Machine Image, the template your server starts from.

### 5. Choose the instance type
Select **t3.micro** — 2 vCPU and 1 GiB memory. Small, cheap, and perfect for learning. Start small; you can resize later.

### 6. Create a key pair
Click **Create new key pair**, keep **RSA** and **.pem**, and create it. The `.pem` file downloads only once — keep it safe, it is your server key. Never share it or commit it to GitHub.

### 7. Network and security group
Keep the default network settings and allow **SSH** so you can log in. For safety, set the SSH source to **My IP** instead of Anywhere (`0.0.0.0/0`).

### 8. Set the storage
Set the root volume to **10 GiB, gp3**. This disk holds your OS and files, and you can increase it later if needed.

### 9. Launch and verify
Click **Launch instance**, wait about a minute, and confirm the instance state is **Running** and status checks pass before connecting.

### 10. Connect from the browser
Select the instance, click **Connect**, choose **EC2 Instance Connect**, keep the user as `ec2-user`, and click **Connect**. The terminal opens inside your browser — no extra software needed.

### 11. Explore Linux
You are now inside Amazon Linux 2023. Try:

```bash
whoami
pwd
sudo dnf update -y
```

### 12. Clean up
When you finish practicing, open **Instance state**:
- **Stop** — pauses the server, keeps the disk, you can start it again.
- **Terminate** — deletes the instance fully.

> A running server keeps costing money. Always clean up after practice.

---

## EC2 Interview Questions

**Q1. What is Amazon EC2?**
A virtual server in the AWS cloud. You choose the OS, size, and storage, and pay while it runs. In production, companies host websites and backend APIs on EC2 and add servers as traffic grows.

**Q2. What is an AMI?**
Amazon Machine Image — the template used to launch an instance, with the OS and basic software included. Teams build one AMI with their app installed, then launch many identical servers from it.

**Q3. What is an instance type? What is t3.micro?**
The instance type decides CPU, memory, and network power. t3.micro (2 vCPU, 1 GiB) suits learning and small apps; bigger workloads need bigger types.

**Q4. What is a key pair?**
A lock-and-key pair for secure login. AWS keeps the public key on the server; you keep the private `.pem` file, which downloads only once.

**Q5. What is a security group?**
A virtual firewall controlling which ports are open — for example 22 for SSH and 80 for a website. Restrict SSH to your IP; `0.0.0.0/0` lets anyone try to log in.

**Q6. EBS vs instance store?**
EBS is a separate attached disk, so data survives a stop. Instance store is temporary host storage; data is lost when the instance stops.

**Q7. Public IP vs private IP vs Elastic IP?**
Public IP reaches the instance from the internet and can change after stop/start. Private IP works only inside the VPC. Elastic IP is a fixed public IP you keep.

**Q8. Stop vs terminate vs reboot?**
Stop shuts down but keeps the EBS disk. Terminate deletes the instance fully. Reboot simply restarts it.

**Q9. EC2 Instance Connect vs SSH?**
Instance Connect opens a browser terminal with no key file. SSH connects from your own computer using the `.pem` key.

**Q10. What is user data?**
A script that runs automatically at first boot to install software and set up the server without manual work.

**Q11. What is an IAM role for EC2?**
It gives the instance permission to use other AWS services without storing access keys on the server — for example, reading files from S3.

**Q12. On-Demand vs Reserved vs Spot pricing?**
On-Demand: pay per hour, no commitment. Reserved: 1–3 year commitment for a lower price. Spot: spare capacity at a big discount, but it can be taken back.

---

## Key takeaway

**Name → AMI → Type → Key pair → Network → Storage → Launch → Connect → Terminate**

Launched. Connected. Cleaned up. ✅

---

### Follow my cloud journey

**Navaneeth Nandan** — building in public, one small step at a time.
[Connect on LinkedIn](https://www.linkedin.com/in/navaneeth2709/) · [GitHub](https://github.com/Navaneeth-2709)

#LearningInPublic #StudentDeveloper #AWS #CloudComputing #EC2
