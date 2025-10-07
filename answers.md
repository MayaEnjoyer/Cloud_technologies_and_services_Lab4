<h1 align="center">
 <img src="images/intro2.png">
  <br />
Cloud Computing and services
</h1>

#### In this work, we will do the job about cloud technologies and services. This work was created for the purpose of educational content, as an assignment for the discipline "Cloud Technologies" of the Kyiv College of Communications.

Topic: Creating virtual machines in an AWS environment

#### Goal: Registration and introduction to the popular cloud provider AWS, account registration and overview of its interface

>The work was performed by: Bilous Maya, Hubar Maksym, Slyusarchuk Anton, Mykhalyov Vladislav

---

![Cloud Computing](images/Cloud_Computing1.gif)

<h1 align="center">

    Before we start, let's do some preliminary preparation tasks:

</h1>

>Performed by Hubar Maksym:

### 1) What are AMIs for?
An Amazon Machine Image (AMI) provides the data needed to launch a virtual server instance in the cloud. This means we configure the AMI when launching the instance, and we can launch as many instances from an AMI as we need. We can also launch virtual machine instances from as many different AMIs as we need.

AMI contains:

- Root device (EBS snapshot or instance-store) with OS and pre-installed software.

- Disk mapping (which volumes to mount, their types/sizes, encryption).

- Architecture/virtualization (x86_64 or arm64; HVM; BIOS/UEFI boot mode).

- Launch permissions — who can launch instances from this AMI.

- Metadata: description/tags, Kernel/Ramdisk (for older PVs), Nitro/ENA settings, etc.

#### This is useful when:

🟣 Image standardization (basic: Amazon Linux/Ubuntu/Windows) and hardened builds for security/compliance.

🟣 Immutable infrastructure: bake-image (Packer/EC2 Image Builder) → autoscaling without slow user-data.

🟣 Fast scaling (ASG/Spot): minimal warm-up time.

🟣 Licenses/drivers: fix the necessary agents (SSM/CloudWatch/Defender), drivers (ENA/NVMe/CUDA), etc.

🟣 Migrations between accounts/regions: copy the AMI and recreate the same server state.

#### Comparison table of private and public AMIs: 

| **Criteria**                | **Private AMI**                                                                                                                                                                                    | **Public AMI**                                                                                                                                         |
|-----------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Visibility**              | Visible only to the owner account by default.                                                                                                                                                      | Visible to all accounts in the region and discoverable in search.                                                                                      |
| **Who can launch**          | Only the owner. Can be shared with specific accounts or AWS Organizations and OUs through launch permissions.                                                                                      | Anyone can launch instances from this AMI without asking the owner.                                                                                    |
| **Encryption**              | EBS snapshots can be encrypted with your own KMS key. For cross-account use you must share the AMI, share the underlying EBS snapshots, and grant the KMS key permissions to the target account.   | Publicly encrypted AMIs are not published because you cannot grant a KMS key to everyone. Public images typically have an unencrypted root snapshot.   |
| **Reliability and trust**   | Full control over contents and patching. Security hardening and provenance are your responsibility.                                                                                                | Depends on the publisher. Prefer official images from Amazon, Canonical, Microsoft or Marketplace offers with clear support.                           |
| **Support and updates**     | Your release pipeline such as EC2 Image Builder or Packer with tagging and versioning.                                                                                                             | No support for Community AMIs. Marketplace AMIs follow the vendor’s support policy and may include software charges.                                   |
| **Cost**                    | You pay for storage of the AMI’s EBS snapshots. Accounts you share with pay only for the resources they launch.                                                                                    | The publisher pays for storage. Consumers pay for EC2 usage and, for Marketplace images, any additional software fees.                                 |
| **Scope**                   | Internal “golden images,” compliance baselines, standard base for teams and Auto Scaling Groups.                                                                                                   | Public distribution of base operating systems or commercial products through AWS Marketplace as well as community images.                              |

### 2) Why do we need EBS?
- Amazon Elastic Block Store (EBS) is network-attached block storage for EC2 instances. It provides persistent disks that can be attached/detached to instances, encrypted, resized, incrementally snapshotted, and restored to any AZ in the region. Each EBS volume is automatically replicated within the same AZ to protect against single component failures. It is the foundation for databases, file systems, boot disks, and any other workload that requires fast block storage.

#### EBS volume types:

#### gp3 — General Purpose SSD:
- The default general purpose SSD. Performance is not tied to volume size: IOPS and throughput can be set separately. Typical limits are up to 16,000 IOPS and up to 1,000 MiB/s. Suitable for most workloads, including boot disks, web/API, and medium-sized databases.

#### gp2 — General Purpose SSD (previous generation):
- Performance scales with volume size and uses “burst” credits. It is recommended to migrate to gp3 for more stable and cheaper performance.

#### io1 — Provisioned IOPS SSD:
- Allows explicit provisioning of high IOPS for stable low latency. Supports Multi-Attach to attach a single volume to multiple EC2 instances within a single AZ. Used for demanding transactional databases.

#### io2 — Provisioned IOPS SSD (increased reliability):
- Same provisioning model, but with higher durability and predictable performance. Also supports Multi-Attach. Choice for mission-critical databases and transaction logs.

#### io2 Block Express:
- Next architecture for extreme performance and large volumes. Supports very high IOPS and throughput, up to 64 TiB, Multi-Attach to multiple instances within a single AZ. For the largest enterprise databases like Oracle, SAP HANA, MS SQL.

#### st1 — Throughput Optimized HDD:
- Magnetic disks optimized for sequential access and high throughput per terabyte of data. Economical choice for large scans, ETL/EMR, log pipelines. Not used as a boot disk.

#### sc1 — Cold HDD:
- Lowest cost of all types. Intended for rarely accessed data with periodic large scans. Not used as a boot disk.

### 3) What are Snapshots used for?
An EBS Snapshot is an incremental “snapshot” of an EBS volume at a point in time, stored in a managed AWS backend, and allows you to quickly restore a new volume to any AZ in a region, copy it to another region, or share it across accounts. A snapshot captures the state of a block device, so it is used as a base for backups, migrations, cloning environments, and building EBS-backed AMIs.

#### Why use Snapshots:

🟣 Backup and recovery:

Fast PITR for EC2 systems: restore a volume after deletion/corruption or return to a “healthy” state before risky changes.

🟣 DR and migration:

Cross-regional and cross-account copies for disaster recovery plans, regional relocations, and environment separation (prod→staging→dev).

🟣 Environment cloning and scaling:

Create many identical volumes from a reference snapshot for new instances, testbeds, shards/worker nodes.

🟣 AMI basics:

EBS-backed AMIs consist of snapshots of the root and additional volumes — a way to “bake” the base state of the machine.

🟣 Testing, updates, forensics:

“Snapshot” before upgrade/patch, the ability to mount a copy for analysis/data extraction without interfering with production.

🟣 Data Sharing:

Distribution of volumes between accounts/teams: you share a snapshot (and KMS access, if encrypted) — the other party creates its own volume.

#### Key features and properties:

- Incremental: after the first full snapshot, only changed blocks are stored → space and time saving.

- Encryption/KMS: the snapshot inherits encryption; when copying, you can change the key or enable encryption. For cross-account, snapshot and KMS grant rights are required.

- Multi-volume snapshots: a consistent "group" snapshot of several volumes at once (RAID/DB with data on different disks).

- Fast Snapshot Restore (FSR): "warms up" the snapshot so that the volumes from it work at full speed immediately, without cold reading.

- Archive tier and Recycle Bin: cheap long-term storage of old snapshots and deferred deletion policies against random errors.

- Lifecycle automation: policies via Amazon Data Lifecycle Manager (creation/retention/prefix schedules).

### 4) The main types of instances in AWS:

#### 1. General purpose — balanced CPU/memory/network.
- Families: M (M7i/M7a, M8g on Graviton4), T (T3/T4g — burstable).
- When to choose: “default” for web/APIs, microservices, containers, small databases, CI/CD agents. T — when the load is mostly idle with periodic peaks; M — when stable performance is required. Graviton4 (M8g) gives the best price/performance ratio in general purpose.

#### 2. Compute optimized — maximum CPU performance.

- Families: C (C7i/C7a; C8g on Graviton4).
- When to choose: CPU-intensive tasks — high-performance web servers, media encoding, advertising bidding, batch computing, scientific modeling, non-GPU HPC cores, CPU inference. For a better price/performance ratio, see C8g (Graviton4) or C7i-flex for a cheaper option with basic performance.

#### 3. Memory optimized — large memory volumes/bandwidth.

- Families: R (R8g on Graviton4, R7i), X (X2idn/X2iedn), High Memory (U-series for SAP HANA, etc.).
- When to choose: relational/in-memory databases, caches (Redis/Memcached), in-memory analytics, SAP/HANA. R8g (Graviton4) — modern “workhorse” for memory-intensive workloads; U-series — when terabytes of RAM per node are needed.

#### 4. Storage optimized — local NVMe/HDD for IOPS/throughput.

- Families: I (I4i x86, I4g/I8g/I8ge Graviton4, I7i/I7ie x86), D (D3/D3en — HDD).
- When to choose: NoSQL/search clusters (Cassandra, MongoDB, OpenSearch), distributed file systems, event logs, real-time on local NVMe. New I8g/I8ge on Graviton4 with 3rd generation Nitro SSD — maximum local storage performance and high network bandwidth; D3/D3en — for cheap sequential scans on HDD. Remember: this is an instance store — data needs to be duplicated (EBS, replication).

#### 5. Accelerated computing — hardware accelerators.

- Graphics/inference: G6 on NVIDIA L4 (up to 8 GPUs, possible fractional GPUs) — VDI/rendering/video, CV/NLP inference.
- AI training: P6-B200 on NVIDIA Blackwell (frontier model training, very high memory/NVLink requirements).
- ASICs from AWS: Inf2 (Inferentia2) — cost-effective mass inference of LLM/visual models; Trn2 (Trainium2) — training with better price/performance against GPU-series for a number of tasks.
- When to choose: GPU — when you need CUDA/render or training/inference in frameworks; Inf2/Trn2 — when TCO is important and you are ready/able to work with AWS Neuron.

#### 6. HPC-optimized — tightly coupled clusters with EFA.

- Families: hpc7g (Graviton3E), hpc7a (AMD EPYC), hpc7i (Intel).
- When to choose: CFD, weather forecasting, molecular dynamics, FEM/CFX — when low node-to-node latency and 200–300 Gbps EFA network are critical, as well as MPI/NUMA optimized. CPU choice depends on model/libraries and vector instructions.

>Performed by Mykhalyov Vladislav:

### 5) OS distributions supported in AMIs templates in the AWS FreeTier:

🟣 Linux: Amazon Linux 2023, Ubuntu Server LTS, and commercial RHEL and SUSE Linux Enterprise Server (SLES) distributions — provided that you select a Free-Tier eligible AMI in your region. To check in the console or CLI, use the filter free-tier-eligible=true; the list varies by region and time.

🟣 Windows: Microsoft Windows Server base AMIs (current releases). Free Tier provides 750 hours/month for t2.micro (or t3.micro if t2 is not available).

🟣 macOS: Not included in the Free Tier. EC2 Mac runs on a Dedicated Host with a minimum allocation of 24 hours, i.e. it is a separate "hardware", not a micro-instance. This is incompatible with the Free Tier offer for t2/t3.micro, so macOS AMIs are not covered by the Free Tier.

#### Examples:

- Amazon Linux 2023 (AL2023) — hardware base in Free Tier: t2.micro (1 vCPU, 1 GiB RAM) or t3.micro (2 vCPU, 1 GiB RAM), EBS-backed root, root disk size is set at startup (typically small, usually used for ECS-optimized AL2023 — 30 GiB by default).
Software base: AWS distribution with a focus on security and stability, SSM Agent and cloud-init are available/pre-installed in official AMIs. SELinux is enabled and permissive by default and supports UEFI Secure Boot on compatible instances.

- Windows Server 2022 Base AMI — hardware base in Free Tier: t2.micro or t3.micro; EBS-root 30 GiB (can be changed at startup).
Software base: SSM Agent is preinstalled on all modern Windows AMIs, EC2Launch v2 is used for initialization (accounts, RDP, disks, drivers, etc.).

- EC2 Mac (mac1/mac2) — no Free Tier. Hardware: Dedicated Mac mini (x86_64 or Apple Silicon) as Dedicated Host, up to 10 Gbps network, up to 8 Gbps bandwidth to EBS, and a minimum host allocation of 24 hours.
Software: Official macOS AMIs (versions depend on host generation), SSM Agent installed by default.

---

<h1 align="center">

    Answers to the control questions:

</h1>

### 1) The role of Key Pair when connecting to an EC2 instance:

EC2 Key Pair is a pair of asymmetric keys (public and private) used for primary, passwordless authentication on an instance. When we create or import a Key Pair in a specific region, AWS stores only the public key as a regional resource, and the private key (`.pem` for OpenSSH or `.ppk` for PuTTY) remains exclusively with you. When launching an EC2 instance, the public key is injected into the guest OS: for Linux, this is done through `cloud-init/EC2-config` — the key is added to the `~/.ssh/authorized_keys` file of the default user of the image (for example, `ec2-user`, `ubuntu`, `centos`, `admin`). Further access is via the SSH public-key scheme: where we connect with a command like `ssh -i key.pem ec2-user@<ip>`, the server checks that the private key matches the public key in `authorized_keys`, and provides password-free access. This is why most official Linux AMIs do not have password login enabled at all, which dramatically reduces the risks of brute force. It is important to distinguish between the Key Pair for user login and the OpenSSH host keys with which the server signs its identity, because these are different mechanisms.

In Windows, the scenario is different: during the first start, the system generates a random password for the Administrator account and encrypts it with a public key with our Key Pair. Next, in the EC2 console, we select the “Get Windows Password” action, and download our private key `.pem`, decrypt the password locally and log in via RDP with it. That is, the Key Pair in Windows is not used directly for RDP handshake, but serves as a mechanism for securely delivering the startup password.

There are also managed alternatives to classic “permanent” keys. EC2 Instance Connect allows you to temporarily “push” an ephemeral public key to the instance and connect via SSH for a few minutes — this is convenient for one-time access without deploying keys to users. AWS Systems Manager Session Manager goes even further: access to shell/PowerShell without open ports 22/RDP and without Key Pair at all, if there is an SSM Agent on the instance and the appropriate IAM permissions are set. Such approaches simplify auditing and access rotation in large teams.

From a security and operational perspective, it is critical that the private key is secret and has strict access rights (e.g. `chmod 400 key.pem`), stored in a secret manager or at least outside the code repositories. Key Pair is a regional resource: created in `eu-central-1` is not visible in `us-east-1`. Key injection occurs at startup, if we choose the wrong Key Pair or lose the private key, the instance "does not know about it" itself. Access can be restored via SSM Session Manager, by connecting to the instance with different credentials and adding our new public key to `authorized_keys`, or "in an emergency" - by unmounting the root volume and changing the file on another instance. In more mature environments, keys are rotated regularly, using separate Key Pairs per environment/team, and temporary, traceable sessions are provided for human access (Instance Connect/SSM).

### 2) Command to connect to an EC2 instance via SSH:

The most commonly used command to connect to an EC2 instance via SSH is: `ssh -i /path/to/KEYPAIR.pem <username>@<EC2_public_DNS_or_IP>`.

#### Examples:

```
# Amazon Linux / Amazon Linux 2: 
ssh -i ~/.ssh/my-key.pem ec2-user@ec2-3-121-45-67.eu-central-1.compute.amazonaws.com

# Ubuntu:
ssh -i ~/.ssh/my-key.pem ubuntu@18.195.123.45

# RHEL / CentOS:
ssh -i ~/.ssh/my-key.pem ec2-user@52.59.10.20

# Debian:
ssh -i ~/.ssh/my-key.pem admin@3.70.40.10
```

>Performed by Slyusarchuk Anton:

### 3) Connecting to an AWS EC2 Linux instance:

1The first option is when we have direct SSH from our machine.
This is the option used when the instance has a public IP or Elastic IP, and the Security Group has TCP 22 port open from our external address. When starting the instance, we select a Key Pair — its public key will be injected into `~/.ssh/authorized_keys` of the default AMI user. Then it is enough to have a private key locally, set the correct permissions to it and connect via SSH. Typical users: `ec2-user` (Amazon Linux, RHEL), `ubuntu` (Ubuntu), `admin`/`debian` (Debian), `centos` (CentOS).

Commands:
```
chmod 400 ~/.ssh/my-key.pem
ssh -i ~/.ssh/my-key.pem ec2-user@<public-ip-or-dns>
```

2) The second thing we can use to connect to an AWS EC2 Linux instance is to connect via a bastion (jump host). This is best used when the target instance is in a private subnet without a public IP, or we set or use an existing “bastion host” in a public subnet. The Security Group of the private instance allows 22 only from the bastion SG. The connection goes through: our machine → bastion → private instance. This is convenient to configure via ProxyJump in the SSH config, after which access will be in one click, not in a chain.

Commands:

```
ssh -i ~/.ssh/bastion.pem -J ec2-user@<bastion_public_ip> ec2-user@<private_ip>

# Handy ~/.ssh/config:
cat >> ~/.ssh/config <<'EOF'
Host bastion 
HostName <bastion_public_ip> 
User ec2-user 
IdentityFile ~/.ssh/bastion.pem

Host app-priv 
HostName <private_ip> 
User ec2-user 
IdentityFile ~/.ssh/app.pem 
ProxyJump bastion
EOF

# After that:
ssh app-priv
```

3) The third thing we can use to connect to an AWS EC2 Linux instance is EC2 Instance Connect (ephemeral keys). When we need one-time access without distributing permanent keys. AWS temporarily “pushes” our public key to the instance (for a few minutes). This works with modern AMIs (Amazon Linux 2/2023, newer Ubuntu) and open port 22 from our IP (or via console web-SSH).

Commands:

```
# 1) Send the public key to the instance (ephemerally):
aws ec2-instance-connect send-ssh-public-key \
--instance-id i-0123456789abcdef0 \
--availability-zone eu-central-1a \
--instance-os-user ec2-user \
--ssh-public-key file://~/.ssh/id_rsa.pub

# 2) Then perform a regular SSH:
ssh ec2-user@<public-ip-or-dns>
```

4) The fourth thing we can use to connect to an AWS EC2 Linux instance is AWS Systems Manager Session Manager (without open 22). We use this when we need managed, logged, keyless access without open ports and even without a public IP. This requires that the instance has an SSM Agent (most official AMIs already have it) and the instance role contains the `AmazonSSMManagedInstanceCore` policy. In this case, the traffic goes through SSM, so the Security Group may not have any inbound rules.

Commands:

```
# To do this, we need to open an interactive shell/PowerShell session and run the command: 
aws ssm start-session --target i-0123456789abcdef0
```

5) The fifth thing we can use to connect to an AWS EC2 Linux instance is SSM port forwarding for an SSH client. We usually use this when 22 is closed to the outside, but we want to use the usual SSH (keys, agents, SCP). To do this, we make a local tunnel to the 22 instance via SSM, and then connect to 127.0.0.1.

Commands:
```
# 1) Start a tunnel 127.0.0.1:2222 -> port 22 of the instance:
aws ssm start-session \
--target i-0123456789abcdef0 \
--document-name AWS-StartPortForwardingSession \
--parameters '{"portNumber":["22"],"localPortNumber":["2222"]}'

# 2) In another terminal, do a regular SSH to the local port:
ssh -p 2222 -i ~/.ssh/my-key.pem ec2-user@127.0.0.1
```


6) The sixth thing we can use to connect to an AWS EC2 Linux instance is the EC2 Instance Connect Endpoint (private subnets without bastion). This is great when we don’t want to maintain a bastion, and the instances are sitting in private subnets. So for this we can create an EC2 Instance Connect Endpoint (EICE) in the VPC, and allow access on 22 from the SG endpoint to the target instances — and connect via the EC2 console (EIC makes a managed TLS tunnel). This is very convenient for temporary, controlled access without public IPs and without unnecessary nodes.

Commands:
```
Configuration and launch are done via the console, for a session — Connect → EC2 Instance Connect → via endpoint (CLI for “tunneling” from local ssh is not yet a typical scenario, so access is organized managed via the console).
```

>Performed by Bilous Maya:

### 4) Connecting to an AWS EC2 Windows instance:

1) The first thing we can use to connect to an AWS EC2 Windows instance is direct RDP from our machine. We do this when the instance has a public IP or Elastic IP and the Security Group has TCP 3389 open from our external address only. When the Windows instance first starts, it generates a random local Administrator password and encrypts it with the public key from our Key Pair, where we decrypt the password with our private key and log in via any RDP client. This is a basic method for small environments and fast connections.

Commands:
```
# 1) Get and immediately decrypt the password (CLI will do this using the private key)
aws ec2 get-password-data `
--instance-id i-0123456789abcdef0 `
--priv-launch-key file://C:\Keys\my-key.pem `
--query PasswordData --output text

# 2) Connect via standard RDP client (Windows)
mstsc /v:<public-dns-or-ip>:3389
# Login: Administrator, Password: value from previous step
```

2) The second thing we can use to connect to an AWS EC2 Windows instance is RDP via a bastion (jump host) or VPN. This is useful when the target instance is in a private subnet without a public IP, so opening 3389 to the internet is not possible. The workarounds are to connect to the VPC via VPN/Direct Connect and then RDP directly to the private IP, or use a public bastion host with strict access rules. The Security Group of the private instance in this case allows 3389 only from the Security Group of the bastion or from internal subnets.

Commands:
```
# Connecting to the private address of the instance via the corporate network/VPN:
mstsc /v:10.0.12.34:3389
```

3) The third thing we can use to connect to an AWS EC2 Windows instance is AWS Systems Manager Session Manager (without the 3389 open). We can use this when we need a managed connection without open ports and even without public IPs. This works if the instance has an SSM Agent, an instance role with the `AmazonSSMManagedInstanceCore` policy assigned, and the instance has access to SSM (internet or private VPC endpoints). This gives us an interactive PowerShell console for admin tasks, session logging, MFA/SSO, and access policies.

Commands:
```
# You need to open a managed session (PowerShell on a Windows instance) and use the following command:
aws ssm start-session --target i-0123456789abcdef0
```

4) The fourth thing we can use to connect to an AWS EC2 Windows instance is RDP via SSM port forwarding. This is useful when you want full RDP, but 3389 is closed externally. To do this, we tunnel through SSM to a local port, and the RDP client connects to localhost. This combines the convenience of a GUI with the security of "no open ports".

Commands:
```
# 1) In one terminal, we raise the tunnel: local 13389 -> 3389 instance:
aws ssm start-session \
--target i-0123456789abcdef0 \
--document-name AWS-StartPortForwardingSession \
--parameters '{"portNumber":["3389"],"localPortNumber":["13389"]}'
```
PowerShell:

```
# 2) In another window, we launch the RDP client on the local port
mstsc /v:127.0.0.1:13389
# Login: Administrator, password as in method 1 (obtained via get-password-data)
```

5) The fifth thing we can use to connect to an AWS EC2 Windows instance is Fleet Manager → Remote Desktop (via SSM). We can do this when we need access directly from the AWS Console without manual tunnels. To do this, we need to go to Systems Manager → Fleet Manager and open the node and start Remote Desktop: under the hood, SSM will be used. This is convenient for admins and service desks, because you don’t need to remember IP/ports, and access is logged.

Commands:
```
Configuration and launch in the console: Systems Manager → Fleet Manager → Nodes → select instance → Node actions → Start remote desktop.
```

### 5) The difference between Stop and Terminate states for an EC2 instance:

| Criteria                              | **Stop**                                                                                                                                                         | **Terminate**                                                                                                                                                                                                    |
|---------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Meaning of the action**             | Temporarily shut down the instance while preserving the state of EBS disks and network settings.                                                                 | Completely delete the instance as a resource. Cannot be returned.                                                                                                                                                |
| **Lifecycle / states**                | `running → stopping → stopped` and then `start` is possible.                                                                                                     | `running → shutting-down → terminated` and further actions are impossible.                                                                                                                                       |
| **Can it be started again**           | Yes. After `start`, the instance will continue to work as the same logical resource.                                                                             | No. You need to create a new instance from AMI or from snapshot.                                                                                                                                                 |
| **Billing for computation**           | Payment for vCPU/GB-ram stops in the `stopped` state.                                                                                                            | vCPU/GB-ram charges stop after termination.                                                                                                                                                                      |
| **Storage Billing**                   | You continue to pay for **EBS** volumes and **Snapshots**. If you have an **Elastic IP** and it is not in use, you are charged for an unassociated address.      | EBS charges are subject to the volume deletion policy. If the volumes are retained, the charges continue. The EIP is unbound and will remain in your account, and will also be charged for until you release it. |
| **Root EBS volume**                   | Retained. Data on the root disk is not lost.                                                                                                                     | By default, **deleted** via the `DeleteOnTermination=true` flag. If changed to `false`, it will be retained.                                                                                                     |
| **Additional EBS volumes**            | Retained and remain attached to the instance in the `stopped` state.                                                                                             | Deleted or retained according to their `DeleteOnTermination`.                                                                                                                                                    |
| **Instance store (local NVMe/HDD)**   | Data **is lost** during stop.                                                                                                                                    | Data **is lost** during termination.                                                                                                                                                                             |
| **Public IPv4 address**               | Automatically assigned public IPv4 **is released** on `stop`. After `start` there will be a different one.                                                       | ​​Lost with the resource.                                                                                                                                                                                        |
| **Elastic IP (EIP)**                  | If it was bound, it remains bound in `stopped` and there is no charge for it. If the EIP is unbound or has no association, the rate for a "free" EIP will apply. | EIP **is unbound** during termination and remains in your account. An unassociated EIP is charged until you release it.                                                                                          |
| **Private Network / ENI**             | The primary **ENI** is preserved, private IPv4 and MAC remain constant.                                                                                          | The primary **ENI** is removed, private IPs are returned to the subnet pool.                                                                                                                                     |
| **Security Groups / IAM Role / tags** | Bindings are preserved. After `start`, the same SG, role, tags will be in effect.                                                                                | The resource and bindings are removed. The SG and role remain as separate resources, but the instance is no longer there.                                                                                        |
| **Host Placement**                    | After `start`, the instance may end up on a **different** physical host. This is normal behavior.                                                                | Not relevant, the instance is destroyed.                                                                                                                                                                         |
| **Placement Group**                   | Membership is preserved. At `start`, there may be a failure if there is no capacity in the placement group.                                                      | Not relevant — the resource is removed.                                                                                                                                                                          |
| **Auto Scaling Group**                | A stopped instance in an ASG is usually considered unusable and can be replaced. It is not recommended to stop "managed" ASG instances.                          | Terminating an ASG instance results in its replacement by a new one according to the scaling policy.                                                                                                             |
| **Supported Action**                  | Available **for EBS-backed** instances. Instances with root on instance-store cannot be stopped.                                                                 | Available for all instances.                                                                                                                                                                                     |
| **OS-level configuration**            | Memory is not saved, processes are terminated. Data on EBS remains. (Not to be confused with **Hibernate**, where RAM is saved to disk.)                         | Everything is terminated and deleted according to policies.                                                                                                                                                      |
| **Typical Scenarios**                 | Temporarily pause environment storage, save on computation, maintenance, change instance type or EBS size via `stopped`.                                         | De-commission resources, replace with immutable-approach, clean up environments when the instance is no longer needed.                                                                                           |

---

#### Conclusions: In Lab #4, we fully worked through the life cycle of virtual machines in AWS EC2: from launch to safe termination. We created a Linux instance in the Free Tier, selected an AMI, type t2.micro, generated a Key Pair, configured a Security Group, transferred user data for Nginx installation, and confirmed the availability of the service from a public address. Next, we checked the inventory of instances via AWS CLI and connected via SSH, made changes to the web server configuration, and then correctly terminated the resource. Similarly, we deployed a Windows instance in the Free Tier, connected via RDP (decrypting the primary password using the Key Pair), reviewed the system parameters, changed the host name, and made sure that the settings were saved after rebooting; terminated the instance with the Terminate action to avoid unnecessary costs. The control part systematized key concepts: the role of Key Pair in accessing EC2, the basic SSH command and methods of connecting to Linux and Windows, as well as the differences between the Stop and Terminate states. Together, this consolidated the practice of working with AMI, EBS and Snapshots, network security rules and operational actions of instance administration.









































































