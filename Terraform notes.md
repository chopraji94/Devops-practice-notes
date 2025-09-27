1\) Navigate to the directory /root/terraform-projects/HCL. There is a file present in this location.

What is the file extension used by this file?



List the file by using the ls command.



.tf



2.) What is the resource type specified in this file?



From the terminal, inspect it using tools like cat or text editors such as VI .

Alternatively, you can open this file on VS Code. So navigate to this directory and inspect the file.



Resource Type used is local\_file. The first value following the resource keyword in a resource block is the resource type. That is local\_file



3.) What is the resource name used for the local\_file resource in this configuration file?



The value following the resource type is the resource name, which in this case is games.



4.) What is the name of the provider for which we are creating this resource?



Inspect the resource type used. The value before the underscore \_ in the resource type is usually the provider.

In this case it is local.



5.) Which one of the below is not an example of an argument used within the resource block?



Inspect the arguments and values used within the resource block. The valid arguments filename and content.



6.) If you run a terraform plan now? Would it work?



No



7,) If you run a terraform plan now? Would it work?



Run: cd  /root/terraform-projects/HCL and then run terraform init to initialized the working directory.



8.) What was the version of the local provider plugin that was downloaded?



Inspect the output of the terraform init command.



9.) Now, try to run a terraform plan.



Did it print an execution plan as expected?



No



10.) Why did the command fail?



Inspect the error produced when the command was run.



If unsure, refer to the documentation. The documentation tab is available at the top right.



An argument called file does not exist for the local\_file resource. Refer to the documentation to know more about arguments.



11.) Which of the following is not a valid argument for the local\_file resource?



If unsure, refer to the documentation.



file



12.) Fix the argument in the configuration file and then run a terraform plan followed by terraform apply to create the local\_file resource called games.



Change the argument name from file to filename and then run terraform plan --> terraform apply



13.) We have now created our very first resource using Terraform! Next, let's work on updating the resource.



If you look at the output produced by the terraform plan and terraform apply commands closely, we can see that the file content is printed on the screen.



Since we do not want this to happen, we have updated the resource type.



What is the resource type that we have updated?



local\_sensitive\_file



14.) That's right, we have made use of the local\_sensitive\_file resource type to mask the contents of the file from the execution plan.



However, something is wrong. If we run terraform plan or terraform apply now we see an error!





Identify and fix the issue.

Remember, we don't want the content of the file to show up in the execution plan at all.



Delete the line containing the argument called sensitive\_content and then run terraform plan and then terraform apply to re-create the file.



15.) Finally, destroy this resource using terraform destroy.



From the directory /root/terraform-projects/HCL run terraform destroy and answer yes when prompted.



**---------------------------------------------------------------------------------------------------------------------------------------------------------**

**---------------------------------------------------------------------------------------------------------------------------------------------------------**



1.) We have a new configuration directory located at the path /root/terraform-projects/things-to-do. Inspect this directory and find out the number of providers initialized within this directory.



We have a new configuration directory located at the path /root/terraform-projects/things-to-do. Inspect this directory and find out the number of providers initialized within this directory.



2.) How about now? How many provider plugins are installed in this configuration directory?



Do the same checks as the previous question. A provider plugin should be downloaded now under the /root/terraform-projects/things-to-do directory.



3.) How many configuration files exist in the directory: /root/terraform-projects/things-to-do ?



1



4.) How many resources are configured in this configuration directory?



Count all the resource blocks used.



2



5.) What is the version of the plugin for the local provider that has been downloaded for this configuration?



Run terraform init and inspect the output or check the version of the plugin downloaded inside the .terraform/providers directory.





6.) Now, go ahead and create these resources using terraform!

Once done, the two files defined inside the resource blocks should be created with the correct file names and content.



Run terraform plan (optional) and then terraform apply in the directory /root/terraform-projects/things-to-do.

an we use multiple providers in the same configuration directory?

7.) How many resources are configured within this configuration directory?



Make sure to check all the .tf files.



There are two configuration files each containing a resource block. Hence we have two resources that are defined in this directory.



8.) What is the filename that will be created by the resource called cyberpunk?



Inspect the configuration file that has the resource called cyberpunk defined in it and check the value of the filename argument defined within this resource block.



9.) Create a new configuration file within the same directory called xbox.tf. This file should make use of the same local\_file resource type with the below requirements:





Resource Name: xbox



filename: /root/xbox.txt



content: Wouldn't mind an XBox either!



Solution for xbox.tf :-



resource "local\_file" "xbox" {

&nbsp; filename = "/root/xbox.txt"

&nbsp; content  = "Wouldn't mind an XBox either!"

}



10.) Now, navigate to the directory /root/terraform-projects/provider-a. We have downloaded a plugin in this directory. Identify the name and type of provider.



If the configuration files in this directory seem unfamiliar, do not worry, these are covered later in the course.



Run terraform init or inspect the .terraform directory. Also, make use of the documentation to determine the type of provider used.





11.) Now, navigate to the directory /root/terraform-projects/provider-b. We have downloaded a plugin in this directory. Identify the name and type of provider.



If the configuration files in this directory seem unfamiliar, do not worry, these are covered later in the course.



Run terraform init or inspect the .terraform directory. Also, make use of the documentation to determine the type of provider used.



**---------------------------------------------------------------------------------------------------------------------------------------------------------**

**---------------------------------------------------------------------------------------------------------------------------------------------------------**



1.) Can we use multiple providers in the same configuration directory?



Yes! we can use as many providers as needed within the same configuration.



2.) Please examine the new configuration directory located at /root/terraform-projects/multi-provider. Determine the number of providers that have been initialized within this directory.



Don't run the terraform init command yet!



Please verify the presence of the .terraform/providers directory within the path /root/terraform-projects/multi-provider.

If this directory is not present, it indicates that no provider plugins have been downloaded, resulting in a count of 0.

If the directory does exist, please proceed to count the total number of items (files or subdirectories) it contains to determine the total count of initialized provider plugins.



3.) How many plugins are available now in the same configuration directory?



You can go into the path /root/terraform-projects/multi-provider/.terraform/providers/registry.terraform.io/hashicorp/ and count the number of plugins installed.



4.) Navigate to the directory /root/terraform-projects/MPL.



Create a new Terraform configuration file named pet-name.tf with the following requirements:



local\_file Resource

Resource name: my-pet

filename: /root/pet-name

content: My pet is called finnegan!!

random\_pet Resource

Resource name: other-pet

length: 1

prefix: Mr

separator: .



Instructions:



Create a file named pet-name.tf that includes both resources as outlined above.

Navigate to the /root/terraform-projects/MPL directory and execute the following commands in sequence: terraform init, terraform plan, and then terraform apply to provision the resources.

Note:



Ensure that you use the exact resource names and attribute values as specified.

Confirm that the file is correctly named pet-name.tf.



Create a file named pet-name.tf with the following contents:

resource "local\_file" "my-pet" {

&nbsp;   filename = "/root/pet-name"

&nbsp;   content  = "My pet is called finnegan!!"

}



resource "random\_pet" "other-pet" {

&nbsp;   length   = 1

&nbsp;   prefix   = "Mr"

&nbsp;   separator = "."

}

Execute the Terraform workflow using the following commands:

terraform init

terraform plan

terraform apply



5.) Please change into the directory /root/terraform-projects/provider and examine the file cloud-provider.tf. What is the instance\_type configured for the resource type aws\_instance?



Don't worry if you are not familiar with the aws providers. We will cover it later on.



Please refer to the following resources for more information:



AWS Instance Documentation: Terraform AWS Instance



AWS EBS Volume Documentation: Terraform AWS EBS Volume



Ensure you familiarize yourself with these materials as part of the KodeKloud Lab scenario.



6.) What is the name of the resource configured with the resource type kubernetes\_namespace in kube.tf file within the same directory?



Please refer to the official documentation for the Terraform Kubernetes provider, specifically the section on the namespace resource. You can access it via the following link: Terraform Kubernetes Namespace Documentation.



7.) Please proceed to the directory path /root/terraform-projects/provider-a and create a configuration file named code.tf.



In this file, utilize the local\_file resource type to write a resource block that adheres to the following specifications:



Resource name: iac\_code

File name: /opt/practice

Content: Setting up infrastructure as code



When you are prepared, please execute only the terraform init command. We will execute the terraform apply command at a later stage.



Please create a file named code.tf with the following content:



resource "local\_file" "iac\_code" {

&nbsp;   filename = "/opt/practice"

&nbsp;   content  = "Setting up infrastructure as code"

}

Then, execute the command: terraform init.



8.) Whenever a resource for a provider that has not yet been utilized in the configuration directory is added, it is necessary to initialize the directory by executing the terraform init command.



Please proceed by running the terraform init command, followed by the terraform apply command.



**---------------------------------------------------------------------------------------------------------------------------------------------------------**

**---------------------------------------------------------------------------------------------------------------------------------------------------------**



1.) Which of the following is not a valid variable type?



item



2,) Which of the following is not a valid variable type?



array



3.) Navigate to the directory /root/terraform-projects/variables. Which type does the variable called number belong to?



bool



4.) Navigate to the directory /root/terraform-projects/variables. Which type does the variable called number belong to?



Use key matching.



key = slow



So here we fetch the value for the key called slow from the map as:



var.hard\_drive\["slow"]



5.) What is the index of the element called Female in the variable called gender?



Check the index of the element in the variable. 1



6.) What is the type of variable called users?



This variable is defined in the same variables.tf file. The type used is set(string).



7.) However, this variable has been defined incorrectly! Identify the mistake.



The element called jerry is repeated twice. Remember, a set cannot have duplicate elements.



8.) What is the value for the argument called content used in the resource block for the resource jedi?



Inspect the main.tf file.



9.) Now, let's update this resource and add variables instead. Use the default value declared in the variable called jedi.





This variable is a map. For the argument called content use the value of the key by the same name.

And, similarly, for the argument called filename use the value by the same name.





When ready, run terraform init, plan and apply to create this resource.



Variable called jedi is a map, so we have to use below syntax :-



resource "local\_file" "jedi" {

&nbsp;    filename = var.jedi\["filename"]

&nbsp;    content = var.jedi\["content"]

}



**---------------------------------------------------------------------------------------------------------------------------------------------------------**

**---------------------------------------------------------------------------------------------------------------------------------------------------------**



1.) How can we pass an input variable value to Terraform using an environment variable on the command line?



The correct way is to use the TF\_VAR\_ prefix when setting environment variables.



So the correct answer is:

export TF\_VAR\_<variable\_name>=<value>



2.) Which of the following has the highest priority when defining variable values in Terraform?



If unsure, Refer to the documentation. Documentation tab is available at the top right.



Explicit CLI flags -var or -var-file have the highest precedence, any value set here will override all .tfvars files, environment variables, or defaults.



Terraform loads variable values and files in the order they appear on the command line and the last one wins.



3.) Explicit CLI flags -var or -var-file have the highest precedence, any value set here will override all .tfvars files, environment variables, or defaults.



Terraform loads variable values and files in the order they appear on the command line and the last one wins.



The correct answer is:

terraform apply -var-file variables.tfvars



4.) Create a new file named variables.tf at location /root/terraform-projects/variables.



In variables.tf file, declare a variable called filename of type string.



a. Create a new file named variables.tf using command:



vim /root/terraform-projects/variables/variables.tf

b. Add the variable block



Inside variables.tf, write the following code:



variable "filename" {

&nbsp; type = string

}

OR



variable filename {

&nbsp; type = string

}

Explanation:



variable "filename" → declares the variable



type = string → ensures the value must be a string



No default value is set



c. Save the file and exit.



5.) If we run terraform apply with a -var command line flag as shown below, which value would be considered by terraform?



terraform apply -var filename=/root/tennis.txt



The value considered by Terraform when running terraform apply -var filename=/root/tennis.txt is /root/tennis.txt.



The -var flag in Terraform is used to pass variable values directly from the command line.



In the command terraform apply -var filename=/root/tennis.txt, filename is the variable name, and /root/tennis.txt is the value assigned to that variable.



Terraform will use this explicitly provided value for the filename variable during the apply operation, overriding any default values defined in variables.tf or other sources.



**---------------------------------------------------------------------------------------------------------------------------------------------------------**

**---------------------------------------------------------------------------------------------------------------------------------------------------------**



1.) What is the resource\_type of the resource that's currently defined in the main.tf file?



If unsure, refer to the documentation. Documentation tab is available at the top right panel.



The resource\_type used is time\_static from the provider called time.



2.) Which of the following attributes are exported by the time\_static resource?



If unsure, refer to the documentation. Documentation tab is available at the top right panel.



Attributes are value storing fields in resource, data source, or provider schemas. Every attribute has an associated value type, which describes the kind of data the attribute can hold. Attributes also can describe value plan modifiers (resources only) and value validators in addition to those defined by the value type.



Generally, attribute references are information related to the infrastructure we are configuring. We can obtain them only after our code is applied.



The following commands, when executed in sequence (after init), can display the attributes that will be exported:



terraform plan

Terraform used the selected providers to generate the

following execution plan. Resource actions are indicated with

the following symbols:

&nbsp; + create



Terraform will perform the following actions:



&nbsp; # time\_static.time\_update will be created

&nbsp; + resource "time\_static" "time\_update" {

&nbsp;     + day     = (known after apply)

&nbsp;     + hour    = (known after apply)

&nbsp;     + id      = (known after apply)

&nbsp;     + minute  = (known after apply)

&nbsp;     + month   = (known after apply)

&nbsp;     + rfc3339 = (known after apply)

&nbsp;     + second  = (known after apply)

&nbsp;     + unix    = (known after apply)

&nbsp;     + year    = (known after apply)

&nbsp;   }



Plan: 1 to add, 0 to change, 0 to destroy.



──────────────────────────────────────────────────────



Note: You didn't use the -out option to save this plan, so

Terraform can't guarantee to take exactly these actions if you

run "terraform apply" now.



The above command gives a preview of all the attributes that will be exported.



To view the attributes actually exported by the resource, run terraform apply followed by terraform show:



\# time\_static.time\_update:

resource "time\_static" "time\_update" {

&nbsp;   day     = 29

&nbsp;   hour    = 12

&nbsp;   id      = "2024-01-29T12:46:34Z"

&nbsp;   minute  = 46

&nbsp;   month   = 1

&nbsp;   rfc3339 = "2024-01-29T12:46:34Z"

&nbsp;   second  = 34

&nbsp;   unix    = 1706532394

&nbsp;   year    = 2024

}



The value of the attribute is only accessible after apply.



3.) How do we refer to the attribute called id using a reference expression?



The syntax of the reference is resource\_type.resource\_name.attribute.



4.) Now, update the main.tf file and add a new local\_file resource called time with the following requirements:



filename: /root/time.txt

content: Time stamp of this file is <id from time\_update resource>





Use a reference expression and interpolation.



When ready, run terraform init, plan and apply.



Solution for main.tf :-



resource "local\_file" "time" {

&nbsp; filename = "/root/time.txt"

&nbsp; content = "Time stamp of this file is ${time\_static.time\_update.id}"



&nbsp;}

&nbsp;resource "time\_static" "time\_update" {

}



5.) What is the attribute called id that is created for the local file resource called time?



Make use of the terraform show command and identify the attribute values.



terraform show => b1de16563c4a4938b72a813b4dd1adeebaec6425



**---------------------------------------------------------------------------------------------------------------------------------------------------------**

**---------------------------------------------------------------------------------------------------------------------------------------------------------**



1.) Which argument should be used to explicitly set dependencies for a resource?



depends\_on



2.) Resource A relies on another Resource B but doesn't access any of its attributes in its own arguments. What is this type of dependency called?



explicit dependency



3.) How do we make use of implicit dependency?



reference expressions



4.) In the configuration directory /root/terraform-projects/key-generator, create a file called key.tf with the following specifications:





Resource Type: tls\_private\_key



Resource Name: pvtkey



algorithm: RSA



rsa\_bits: 4096





When ready, run terraform init, plan and apply.



If unsure, refer to the documentation.



Solution for key.tf :-



resource "tls\_private\_key" "pvtkey" {

&nbsp; algorithm = "RSA"

&nbsp; rsa\_bits  = 4096

}



5.) Now, let's use the private key created by this resource in another resource of type local file. Update the key.tf file with the requirements:





Resource Name: key\_details



File Name: /root/key.txt



Content: use a reference expression to use the attribute called private\_key\_pem of the pvtkey resource.





When ready, run terraform init, plan and apply.



Solution for key.tf :-



resource "tls\_private\_key" "pvtkey" {

&nbsp; algorithm = "RSA"

&nbsp; rsa\_bits  = 4096

}



resource "local\_file" "key\_details" {

&nbsp; content  = tls\_private\_key.pvtkey.private\_key\_pem

&nbsp; filename = "/root/key.txt"

}



6.) Within this directory, create two local\_file type resources in main.tf file.





Resource 1:



Resource Name: whale



File Name: /root/whale



content: whale





Resource 2:



Resource Name: krill



File Name: /root/krill



content: krill





Resource called whale should depend on krill but do not use reference expressions.





When ready, run terraform init, plan and apply.



Solution for main.tf :-



resource "local\_file" "whale" {

&nbsp; filename   = "/root/whale"

&nbsp; content    = "whale"

&nbsp; depends\_on = \[local\_file.krill]

}

resource "local\_file" "krill" {

&nbsp; filename = "/root/krill"

&nbsp; content  = "krill"

}



**---------------------------------------------------------------------------------------------------------------------------------------------------------**

**---------------------------------------------------------------------------------------------------------------------------------------------------------**

1.) The state file is created within the configuration directory.

The state file is created within the configuration directory.

2.) Which option should we use to disable state?

The state file is not optional!

3.) Which format is the state file stored in by default?

The state file is a JSON document.

4.) Which of the following commands does NOT refresh the state?

The terraform init command does not use the state file.

5.) What is the name of the state file that is created by default?

terraform.tfstate

6.) Navigate to the configuration directory /root/terraform-projects/project-flash we have created a few configuration files here. The directory has been initialized and the provider plugins downloaded inside the .terraform directory. However, there is no terraform.tfstate file created. Why is that?

terraform init command does not create a state file. For a state file to be created, you must run terraform apply must be run at least once.

**---------------------------------------------------------------------------------------------------------------------------------------------------------**

**---------------------------------------------------------------------------------------------------------------------------------------------------------**

1.) Which command can be used to create a visual representation of our terraform resources?

terraform graph

2.) We have created a configuration directory at /root/terraform-projects/project-shazam.
The configuration file inside is intended to generate an RSA private key and then a Certificate Signing Request (CSR) using that key.

However, the configuration contains an error related to the arguments used in the resource block.
Use the terraform validate command to identify and fix the syntax or argument-related issues.


Note: You do not need to run terraform plan or terraform apply at this stage. The task is only to ensure that terraform validate passes successfully.

The argument named dsa_bits in the resource block for creating the private key is incorrect. For the RSA algorithm, the appropriate argument to use is rsa_bits.

Please refer to the documentation for a comprehensive overview of the resource arguments.

3.) Inspect the main.tf configuration file and correct the issue that caused terraform apply to fail.


Once the correction is made, run terraform plan to review the execution plan, and then use terraform apply to provision the resources.

The value assigned to rsa_bits is too small to generate a valid certificate signing request.
Update the rsa_bits value to at least 2048 to meet the minimum required key length.

4.) Format the main.tf file to follow the standard Terraform style conventions.

Use the appropriate command to rewrite the file into canonical format.

terraform fmt

5.) In the context of these Terraform labs, we have utilized various providers. However, what exactly are providers?

Plugins

6.) Which of the following is a valid sub-command of the terraform providers command?

mirror

7.) A new configuration directory, /root/terraform-projects/provider, has been created. We have already executed the terraform init command.

Now, please verify the provider plugins that have been downloaded using the command line utility, rather than examining the .terraform directory. After completing this verification, select the appropriate option.

Execute the terraform providers command to view the available options.

**---------------------------------------------------------------------------------------------------------------------------------------------------------**

**---------------------------------------------------------------------------------------------------------------------------------------------------------**

1.) We have a directory created called /root/terraform-projects/project-mysterio. The main.tf file already has a couple of resource blocks.

Which resource types do they use?

local_file, random_string

2.) We have modified the resource configuration again. Run a terraform plan now. What would happen?

both resources will be replaced

3.) Why is the string resource being re-created?

Please examine the line in the terraform plan output that states forces replacement.

All resources associated with the random provider can be recreated by utilizing a map type argument known as keepers. Modifying the value of this argument will necessitate the recreation of the resource.

This argument accepts arbitrary key/value pairs. In the current example, it is configured with a key named length, which has been updated from a value of 10 to 12 in the variables.tf file.

Executing a terraform apply at this time will result in the destruction of the existing random_string resource, followed by the creation of a new resource with a length of 12 characters.

4.) Let's change the order in which the resource called string is recreated. Update the configuration so that when applied, a new random string is created first before the old one is destroyed.


After updating the configuration, please ensure you execute terraform apply to implement the changes.

Update the main.tfas shown:

resource "local_file" "file" {
    filename = var.filename
    file_permission =  var.permission
    content = random_string.string.id

}

resource "random_string" "string" {
    length = var.length
    keepers = {
        length = var.length
    }  
    lifecycle {
        create_before_destroy =  true
    }

}
Apply the config using terraform apply.

5.) The resource block for the file resource has been updated. This modification will require the resource to be recreated during the next apply. Before proceeding, please add a lifecycle rule of create_before_destroy to this resource block.

Once you have made the necessary changes, apply the updates by executing terraform apply.


Important: After adding the lifecycle rule, please run the apply command only once. We will explore the reasons for this shortly.

The main.tf file should be:

resource "local_file" "file" {
    filename = var.filename
    file_permission =  var.permission
    content = "This is a random string - ${random_string.string.id}"
    lifecycle {
        create_before_destroy =  true
    }

}

resource "random_string" "string" {
    length = var.length
    keepers = {
        length = var.length
    }
    lifecycle {
        create_before_destroy =  true
    }

}
Apply the config using terraform apply.

6.) We have successfully removed the resources that were created in this configuration directory and updated the main.tf file.

The file now includes only a single random_pet resource named super_pet.

A new pet id will be generated when certain input variables change following the initial apply. Please utilize the terraform plan command with different variable values to determine the conditions under which a new pet id will be created.

Under which circumstances will a new pet id be created?

First, run terraform apply to create the initial resource. Then, using terraform plan with different variable values will show when a new pet id will be created due to changes in the variables, but the new pet id will actually be created only when you run terraform apply again.

7.) Now, update the configuration so that the resource super_pet is not destroyed under any circumstances with a terraform destroy or terraform apply command.

please apply the updated configuration first.

Add the lifecycle rule in the main.tf as shown:

resource "random_pet" "super_pet" {
    length = var.length
    prefix = var.prefix
    lifecycle {
      prevent_destroy = true
    }
}
Run the Command to apply the changes : terraform apply

**---------------------------------------------------------------------------------------------------------------------------------------------------------**

**---------------------------------------------------------------------------------------------------------------------------------------------------------**

1.) A data source once created, can be used to create, update, and destroy infrastructure?

True or False?

False

2.) A data source can be created using the data block.

True or False?

True

3.) A new configuration directory has been created at /root/terraform-projects/project-lexcorp. A data source block is defined in the main.tf file to read the contents of an existing file.

There is also an output variable that uses reference expression to print the file content using this data source. However, there is something wrong!


Troubleshoot and fix the issue.


When ready, run terraform init, plan and apply to create the datasource. The configuration should print the output variable correctly.

Solution for main.tf :-

output "os-version" {
  value = data.local_file.os.content
}
data "local_file" "os" {
  filename = "/etc/os-release"
}

4.) We have now created a new configuration file called ebs.tf within the same configuration directory we have been working on.

What is the resource type that we are working with here?

aws_ebs_volume

5.) Once this data source is created, how do we fetch the Volume Id for the resource that is created in AWS?

You may have to look up the documentation for this one. Documentation tab is available at the top right.

volume_id

6.) Another file called s3.tf has now been created. It too has a data source that will be used to read data of an existing s3 bucket.

However, there is a mistake in the argument used. What is wrong here?


You may have to look up the documentation for this one. Documentation tab is available at the top right.

The argument should be bucket not bucket_name.

**---------------------------------------------------------------------------------------------------------------------------------------------------------**

**---------------------------------------------------------------------------------------------------------------------------------------------------------**

1.) Now, please add a count argument to create 3 instances of this resource.


When ready, run terraform init, plan and apply

resource "local_sensitive_file" "name" {
    filename = "/root/user-data"
    content = "password: S3cr3tP@ssw0rd"
    count = 3
}

2.) The resource local_sensitive_file.name is now created as:

list

3.) How many files were actually created when apply was run?

1

4.) Use a list variable with count to generate multiple resources

We’ve created a variables.tf file in the same directory, which contains a list variable called users.

Now, update the main.tf file to use this list for the filename argument inside the resource block.


Instructions:

Use the count meta-argument to create one resource for each element in the list.
Do not hardcode the filenames.
Use the content variable for the content argument.

5.) Create multiple resources using for_each instead of count

Let’s repeat the same exercise — but this time, you’ll use the for_each meta-argument to create the files dynamically.

Instructions:

Do not use any hard-coded values.
Use the list variable users to loop through the values.
Assign the value of content to the content argument inside your resource block.

When ready, run terraform init, plan and apply.

resource "local_sensitive_file" "name" {
    filename = each.value
    for_each = toset(var.fileName)
    content = var.content
}

**---------------------------------------------------------------------------------------------------------------------------------------------------------**

**---------------------------------------------------------------------------------------------------------------------------------------------------------**

1.) First, please explore the configuration of the AWS CLI. What is the exact version of the CLI that is installed on the iac-server?

Run: aws --version

2.) Which command should be used to interact with Identity and Access Management (IAM) in AWS using the AWS CLI?

AWS CLI uses specific service namespaces for different AWS services.
For IAM, the namespace used in CLI commands is:
iam
You can discover such namespaces using:
aws help
or
aws help | grep -i iam

3.) Which subcommand under iam can be utilized to list all users created in AWS?

Run: aws iam help | grep -i list-users

4.) Create a new user called mary using the AWS CLI.

Use the following syntax to create the user: aws --endpoint http://aws:4566 iam create-user --user-name mary

5.) Please inspect the newly created user, mary, and determine its ARN (Amazon Resource Name).

"Arn": "arn:aws:iam::000000000000:user/mary

6.) What is the default region that has been configured for use with the AWS CLI?

You can find the default region in the AWS CLI configuration file: cat /root/.aws/config

7.) What is the aws_access_key_id used in the configuration?

cat /root/.aws/credentials

8.) Now that we have created several users, the next step is to grant them the necessary privileges.

Let us begin with user mary. Please grant her full administrator access by utilizing the policy named AdministratorAccess.

To utilize the subcommand attach-user-policy, execute the following command:

aws --endpoint http://aws:4566 iam attach-user-policy --user-name mary --policy-arn arn:aws:iam::aws:policy/AdministratorAccess

9.) jack and jill are developers who are part of a project titled project-sapphire. Please create a new IAM Group named project-sapphire-developers.

Create a group using the following command: aws --endpoint http://aws:4566 iam create-group --group-name project-sapphire-developers

10.) Add the IAM users jack and jill (who are developers) to the IAM group named project-sapphire-developers.

Use the AWS CLI subcommand add-user-to-group to assign users to the group.

Run each command separately like this:

aws --endpoint http://aws:4566 iam add-user-to-group --user-name jack --group-name project-sapphire-developers

aws --endpoint http://aws:4566 iam add-user-to-group --user-name jill --group-name project-sapphire-developers

11.) Get attached policies to a aws iam group

aws iam list-attached-group-policies --group-name project-sapphire-developers --endpoint http:/
/aws:4566

12.) Both jack and jill need full access to EC2 services.


To grant them this access, attach the following AWS-managed policy to their IAM group project-sapphire-developers:

arn:aws:iam::aws:policy/AmazonEC2FullAccess
Use the following command to attach the policy to the group:
aws --endpoint http://aws:4566 iam attach-group-policy \
  --group-name project-sapphire-developers \
  --policy-arn arn:aws:iam::aws:policy/AmazonEC2FullAccess

**---------------------------------------------------------------------------------------------------------------------------------------------------------**

**---------------------------------------------------------------------------------------------------------------------------------------------------------**

1.) To begin, create an IAM User named mary using Terraform. In the configuration directory located at /root/terraform-projects/IAM, create a file named iam-user.tf with the following specifications:

Resource Type: aws_iam_user
Resource Name: users
Name: mary

After creating the file, please execute the command terraform init.

Create a file named iam-user.tf in the /root/terraform-projects/IAM directory and include the following content:

resource "aws_iam_user" "users" {
    name = "mary"
}
After creating the file, execute the command:
terraform init

2.) Create a new file named provider.tf. Within this file, add a provider block for aws. Inside this block, include a single argument called region and set its value to ca-central-1.

provider "aws" {
     region = "ca-central-1"
}

3.) What is the name of the variable that has been added to the variables.tf file?

Check the variables.tf file. The name is project-sapphire-users

4.) Now, update the iam-user.tf file to use the count meta-argument to loop through the project-sapphire-users variable and create all the users in the list.

You may want to use the length function to get the length of the list while defining the count.


After updating the file, run the following commands to apply your configuration if working directory is already initalized:

Update the iam-user.tf with contents as below:

resource "aws_iam_user" "users" {
     name = var.project-sapphire-users[count.index]
     count = length(var.project-sapphire-users)
}
Run Command: terraform apply

**---------------------------------------------------------------------------------------------------------------------------------------------------------**

**---------------------------------------------------------------------------------------------------------------------------------------------------------**

1.) To begin, create an IAM User named mary using Terraform. In the configuration directory located at /root/terraform-projects/IAM, create a file named iam-user.tf with the following specifications:

Resource Type: aws_iam_user
Resource Name: users
Name: mary

After creating the file, please execute the command terraform init.

Create a file named iam-user.tf in the /root/terraform-projects/IAM directory and include the following content:

resource "aws_iam_user" "users" {
    name = "mary"
}
After creating the file, execute the command:
terraform init

2.) Create a new file named provider.tf. Within this file, add a provider block for aws. Inside this block, include a single argument called region and set its value to ca-central-1.


Note: There is no need to execute a terraform plan or apply at this stage.

Create a file provider.tf in the working directory with contents below:

provider "aws" {
     region = "ca-central-1"
}

3.) Now, Execute a terraform plan command followed by a terraform apply command in the initialized working directory.

provider "aws" {
  region                      = "us-east-1"
  skip_credentials_validation = true
  skip_requesting_account_id  = true

  endpoints {
    iam                       = "http://aws:4566"
  }
}

4.) Now, update the iam-user.tf file to use the count meta-argument to loop through the project-sapphire-users variable and create all the users in the list.

You may want to use the length function to get the length of the list while defining the count.


After updating the file, run the following commands to apply your configuration if working directory is already initalized:

terraform apply

Note: These commands may take a few minutes to complete, especially when using the mocking framework. Please wait for the commands to complete before proceeding.

Update the iam-user.tf with contents as below:

resource "aws_iam_user" "users" {
     name = var.project-sapphire-users[count.index]
     count = length(var.project-sapphire-users)
}
Run Command: terraform apply

**---------------------------------------------------------------------------------------------------------------------------------------------------------**

**---------------------------------------------------------------------------------------------------------------------------------------------------------**

1.) There is a resource block configured in the main.tf file in this configuration directory. What is the resource name that will be provisioned when we run terraform apply?

Inspect the resource block. The name of the resource is marvel-cinematic-universe.

2.) What is the current state of this configuration directory?

Run terraform plan and inspect the execution plan - It should not show any changes to apply.
Inspect the directory. It has already been initialized at least once as there is a .terraform directory with the aws plugin.
There is also a state file stored in the same directory which implies that we have run terraform apply at least once.

3.) What is the name of the s3 bucket that has been created by this configuration?

Inspect the resource block or run terraform show inside this configuration directory and inspect the attributes.
The latter is a better way as the terraform show command to queries the current state.

4.) What is the DNS domain name that is created for this bucket?

Run terraform show inside this configuration directory and inspect the attribute called bucket_domain_name.

5.) Create a aws bucket  with terrafom

resource "aws_s3_bucket" "dc_bucket" {
  bucket = "dc-is-better-than-marvel"
}

6.) Let's do that now and upload this image to the s3 bucket! Update the main.tf file with the following specifications:

Bucket: pixar-studios-2020
Key: woody.jpg
Source: /root/woody.jpg
Use object (resource) Name: upload

Once ready, proceed to run terraform init, plan and apply.

Solution for main.tf :-

resource "aws_s3_object" "upload" {
  bucket = "pixar-studios-2020"
  key    = "woody.jpg"
  source = "/root/woody.jpg"
}

w

1.) Let's fix that now! Update the main.tf file so that it uses an attribute for the Primary/Hash Key.
Note that the UserId should be a number.


Once ready, run a terraform init, plan and apply.

The solution to update main.tf is provided below:

resource "aws_dynamodb_table" "project_sapphire_user_data" {
  name           = "userdata"
  billing_mode   = "PAY_PER_REQUEST"
  hash_key       = "UserId"

  attribute {
    name = "UserId"
    type = "N"
  }
}

2.) Now, let's add an item to this table called inventory. Use the following specifications and update the main.tf file:


Resource Name: upload

Table = Use reference expression to the table called inventory

Hash Key = Use reference expression to use the primary key used by the table inventory


Use the below data for item:

{

"AssetID": {"N": "1"},

"AssetName": {"S": "printer"},

"age": {"N": "5"},

"Hardware": {"B": "true" }

}


when ready, run terraform init, plan and apply

The updated solution file:

resource "aws_dynamodb_table" "project_sapphire_inventory" {
  name           = "inventory"
  billing_mode   = "PAY_PER_REQUEST"
  hash_key       = "AssetID"

  attribute {
    name = "AssetID"
    type = "N"
  }
  attribute {
    name = "AssetName"
    type = "S"
  }
  attribute {
    name = "age"
    type = "N"
  }
  attribute {
    name = "Hardware"
    type = "B"
  }
  global_secondary_index {
    name             = "AssetName"
    hash_key         = "AssetName"
    projection_type    = "ALL"

  }
  global_secondary_index {
    name             = "age"
    hash_key         = "age"
    projection_type    = "ALL"

  }
  global_secondary_index {
    name             = "Hardware"
    hash_key         = "Hardware"
    projection_type    = "ALL"

  }
}
resource "aws_dynamodb_table_item" "upload" {
  table_name = aws_dynamodb_table.project_sapphire_inventory.name
  hash_key   = aws_dynamodb_table.project_sapphire_inventory.hash_key
  item = <<EOF
 {
  "AssetID": {"N": "1"},
  "AssetName": {"S": "printer"},
  "age": {"N": "5"},
  "Hardware": {"B": "true" }
}
EOF
}

**---------------------------------------------------------------------------------------------------------------------------------------------------------**

**---------------------------------------------------------------------------------------------------------------------------------------------------------**

1.) First, create a simple configuration to create a local_file resource within the directory called RemoteState. The resource block should be created inside the main.tf file. Follow the below specifications for provisioning this resource:

Resource Name: state

filename: /root/<variable  local-state>

content: "This configuration uses <variable  local-state> state"


Use the variable called local-state in the variables.tf file which is already created for you and make use of variable interpolation syntax ${..}.

Once the configuration is ready, run a terraform init, plan and apply.

Solution for main.tf :-

resource "local_file" "state" {
  filename = "/root/${var.local-state}"
  content  = "This configuration uses ${var.local-state} state"

}

2.) Before we add the configuration for the s3 backend, let's first change the local file resource. Change the variable used to remote-state instead of local-state.


Once done, run terraform plan and apply.

Solution for main.tf :-

resource "local_file" "state" {
  filename = "/root/${var.remote-state}"
  content  = "This configuration uses ${var.remote-state} state"

}

3.) Great! Now, let us configure the remote backend with s3. Add a terraform block in a new file called terraform.tf with the following arguments:


bucket: remote-state

key: terraform.tfstate

region: us-east-1


Do not run terraform init yet! Since we are making use of minio we also have to add a couple of additional arguments to get this to work!
We will do that in the next step. When using the regular s3 service from AWS the above arguments should be sufficient to configure remote state.


Backend configuration for terraform.tf :-

terraform {
  backend "s3" {
    key = "terraform.tfstate"
    region = "us-east-1"
    bucket = "remote-state"

  }
}

**---------------------------------------------------------------------------------------------------------------------------------------------------------**

**---------------------------------------------------------------------------------------------------------------------------------------------------------**

1.) Which command would you use to show the attributes of the resource called classics stored in the terraform state?

terraform state show local_file.classics

2.) We no longer wish to manage the file located at /root/anime/hall-of-fame.txt by Terraform. Remove the resource responsible for this file completely from the management of terraform.

terraform state rm local_file.hall_of_fame

3.) Within this configuration the terraform state commands are working (Try it!) but there is no terraform.tfstate file present!

What is the reason for this behavior?

We are making use of a remote state in this configuration. Check out the remote s3 backend configuration in the terraform.tf file

3.) Rename the resource from super_pet_1 to ultra_pet.


Change the name in the main.tf file as well as the state.

Change the name in the main.tf and also run terraform state mv random_pet.super_pet_1 random_pet.ultra_pet.

**---------------------------------------------------------------------------------------------------------------------------------------------------------**

**---------------------------------------------------------------------------------------------------------------------------------------------------------**

1.) Navigate to the directory /root/terraform-projects/project-cerberus. We have an empty main.tf file in this directory.
Using this configuration file write a resource block to provision a simple EC2 instance with the following specifications:


Resource Name: cerberus

AMI: ami-06178cf087598769c, use variable named ami

region: eu-west-2, use variable named region

Instance Type: m5.large, use variable named instance_type


Once ready, run terraform init, plan and apply to provision this EC2 instance.


provider "aws" {
  region = "m5.large"
}

resource "aws_instance" "cerberus" {
  ami = "ami-06178cf087598769c"
  instance_type = "m5.large"
}

2.) A new SSH key pair has been created in the directory /root/terraform-projects/project-cerberus/.ssh.

The private key is called cerberus and the public key is called cerberus.pub


Using the public key, create a new key-pair in AWS with the following specifications:

Resource Name: cerberus-key

key_name: cerberus

Use the file functions to read the public key cerberus.pub


When ready, run a terrafom plan and apply to create this key pair.


If unsure, refer to the documentation to create a key-pair. Documentation tab is available at the top right.

variable "region" {
  default = "eu-west-2"
}

resource "aws_instance" "cerberus" {
  ami = "ami-06178cf087598769c"
  instance_type = "m5.large"
}

resource "aws_key_pair" "cerberus-key" {
  key_name = "cerberus"
  public_key = file("/root/terraform-projects/project-cerberus/.ssh/cerberus.pub")
}

3.) Let us now configure the cerberus resource to make use of this key. Update the resource block to make use of the key called cerberus.


Once the configuration is updated, run a terraform plan and terraform apply. This will trigger the replacement of the instance with the new one having the key-pair created in our previous step.

variable "region" {
  default = "eu-west-2"
}

resource "aws_instance" "cerberus" {
  ami = "ami-06178cf087598769c"
  instance_type = "m5.large"
  key_name = "cerberus"
}

resource "aws_key_pair" "cerberus-key" {
  key_name = "cerberus"
  public_key = file("/root/terraform-projects/project-cerberus/.ssh/cerberus.pub")
}

4.) Let us now install nginx with EC2 instance. To do this, let's make use of the user_data argument.

Using the file function again or by making use of the heredoc syntax, use the script called install-nginx.sh as the value for the user_data argument.


Do not run terraform apply yet!

variable "region" {
  default = "eu-west-2"
}

resource "aws_instance" "cerberus" {
  ami = "ami-06178cf087598769c"
  instance_type = "m5.large"
  key_name = "cerberus"
  user_data = file("./install-nginx.sh")
}

resource "aws_key_pair" "cerberus-key" {
  key_name = "cerberus"
  public_key = file("/root/terraform-projects/project-cerberus/.ssh/cerberus.pub")
}

5.) What will happen if we run terraform apply now?

The instance will be modified due to the change in user_data.

6.) We use the public IPv4 address to access this server. However, when this server is rebooted or recreated, this IP address would change.

To fix this, let's create an Elastic IP Address.

An Elastic IP address is a static IPv4 address which does not change over time.


Create an Elastic IP resource with the following specifications:

Resource Name: eip
vpc: true
instance: id of the EC2 instance created for resource cerberus (use a reference expression)
create a local-exec provisioner for the eip resource and use it to print the attribute called public_dns to a file /root/cerberus_public_dns.txt on the iac-server.

If unsure, refer to the documentation. Documentation tab is available at the top right.

variable "region" {
  default = "eu-west-2"
}
Run: export TF_LOG=ERROR and export TF_LOG_PATH=/tmp/ProjectA.log

Then run command such as terraform init; terraform apply inside the directory called /root/terraform-projects/ProjectA
resource "aws_instance" "cerberus" {
  ami = "ami-06178cf087598769c"
  instance_type = "m5.large"
  key_name = "cerberus"
  user_data = file("./install-nginx.sh")
}

resource "aws_key_pair" "cerberus-key" {
  key_name = "cerberus"
  public_key = file("/root/terraform-projects/project-cerberus/.ssh/cerberus.pub")
}

resource "aws_eip" "eip" {
  vpc = true
  instance = aws_instance.cerberus.id
  provisioner "local-exec" {
    command = "echo ${aws_eip.eip.public_dns} >> /root/cerberus_public_dns.txt" 
  }
}

**---------------------------------------------------------------------------------------------------------------------------------------------------------**

**---------------------------------------------------------------------------------------------------------------------------------------------------------**

1.) Which environment variable should be used to export the logs to a specific path?

If unsure, refer to the documentation. Documentation tab is available at the top right.

TF_LOG_PATH

2.) We have a configuration directory called /root/terraform-projects/ProjectA. Enable logging with the log level set to ERROR and then export the logs the path /tmp/ProjectA.log.


Once the environment variables are set, run a terraform init and apply.

It's OK if this results in an error. Do not change any configuration files before you export the logs!

Run: export TF_LOG=ERROR and export TF_LOG_PATH=/tmp/ProjectA.log

Then run command such as terraform init; terraform apply inside the directory called /root/terraform-projects/ProjectA

3.) Why is the resource called ProjectB being replaced?

Run terraform plan and inspect the output. A taint was set on this resource.

Warning: taint command is deprecated. For Terraform v0.15.2 and later, we recommend using the -replace option with terraform apply instead.

4.) Untaint the resource called ProjectB so that the resource is not replaced any more.


The resource is currently tainted.

terraform untaint aws_instance.ProjectB

5.) We have another EC2 instance created called jade-mw using the AWS CLI.

Using the AWS CLI inspect this EC2 instance and find the ID that is created by it.

Here are some of the specifications of this EC2 Instance:

AMI: ami-082b3eca746b12a89

Instance Type: t2.large

Key Name: jade

Remember the syntax to use the AWS CLI: aws command sub-command options

Also make sure to pass in the --endpoint http://aws:4566 (As we are using the AWS test framework. This is not required to interact with actual EC2 instances)

Run the command: aws ec2 describe-instances --endpoint http://aws:4566

Alternatively to just get the id of the EC2 created with this AMI and Instance Type, use filters and jq tool to filter the data: -

aws ec2 describe-instances --endpoint http://aws:4566  --filters "Name=image-id,Values=ami-082b3eca746b12a89" | jq -r '.Reservations[].Instances[].InstanceId'

6.) Let's manage this instance called jade-mw with Terraform! First, create an empty resource block for this instance in the main.tf file in the configuration directory /root/terraform-projects/project-jade

Use jade-mw as the resource name.


We will fill in the arguments for this block later.

The updated config file should be:

resource "aws_instance" "ruby" {
  ami           = var.ami
  instance_type = var.instance_type
  for_each      = var.name
  key_name      = var.key_name
  tags = {
    Name = each.value
  }
}
output "instances" {
 value = aws_instance.ruby
}
resource "aws_instance" "jade-mw" {

}

**---------------------------------------------------------------------------------------------------------------------------------------------------------**

**---------------------------------------------------------------------------------------------------------------------------------------------------------**

1.) Now, update this module block that will allow it to create an IAM User called max. Adhere to the following requirements:

Only use the module block in the main.tf file, do not add a separate resource block.
Module Name - iam_iam-user
Only add the single required argument at this time.


The provider.tf and variables.tf files have been added to this configuration directory now.

When ready, run a terraform init and plan. You don't have to provision the resources at this moment but you can try should you wish to!

The solution is provided below:

Update the main.tf file:

module "iam_iam-user" {
  source  = "terraform-aws-modules/iam/aws//modules/iam-user"
  version = "5.28.0"
  # insert the 1 required variable here
  name = "max"
}

2.) We only want to create the IAM User. Update the module block to only allow create_user. Disable create_iam_access_key and create_iam_user_login_profile.


When ready, run the terraform workflow to create the resources.

module "iam_iam-user" {
  name = "max"
  source  = "terraform-aws-modules/iam/aws//modules/iam-user"
  version = "5.28.0"
  # insert the 1 required variable here
  create_iam_access_key = false
  create_iam_user_login_profile = false
}

3.) This variable contains the developers' names for project-sonic with the names separated by a :.
Using this variable and the count meta-argument, create IAM users for all developers. Write the resource block and name it as a cloud in the main.tf file.


Convert this variable from a string to a list.
Do not change the variable defined in variables.tf.


When ready, create the users by running a terraform init, plan, apply

resource "aws_iam_user" "cloud" {
  name = split(":",var.cloud_users)[count.index]
  count = length(split(":",var.cloud_users))
}

4.) We have now, updated the main.tf in this configuration directory and added a new resource block to create a S3 bucket called sonic-media.

Create an additional resource called upload_sonic_media to upload the files listed in the variable called media to this bucket.

Use the following specifications:

Use the for_each meta-argument to upload all the elements of the media variable.
bucket: Use reference expression to the bucket sonic-media.
source: Each element in the variable called media.
key: Should be the name of the files being uploaded (minus the /media/). For an example, eggman.jpg, shadow.jpg e.t.c.

Do not alter the variables!
When ready, run terraform apply to create the bucket and upload the items.

resource "aws_iam_user" "cloud" {
     name = split(":",var.cloud_users)[count.index]
     count = length(split(":",var.cloud_users))
  
}
resource "aws_s3_bucket" "sonic_media" {
     bucket = var.bucket
    
}

resource "aws_s3_object" "upload_sonic_media" {
    bucket = aws_s3_bucket.sonic_media.id
     key =  substr(each.value, 7, 20)
     source = each.value
     for_each = var.media 
}

5.) Create an EC2 Instance with the resource name mario_servers.

Use the following specifications:

AMI: Use variable called ami.

When working with workspaces, terraform creates a directory called terraform.tfstate.d in the configuration directory. Within this directory, the state file will be then created inside another directory by the same name as the workspace.
Tags: Create a tag with key Name and value set to the variable called name.


Instance_type: Use a conditional expression so that - If the instance is created with a tag Name = "tiny", it should use the variable called small else the variable called large.


We will supply the variable called name using the -var command line flag

resource "aws_instance" "mario_servers" {
  ami = var.ami
    instance_type = var.name == "tiny"  ? var.small : var.large
  tags = {
    name = var.name

  }
}

**---------------------------------------------------------------------------------------------------------------------------------------------------------**

**---------------------------------------------------------------------------------------------------------------------------------------------------------**

1.) When we start off and create a configuration in terraform, what is the workspace that is created, to begin with?

default

2.) Create three new workspaces called us-payroll, uk-payroll and india-payroll.

Run the following commands:

terraform workspace new us-payroll

terraform workspace new uk-payroll

terraform workspace new india-payroll

3.) Where would the state file for the workspace called india-payroll be stored??

Choose the correct path relative to the current configuration directory (/root/terraform-projects/project-sapphire)

When working with workspaces, terraform creates a directory called terraform.tfstate.d in the configuration directory. Within this directory, the state file will be then created inside another directory by the same name as the workspace.

4.) Now, update the main.tf of the root module to call the child module located at /root/terraform-projects/modules/payroll-app. Adhere to the following specifications:

module name: payroll_app
This module expects two mandatory arguments:

a. app_region - use the values from variable called region

b. ami - use the values from the variable called ami
The values for these two arguments should be selected based on the workspace you are on.


For example, if on us-payroll workspace, the app_region should be us-east-1 and the ami ami-24e140119877avm OR for uk-payroll, the app_region should be eu-west-2 and the ami ami-35e140119877avm e.t.c .

Once ready, run terraform init. You don't have to create(apply) the resources yet!
Refer to the README.md file located at /root/terraform-projects/modules/payroll-app to see how to use this module.

module "payroll_app" {
  source = "/root/terraform-projects/modules/payroll-app"
  app_region = lookup(var.region, terraform.workspace)
  ami        = lookup(var.ami, terraform.workspace)
}

5.) Now, using the same configuration, create the resources on all three workspaces that you created earlier!

Run: terraform workspace select us-payroll; terraform apply
,
then terraform workspace select uk-payroll; terraform apply

and finally terraform workspace select india-payroll; terraform apply (In any order)