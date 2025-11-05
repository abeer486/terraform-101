Terraform basics

Terraform development loop: 
1. terraform init (done to initialize the project)
2. terraform plan
3. terraform apply

Core Components
1. Terraform & Backends
2. Providers - allows us to pass variables
3. Variables - inputs
4. Resources - things that get setup
5. Data Sources - you can query a resource to drive more operations (e.g., what subset should I use)
6. Modules - terraform code that is reusable, and specific to company. Like a function or a method code. 
7. Outputs - thing that are printed out or re-used as values downstream
8. State File - state information of the resources being created