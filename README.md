# Deploying PrestaShop on AWS with a Separate MySQL Database Server

## Project overview

This project documents a PrestaShop deployment on Amazon Web Services (AWS) using two separate EC2 instances:

- **Web/application server:** Ubuntu Server 24.04 LTS, Apache, PHP 8.3 and PrestaShop.
- **Database server:** Ubuntu Server 24.04.5 LTS and MySQL 8.0.

The storefront and administration dashboard were confirmed accessible through the web server's public IPv4 address. The web server also successfully authenticated to the remote MySQL server and executed a query against the PrestaShop database.

> **Status:** Core deployment operational. The database instance is currently in the public subnet, although its security group restricts inbound SSH and MySQL access to the web-server security group. HTTPS has not been configured.

## Objectives

- Deploy a publicly accessible PrestaShop storefront on AWS.
- Separate the application tier from the database tier.
- Configure application-to-database communication over the VPC network.
- Restrict inbound access using EC2 security groups.
- Verify the storefront, admin dashboard and remote database connection.
- Generate and verify a logical database backup.
- Document remaining security improvements.

## AWS architecture

### Network configuration

| Resource | Configuration |
|---|---|
| Region | `us-east-1` (US East – N. Virginia) |
| VPC | `PrestaShop-VPC` — `10.0.0.0/16` |
| Public subnet | `PrestaShop-Public-Subnet` — `10.0.1.0/24` |
| Private subnet | `PrestaShop-Private-Subnet` — `10.0.2.0/24` |
| Internet Gateway | `PrestaShop-IGW` |
| Public route table | `PrestaShop-Public-RT`, default route `0.0.0.0/0` to Internet Gateway |
| Private route table | `PrestaShop-Private-RT`; no internet default route recorded |

### EC2 instances

| Attribute | Web/application server | Database server |
|---|---|---|
| Name | `PrestaShop-Web-Server` | `PrestaShop-DB-Server` |
| OS | Ubuntu Server 24.04 LTS | Ubuntu Server 24.04.5 LTS |
| Instance type | `t3.micro` | `t3.micro` |
| Private IP | `10.0.1.234` | `10.0.1.133` |
| Subnet | Public subnet | **Public subnet (current placement)** |
| Security group | `PrestaShop-Web-SG` | `PrestaShop-DB-SG` |
| Storage | 10 GiB gp3 | 10 GiB gp3 |
| Role | Apache, PHP and PrestaShop | MySQL and `prestashop_db` |

### Logical traffic flow

```text
Internet users
      |
   HTTP :80
      |
Internet Gateway
      |
PrestaShop-VPC (10.0.0.0/16)
      |
      +-- Public subnet (10.0.1.0/24)
      |       |
      |   Web server (10.0.1.234)
      |   Apache + PHP 8.3 + PrestaShop
      |       |
      |       +---- MySQL TCP :3306 ----+
      |                                 |
      +-- Public subnet (DB currently)  |
              |                         |
          DB server (10.0.1.133) <------+
          MySQL 8.0 / prestashop_db

Private subnet (10.0.2.0/24) was created;
database migration has not been completed.
```

This is a logical schematic, not an AWS-generated diagram. The database is not currently in the private subnet.

## Implementation

### 1. Web/application server

An Ubuntu 24.04 EC2 instance was provisioned for the application tier. Apache and PHP 8.3 were installed, together with the PHP extensions required by PrestaShop. Apache rewrite support was enabled.

Key settings and paths:

- Document root: `/var/www/prestashop`
- Apache virtual host configured for the PrestaShop document root.
- PHP memory limit: `256M`
- PHP execution and input time limits: `300` seconds
- PHP maximum input variables: `5000`
- PHP upload and post limits: `64M`
- A 2 GiB swap file was configured.

The PrestaShop package was uploaded, extracted and installed. The public storefront and generated administration URL were confirmed accessible.

### 2. Database server

A separate Ubuntu EC2 instance was configured with MySQL Community Server 8.0. MySQL was configured to listen on the database server's private IP address, `10.0.1.133`.

The database was created using:

```sql
CREATE DATABASE prestashop_db
CHARACTER SET utf8mb4
COLLATE utf8mb4_unicode_ci;
```

A dedicated application account, `prestashop_user`, was created with a host restriction for the web server address `10.0.1.234` and privileges on the PrestaShop database. The password is intentionally not included in this report.

### 3. Security groups

| Security group | Inbound port | Source |
|---|---:|---|
| `PrestaShop-Web-SG` | 22 (SSH) | User's public IP |
| `PrestaShop-Web-SG` | 80 (HTTP) | `0.0.0.0/0` |
| `PrestaShop-Web-SG` | 443 (HTTPS) | `0.0.0.0/0` rule present; TLS not configured |
| `PrestaShop-DB-SG` | 22 (SSH) | `PrestaShop-Web-SG` |
| `PrestaShop-DB-SG` | 3306 (MySQL) | `PrestaShop-Web-SG` |

The database security group was checked in the AWS console. SSH and MySQL inbound rules reference the web-server security group. MySQL port `3306` is not open to `0.0.0.0/0`.

This restricts permitted network sources, but does not make the database subnet private. The database instance remains in the public subnet and should be migrated as a planned improvement.

### 4. Installer directory cleanup

The installer directory was checked and confirmed absent:

```bash
sudo test ! -d /var/www/prestashop/install \
  && echo "Installer directory removed successfully" \
  || echo "Installer directory still exists"
```

Result:

```text
Installer directory removed successfully
```

## Verification and test results

| Test | Evidence | Result |
|---|---|---|
| Storefront | User confirmed the storefront loads in a browser | Passed |
| Admin dashboard | User confirmed the admin dashboard is accessible | Passed |
| MySQL service | MySQL service reported active and running | Passed |
| Remote database login | Web server connected to `10.0.1.133:3306` | Passed |
| PrestaShop tables | `SHOW TABLES` returned tables including `ps_access`, `ps_address` and `ps_alias` | Passed |
| SQL query | Query returned `prestashop_db` and timestamp `2026-12-30 13:24:12` | Passed |
| Database backup | `mysqldump` completed and generated an 835 KB file | Passed |
| Installer cleanup | Installer directory confirmed absent | Passed |

### Remote database connectivity test

Executed from the web server:

```bash
mysql -h 10.0.1.133 \
  -P 3306 \
  -u prestashop_user \
  -p \
  prestashop_db \
  -e "SELECT DATABASE(), NOW();"
```

Successful output:

```text
+---------------+---------------------+
| DATABASE()    | NOW()               |
+---------------+---------------------+
| prestashop_db | 2026-12-30 13:24:12 |
+---------------+---------------------+
```

This confirms successful remote authentication and SQL execution against the database server.

### Database backup

A logical backup was generated from the web server using:

```bash
umask 077

mysqldump \
  -h 10.0.1.133 \
  -P 3306 \
  -u prestashop_user \
  -p \
  --single-transaction \
  --routines \
  --triggers \
  --no-tablespaces \
  prestashop_db > ~/prestashop_db_backup.sql.tmp
```

After checking the file size and completion marker, it was renamed:

```bash
mv ~/prestashop_db_backup.sql.tmp ~/prestashop_db_backup.sql
```

Verified details:

- File: `~/prestashop_db_backup.sql`
- Size: approximately 835 KB
- Permissions: `-rw-------` (owner-only access)
- Dump completion marker: present

A restore test has not yet been performed. The dump completed successfully, but restoration and recovery validation remain outstanding.

## Evidence screenshots to add

Create an `evidence/` folder and add screenshots you actually captured:

| Suggested filename | Evidence |
|---|---|
| `01-ec2-instances.png` | Both EC2 instances |
| `02-vpc-subnets.png` | VPC and public/private subnets |
| `03-route-tables.png` | Public and private route tables |
| `04-web-security-group.png` | Web security group inbound rules |
| `05-db-security-group.png` | Database security group inbound rules |
| `06-mysql-service.png` | MySQL service active |
| `07-remote-db-query.png` | Successful remote SQL query |
| `08-db-backup.png` | Backup size and completion marker |
| `09-prestashop-storefront.png` | Public storefront |
| `10-prestashop-admin.png` | Admin dashboard with sensitive details hidden |

Only include screenshots you captured. Redact passwords, private keys, access tokens, account identifiers and sensitive admin URL details.

## Outstanding improvements

1. **Move the database to the private subnet.** Plan a controlled migration. Retain the backup, provision and validate a replacement database instance, then update and test the application connection. Do not claim the database is private until this is complete.
2. **Configure HTTPS.** A domain name is not currently available. Obtain a domain, point DNS to a stable public address (such as an Elastic IP), install a trusted TLS certificate and redirect HTTP to HTTPS.
3. **Test restoration.** Restore the SQL dump to an isolated test database or server and verify the tables and application data.
4. **Improve backup operations.** Schedule encrypted backups, define retention and keep copies separate from the database instance.
5. **Add monitoring and maintenance.** Configure suitable monitoring and alarms, review logs, and keep the OS, database and application updated.

## Key lessons

- A web application and database can run on separate EC2 instances and communicate over private VPC addresses.
- Security groups can reference another security group to restrict application-to-database traffic.
- MySQL account host restrictions add another access-control layer.
- `mysqldump --no-tablespaces` can avoid requiring the global `PROCESS` privilege when tablespace metadata is not needed in the dump.
- A successful database connection and completed dump are useful evidence, but a restore test is needed to validate recovery.
- A restrictive security group does not change a subnet's public/private routing classification.

## Conclusion

The core PrestaShop application was deployed on AWS using separate web and database EC2 instances. The storefront and administration dashboard were accessible, PrestaShop tables were created on the remote MySQL server, and a remote SQL query succeeded. A logical database backup was also generated and verified.

The database remains in the public subnet and HTTPS is not configured. These limitations are documented transparently, with recommended improvements for a more secure and production-ready deployment.

## Repository safety

Do not commit private keys, database passwords, AWS access keys, production configuration files containing secrets, or database backups to a public repository.

Suggested `.gitignore` entries:

```gitignore
.env
.env.*
*.pem
*.key
config/settings.inc.php
app/config/parameters.php
prestashop_db_backup.sql
prestashop_db_backup.sql.tmp
```

Review the repository contents before pushing. Do not upload production secrets or database backups.
