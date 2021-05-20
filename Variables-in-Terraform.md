1. Variables are necessary to parameterizing our deployments using Terraform. 
2. Input Variables enable user to pass in configuration values at the time of deployment.
3. Using Terraform Input Variables is one way of deploying development, staging, or production environments using the same Terraform resource declarations, with slightly different configuration.
# Define Input Variables - 
Terraform Input Variables are defined using a variable block that defines the variable name and other option parameters for the variable. These variable blocks can be place in any `.tf` file within your Terraform project, but a common location used is within a file named `variables.tf` .
# Input Variable Definition
The variable block is defined with the variable keyword followed by the name of the Input Variable. Also, the required type property must be added to define the data type of the variable; such as `string`, number, object, or other supported data types.
