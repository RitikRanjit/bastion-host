# Bastion Host Setup on AWS

## Step 1: Provision AWS Infrastructure

1. Login to AWS Console and Navigate to EC2 service.

2. Create Bastion Host (Public Instance):
   - Launch Instance using below:
   - Use Ubuntu as AMI.
   - Instance type: t2.micro (free tier).
   - Network: Default VPC (or custom if required).
   - Subnet: Public subnet.
   - Enable Auto-assign Public IP.
   - Key Pair: bastion-key.pem (generate key pair and keep the downloaded key file in safe place to access from local host OS).

3. Create Private Server (Private Instance):
   - Launch Private Instance using below:
   - Use Ubuntu as AMI.
   - Instance type: t2.micro (free tier).
   - Network: Same VPC as Bastion (Do not change the VPC).
   - Subnet: Private subnet (no internet gateway) (to block all from outside).
   - Disable Public IP Address.
   - Key Pair: private-key.pem.

---

## Step 2: Configure Security Groups

(You can either create security group or you can edit the existing one, Preferred: Creating New Security Group)

4. Bastion Host SG
   - Set Inbound Rules: SSH (22) → Allow from your public IP only (port 22 enables access for ssh from local OS machine).
   - Outbound Rules: Allow all (No restrictions).

5. Private Server SG
   - Set Inbound Rules: SSH (22) → Allow only from Bastion Host SG (Do not forget to add Bastion Host’s IP address).
   - Outbound Rules: Allow all (No restrictions).

---

## Step 3: Configure SSH on Local Machine

(In case the local host OS machine is Ubuntu (Linux))

6. Update/Edit config
   - Edit your `~/.ssh/config` file (Write as it is) (You need to replace <bastion-public-ip> and <private-server-private-ip> with actual AWS IPs and use the .pem files downloaded in Steps 2 & 3):

```ssh
Host bastion
    HostName <bastion-public-ip>
    User ec2-user
    IdentityFile ~/.ssh/bastion-key.pem

Host private-server
    HostName <private-server-private-ip>
    User ec2-user
    ProxyJump bastion
    IdentityFile ~/.ssh/private-key.pem
```

---

## Step 4: Test Connection

7. Connect to Bastion:
```bash
ssh bastion
```

8. From Bastion to Private (connect Private Instance via Bastion Instance):
```bash
ssh private-server
```

---

## Step 5: Security Hardening

9. Update system packages:
```bash
sudo apt update -y   # for Ubuntu
sudo apt upgrade -y  # for Ubuntu
```

10. Install fail2ban (for brute force protection):
```bash
sudo apt install fail2ban -y
```

11. Restrict Bastion Host access to your IP only in AWS SG.

---

END
