<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# Launch a Kubernetes Cluster

**Project Link:** [View Project](https://nextwork.ai/projects/aa8525df-82a0-5697-8721-a03b2db2c635)

**Author:** Ahmed Umar Rehman

---

### `Dec 8 11:16 AM` Signing in to the AWS Management Console

I opened the AWS Management Console login page and clicked sign in. Then I navigated to the console home dashboard in the eu-north-1 region.

### `Dec 8 11:19 AM` Reviewing IAM user permissions and access settings

I opened the IAM dashboard and navigated to the IAM users list. I selected the admin user profile to check assigned permissions and access settings, and returned to the comparison guide multiple times.

### `Dec 8 11:23 AM` Consulting AI about IAM permission errors

I opened ChatGPT and pasted the project context to ask about an IAM user error. I asked the AI assistant to identify which permissions to add or remove as the account reached its quota limit.

### `Dec 8 11:29 AM` Updating IAM policy permissions with AI guidance

I searched for the NextWork-EC2-Launch policy in the IAM console and opened its code editor. I pasted updated JSON policy code provided by the AI assistant and clicked save changes to create a new policy version.

### `Dec 8 11:41 AM` Adding instance profile permissions to the policy

I consulted the AI assistant and copied instance profile actions to update the IAM policy. I pasted the new permissions into the code editor and saved the policy changes.

### `Dec 8 12:09 PM` Adding CloudFormation permissions for the stack

I asked the AI assistant to identify missing CloudFormation permissions when stacks were not visible. I edited the IAM policy JSON code to add CloudFormation stack actions.

### `Dec 8 12:17 PM` Adding EKS cluster read permissions

I asked the AI assistant which policy to add when I could not see the EKS cluster. I pasted the EKS list and describe permissions into the policy code editor and saved the changes.

### `Dec 8 12:24 PM` Adding EKS access entry permissions

I encountered another error and asked the AI assistant which policy to add next. I pastedeks:ListAccessEntries into the policy code editor and saved the changes.

### `Dec 8 12:35 PM` Updating policy for stack deletion permissions

I asked the assistant for permissions required to delete the CloudFormation stack and avoid billing charges. I updated the IAM policy to include cloudformation:UpdateTerminationProtection and cloudformation:DeleteStack actions.

### `Dec 8 12:36 PM` Initiating deletion of the CloudFormation stack

I initiated the deletion of the CloudFormation stack for the EKS cluster. I asked the AI assistant to explain the deletion output message.
