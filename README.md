**# Terraform AWS VPC Project**



This project creates and configures an AWS VPC with:



\- VPC

\- Public \& Private Subnets

\- Internet Gateway

\- NAT Gateway

\- Route Tables and Associations



**## 📂 Project Structure**

terraform-aws-vpc/

├── main.tf # Main Terraform configuration

├── variables.tf # Input variables

├── outputs.tf # Outputs after apply

├── README.md # Documentation

├── .gitignore # Ignore Terraform local files





---





---



**## 🚀 Resources Created**

\- VPC

\- Public Subnet

\- Private Subnet

\- Internet Gateway

\- NAT Gateway

\- Route Tables (Public \& Private)

\- Route Table Associations



---



\## ✅ **Prerequisites**

\- Terraform >= 1.12.0

\- AWS CLI installed \& configured with proper credentials

\- An active AWS account



---



\## ⚡ **How to Use**



1\. \*\*Clone the repository:\*\*

   ```bash

   git clone https://github.com/your-username/terraform-aws-vpc.git

   cd terraform-aws-vpc

Initialize Terraform:



**bash**

Copy

Edit

terraform init

Review the execution plan:



**bash**

Copy

Edit

terraform plan

Apply the configuration:



**bash**

Copy

Edit

terraform apply

Destroy resources when done:



**bash**

Copy

Edit

terraform destroy



📤 **Outputs**

After a successful apply, Terraform will output:



vpc\_id



public\_subnet\_id



private\_subnet\_id



nat\_gateway\_id



                                                                                                         👨‍💻 **Author**



                                                                                                         Sushil Bidhuri

