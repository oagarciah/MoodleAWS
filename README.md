# 🎓 Moodle Deployment on AWS with CloudFormation

Hands-on lab to deploy a complete Moodle platform on AWS using **Infrastructure as Code** with CloudFormation. The entire process is automated — just run the template and configure Moodle from your browser.

---

## 📐 Architecture

```
Internet
    │
    ▼
Internet Gateway (MoodleGateway)
    │
    ▼
┌─────────────────────────────────────────┐
│              VPC  10.0.0.0/16           │
│                                         │
│  ┌──────────────────────────────────┐   │
│  │  Public Subnet   10.0.1.0/24     │   │
│  │  (us-west-2a)                    │   │
│  │                                  │   │
│  │  ┌────────────────────────────┐  │   │
│  │  │  EC2 t2.micro (Ubuntu)     │  │   │
│  │  │  - Apache 2                │  │   │
│  │  │  - PHP 8.4                 │  │   │
│  │  │  - Moodle 5.0.6            │  │   │
│  │  │  SG: 22, 80, 443           │  │   │
│  │  └────────────────────────────┘  │   │
│  └──────────────────────────────────┘   │
│                                         │
│  ┌──────────────────────────────────┐   │
│  │  Private Subnet  10.0.2.0/24     │   │
│  │  (us-west-2b)                    │   │
│  │                                  │   │
│  │  ┌────────────────────────────┐  │   │
│  │  │  RDS MySQL 8.4             │  │   │
│  │  │  db.t4g.micro - 20 GiB     │  │   │
│  │  │  SG: 3306 from EC2 only    │  │   │
│  │  └────────────────────────────┘  │   │
│  └──────────────────────────────────┘   │
└─────────────────────────────────────────┘
```

### Deployed Components

| Resource | Type | Description |
|---|---|---|
| VPC | `AWS::EC2::VPC` | Virtual private network `10.0.0.0/16` |
| Public Subnet | `AWS::EC2::Subnet` | `10.0.1.0/24` — EC2 with internet access |
| Private Subnet | `AWS::EC2::Subnet` | `10.0.2.0/24` — RDS without public access |
| Internet Gateway | `AWS::EC2::InternetGateway` | Internet egress point |
| Route Table | `AWS::EC2::RouteTable` | Routes public subnet traffic to the IGW |
| EC2 SG | `AWS::EC2::SecurityGroup` | Opens ports 22, 80, 443 |
| RDS SG | `AWS::EC2::SecurityGroup` | Opens port 3306 from EC2 SG only |
| Key Pair | `AWS::EC2::KeyPair` | RSA PEM key for SSH access |
| EC2 | `AWS::EC2::Instance` | Ubuntu 22.04, t2.micro |
| RDS | `AWS::RDS::DBInstance` | MySQL 8.4, db.t4g.micro |

---

## 🚀 Quick Deployment

### Prerequisites

- Active AWS account
- Permissions to create EC2, RDS, VPC, IAM (Key Pair)
- AWS CLI installed (optional — the console can also be used)

### Option A — AWS Console

1. Go to **CloudFormation → Create stack → Upload a template file**
2. Upload the `cloudformation/moodle-stack.yaml` file
3. Enter the parameters:
   - `KeyPairName`: name for the SSH key (e.g. `MoodleKeyPair`)
   - `DBAdminPassword`: password for the RDS master user
   - `DBMoodlePassword`: password Moodle will use to connect
4. Click **Create stack** and wait ~10 minutes

### Option B — AWS CLI

```bash
aws cloudformation create-stack \
  --stack-name moodle-lab \
  --template-body file://cloudformation/moodle-stack.yaml \
  --parameters \
    ParameterKey=KeyPairName,ParameterValue=MoodleKeyPair \
    ParameterKey=DBAdminPassword,ParameterValue=YourSecurePassword \
    ParameterKey=DBMoodlePassword,ParameterValue=YourMoodlePassword \
  --region us-west-2
```

### Stack Outputs

Once the deployment is complete, CloudFormation displays these values in the **Outputs** tab:

| Output | Description |
|---|---|
| `URLMoodle` | Direct URL to open the Moodle installer |
| `IPPublicaEC2` | Public IP of the EC2 instance |
| `EndpointRDS` | Database server endpoint |
| `PuertoRDS` | MySQL port (3306) |
| `SSMClavePrivada` | Path in AWS SSM where the PEM key is stored |

---

## 🌐 Browser Configuration

After deployment, open the URL from the `URLMoodle` output and follow these steps:

1. **Language** → Select English
2. **Paths** → Confirm without changes (already configured)
3. **Database driver** → Select `mysqli`
4. **Database connection** → Fill in with:
   - Server: value from the `EndpointRDS` output
   - Database: `dbmoodle`
   - User: `adminmoodle`
   - Password: value of `DBAdminPassword`
   - Port: `3306`
5. **License** → Accept and continue
6. **Administrator** → Create your Moodle admin user
7. **Site name** → Set your platform name

---

## 📁 Repository Structure

```
moodle-aws-lab/
├── README.md                        # This file
├── cloudformation/
│   └── moodle-stack.yaml            # Full CloudFormation template
└── docs/
    ├── 01-deployment-guide.md       # Detailed step-by-step guide
    └── 02-errors-and-fixes.md       # Issues encountered and how they were resolved
```

---

## ⚠️ Security Considerations

- SSH port (22) is open to `0.0.0.0/0`. In production, restrict the source IP.
- Passwords have default values in the template — **change them before deploying**.
- RDS is not publicly accessible (`PubliclyAccessible: false`).
- For production environments, consider enabling `MultiAZ: true` on RDS and using HTTPS with an SSL certificate.

---

## 🛠️ Versions Used

| Component | Version |
|---|---|
| Moodle | 5.0.6 |
| PHP | 8.4 |
| MySQL (RDS) | 8.4.3 |
| Ubuntu | 22.04 LTS |
| EC2 | t2.micro |
| RDS | db.t4g.micro |
