# AWS Secure VPC (Project 1)

A custom, two-Availability-Zone network on AWS with public and private subnets, built by hand in the AWS Console while studying for the AWS Certified Solutions Architect Associate (SAA-C03).

![Architecture diagram](architecture.svg)

## What I built
- A custom **VPC** (`project1-vpc`, `10.0.0.0/16`) in the `ap-southeast-2` (Sydney) Region
- **4 subnets** across 2 Availability Zones: 2 public and 2 private
- An **Internet Gateway** (`project1-igw`) attached to the VPC
- A **public route table** (`public-rt`) sending `0.0.0.0/0` to the Internet Gateway, linked to the two public subnets only
- **Auto-assign public IPv4** enabled on the public subnets only
- **Security groups:** `web-sg` (HTTP from anywhere) and `db-sg` (MySQL only from `web-sg`)
- A **test EC2 web server** (`t3.micro`, Amazon Linux 2023) in a public subnet, serving a simple web page set up with a user data script

## Design decisions (and why)
| Decision | Reason |
|---|---|
| Two Availability Zones | If one AZ fails, the other keeps working (high availability) |
| Public and private subnets | Internet-facing servers go in public subnets. Databases go in private subnets with no internet route |
| Separate public route table | Adding the internet route to the main route table would make every subnet public. The private subnets stay on the main route table, which has only the local route |
| `db-sg` allows only `web-sg` | The database accepts connections only from the web tier, never from the internet |
| `/24` subnets | 251 usable addresses each, enough for the project, and easy to read |
| `10.0.0.0/16` VPC range | Private range, does not overlap with the default VPC, and leaves room for more subnets |
| Outbound rules left at default | Simple for a learning project. Could be restricted for the database tier |

## Network layout
| Subnet | Type | Availability Zone | CIDR |
|---|---|---|---|
| Public-1a | Public | ap-southeast-2a | 10.0.1.0/24 |
| Public-2b | Public | ap-southeast-2b | 10.0.11.0/24 |
| Private-1a | Private | ap-southeast-2a | 10.0.12.0/24 |
| Private-2b | Private | ap-southeast-2b | 10.0.13.0/24 |

## Proof it works
| What | Screenshot |
|---|---|
| VPC | ![VPC](docs/01-vpc.png) |
| Subnets | ![Subnets](docs/02-subnets.png) |
| Public route table (2 subnets linked, private subnets use the main table) | ![Route table](docs/03-route-table.png) |
| Internet Gateway attached to the VPC | ![Internet Gateway](docs/03b-internet-gateway.png) |
| EC2 instance running, 3/3 status checks passed | ![Instance](docs/05-instance.png) |
| Web page loaded from the internet | ![Web page](docs/06-web-page.png) |
| Instance terminated after testing | ![Terminated](docs/07-terminated.png) |

## How I tested it
- Launched the instance in `Public-1a` with the `web-sg` security group and a user data script that installs Apache and creates a test page.
- Opened the instance's public IPv4 address in a browser over HTTP (port 80) and the test page loaded.
- Checked that only the two public subnets are linked to the route table that points to the Internet Gateway.

## Security notes
- No SSH access was opened, and no key pair was created.
- The database security group is not reachable from the internet.
- No credentials are stored in this repository, and AWS account numbers are hidden in the screenshots.

## Cost and cleanup
The EC2 instance was terminated after testing to avoid charges. The VPC, subnets, Internet Gateway, route table, and security groups are free to keep, so they stay for the next project.

## What I learned
*Draft, edit this in your own words before you publish.*

While creating the subnets I hit an error because two subnets had overlapping address ranges. I learned that every subnet needs its own `/24` block inside the VPC's `/16`, and that a subnet can live in only one Availability Zone. I also first put the HTTP rule in the outbound section of the security group instead of the inbound section, so nobody could have reached the server. Security groups are stateful and allow only, so the reply to an allowed request is permitted automatically. Finally, I saw that a subnet is public only because of its route table, not because of its name.

## Next steps
- Add a load balancer and Auto Scaling group (Project 2)
- Host the ApexIT static website on S3 with CloudFront (Project 3)
- Add an RDS database in the private subnets (Project 4)
- Rebuild the whole setup with Terraform
