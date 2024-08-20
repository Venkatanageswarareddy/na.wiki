Documenting the Process of Spinning Up Jenkins Compile Instances Manually Using Terraform (v0.12.31)
Overview
This document outlines the steps required to manually spin up Jenkins compile boxes (both Windows and Linux) using specific AMIs. The process involves using the vmer-terraform-jenkins-slaves GitLab repository, particularly the main-updt-2 branch. The main branch should not be used since the latest code changes are not yet pushed there.

Steps to Spin Up a Windows Compile Box
1. Update the vars.tf File
Navigate to the vars.tf file.
Add a new variable corresponding to the new Windows AMI.
Assign the Windows AMI to the new variable.
2. Modify the ec2-win.tf File
Open the ec2-win.tf file.
Copy the most recent module in this file and paste it below the existing modules.
Make the following changes in the newly copied module:
Module Name: Update the module name to a new, unique name.
ami-winserver Value: Set this to the new variable added in the vars.tf file.
jenkins_node_name: Assign a new node name.
node_secrete Value: Modify this value according to the new module name.
3. Ensure the Correct Terraform Version
Verify that Terraform version 0.12.31 is set using the command: tfenv list.
If the version is not set to 0.12.31, set it using: tfenv use 0.12.31.
4. Execute Targeted Terraform Commands
Initialize Terraform in a targeted approach:
arduino
Copy code
terraform init -target=module.winjenkins03 -target=module.winjenkins03.aws_instance.winserver
Plan the infrastructure changes:
arduino
Copy code
terraform plan -target=module.winjenkins03 -target=module.winjenkins03.aws_instance.winserver
Apply the changes to spin up the Windows instance:
arduino
Copy code
terraform apply -target=module.winjenkins03 -target=module.winjenkins03.aws_instance.winserver
5. Join the Instance to Jenkins Server
Connect to the newly created Windows instance via RDP.
Open the Task Scheduler on the Windows instance.
Run the Jenkins slaves task to join the instance to the Jenkins server.
Conclusion
Following these steps will allow you to manually spin up Windows compile instances using Terraform version 0.12.31. Ensure that all changes are made in the main-updt-2 branch of the vmer-terraform-jenkins-slaves repository to avoid conflicts with the main branch.