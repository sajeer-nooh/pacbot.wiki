This python framework uses terraform as underlying orchestration tool. It is created as a wrapper over terraform with more functionalities and easiness for developers to easily configure, manage and provision cloud resources.

### Why we created this framework?
The main aim of this framework to provide features which cannot be done using Terraform alone. Some of them are listed below
1. There is no provision in Terraform to do validations on the resources before installation/destruction of resources
2. There is no provision in Terraform to do permission check before it get executed
3. Tools dependency check cannot be done but can be seen only if error occurs
4. Terraform console output is not having better user experience
5. At any moment of time it is not able to identify how many resources are created
6. There is no status command to see the current status.
7. Last but not least there is no such framework available in the market which can be used to replace this.

Because of these, we decided to create a framework to fill these gaps.

### Main advantages of this framework?
Since this is created as a framework with highly configurable features it would be easier to fill the gaps of terraform
1. It has pre-validation, post-install, post-destroy etc hooks, so developer has better control and flexibility.
2. All kinds of system validation, dependency check etc can be done easily
3. Since it is written in python, users can easily identify the errors if any
4. This framework generates terraform files from python classes, so users need to to worry about the terraform syntax.
5. Installation and destruction progress are displayed with better user experience and the time required for the completion.
6. Output are displayed in more readable way.


### How it works?
This framework uses python class definition for each resource instance of terraform. All the arguments are supplied as class properties. Input and Output arguments are generated dynamically from the class itself, so users need to less worry about the syntax.
It also has the option to validate the inputs, check required tools are available, check required packages are available by just adding them in the configuration so that the framework automatically do all these things
When everything is good, framework generate terraform files from the resource classes dynamically and do installation. Progress with resources created will be displayed. All kinds of logs are captured in log directory.

