# [Obtaining the full model code and associated scripting infrastructure](https://github.com/EarthWorksOrg/EarthWorks/tree/main)
Earthworks is released via git. Below are the steps to obtain the Earthwork source code
1. Clone the repository
`git clone git@github.com:EarthWorksOrg/EarthWorks.git my_earthworks_sandbox`
  This will create a directory my_earthworks_sandbox/ in your current working directory.
2. By default, the above git clone points to the main branch or current release branch/tag of Earthworks. To Checkout other tags use the following commands 
  `cd my_earthworks_sandbox`  
  `git checkout <tag_name>`  
3. Run the script manage_externals/checkout_externals.
  `./manage_externals/checkout_externals`. The checkout_externals script is a package manager that will populate the Earthworks directory with the relevant versions of each of the components along with the CIME infrastructure code.
