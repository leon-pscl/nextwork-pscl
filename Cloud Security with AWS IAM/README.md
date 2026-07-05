<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Cloud Security with AWS IAM

**Project Link:** [View Project](http://nextwork.ai/projects/aws-security-iam)

**Author:** Ken Leonard Pascual  
**Email:** kenleonardpascual040604@gmail.com

---

![Image](http://nextwork.ai/radiant_teal_jolly_kangaroo/uploads/aws-security-iam_1c864649)

---

## Introducing Today's Project!

### Project overview

In this project, I will demonstrate using IAM to control access to our AWS resources. I'm doing this project to learn about how IAM can be used to create user accounts in AWS that have controlled access to the account's resources.

### Tools and concepts

Services I used were EC2 and IAM. Key concepts I learnt include using IAM to limit access to AWS resources in my account. 

### Project reflection

This project took me approximately one hour. The most challenging part was testing the created IAM account. It was most rewarding to successfully set up the IAM account as intended.

---

## Tags

### What I did in this step

In this step, I will launch Amazon EC2 instances to match increased traffic to a website.

### Understanding tags

Tags are used to label instances which can help in identifying resources, organization, cost allocation, and policy applications based on environment types.

### My tag configuration

The tag I’ve used on my EC2 instances is called Env, and I used the values 'production' and 'development' for their respective instances.

![Image](http://nextwork.ai/radiant_teal_jolly_kangaroo/uploads/aws-security-iam_2e0e5a5d)

---

## IAM Policies

### What I did in this step

In this step, I will create an IAM policy that gives access to the development instance because so that others can gain access to development resources only instead of gaining full access.

### Understanding IAM policies

IAM Policies are rules that determine who can do what with your AWS resources. It gives permissions to IAM users, groups, or roles, identifying what they can or can't do on certain resources, and when those rules kick in.

### The policy I set up

For this project, I’ve set up a policy using JSON

### Policy effect

I’ve created a policy that gives full EC2 permissions to resources that are tagged "Env: development", allows for describing any EC2 resource in the account, and blocks adding or removing tags on any resource.

### Understanding Effect, Action, and Resource

In a JSON policy, the Effect decides whether the statement grants or blocks permission, the Action specifies the API operations that the statement applies to, and the Resource is the specific AWS resource in which the action applies to.

---

## My JSON Policy

![Image](http://nextwork.ai/radiant_teal_jolly_kangaroo/uploads/aws-security-iam_1c864649)

---

## Account Alias

### What I did in this step

In this step, I will create an account alias to allow for a better login experience. 

### Understanding account aliases

An account alias is a name for the AWS account that can be used instead of an account ID to sign in to the AWS Management Console.

### Setting up my account alias

Creating an account alias took me less than 30 seconds. Now, my new AWS console sign-in URL is https://nextwork-alias-pascual.signin.aws.amazon.com/console

![Image](http://nextwork.ai/radiant_teal_jolly_kangaroo/uploads/aws-security-iam_0eb4439b)

---

## IAM Users and User Groups

### What I did in this step

In this step, I will set up a dedicated IAM user group and then set up a dedicated IAM user to allow for logging in as an IAM user in the account.

### Understanding user groups

IAM user groups are collections of IAM users. It allows for easier management of permissions for all the users in the group at the same time by attaching policies to the group rather than individual users.

### Attaching policies to user groups

I attached the policy I created to this user group, which means every IAM user who is a member of that group automatically inherits these permissions set by that policy.

### Understanding IAM users

IAM users are the people that will get access to the resources within the AWS account.

---

## Logging in as an IAM User

### Sharing sign-in details

The first way is to download a csv file containing the user credentials. Another way is by emailing the sign-in instructions. 

### Observations from the IAM user dashboard

Once I logged in as my IAM user, I noticed that there are some sections wherein I was denied access. This was because of the policy set earlier, which has determined the AWS resources that I can access in this IAM account.

![Image](http://nextwork.ai/radiant_teal_jolly_kangaroo/uploads/aws-security-iam_6f2ab446)

---

## Testing IAM Policies

### What I did in this step

In this step, I will test if the IAM user account works to confirm its access in the instances created earlier.

### Testing policy actions

I tested my JSON IAM policy by checking if I can use an IAM user account to stop an instance I'm not allowed to modify.

### Stopping the production instance

When I tried to stop the production instance but it failed to do so. This was because in this IAM user account, I'm not permitted to stop this instance.

![Image](http://nextwork.ai/radiant_teal_jolly_kangaroo/uploads/aws-security-iam_0e7a9d6a)

### Stopping the development instance

Next, when I tried to stop the development instance, it worked since under the policy applied to this IAM user account, I can gain access control to development resources, which included the development instance.

![Image](http://nextwork.ai/radiant_teal_jolly_kangaroo/uploads/aws-security-iam_1811801c)

---

## IAM Policy Simulator

To extend my project, I'm going to use the Policy Simulator to validate poilicies without affecting actual AWS resources.

### Understanding the IAM Policy Simulator

The IAM Policy Simulator is useful for testing how policy affects specific actions and resources.

### How I used the simulator

I set up a simulation for development. The results say that the intended action was denied, even though it shouldn't, so I had to specify the specific tag that applies to the development instance. 

![Image](http://nextwork.ai/radiant_teal_jolly_kangaroo/uploads/aws-security-iam_069d8a621)

---

---
