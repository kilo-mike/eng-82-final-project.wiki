When using our framework, you need to first create a file called login.properties within the src/test/resources folder.
The format of this file must obey the following conventions:
…

admin_username=…\n
admin_password=…\n
trainer_username=…\n
trainer_password=…\n
trainee_username=…\n
trainee_password=…\n

…
Each entry should be separated by a new line and should not contain any spaces.
The framework is designed to pull information from this location so please ensure to perform this step or you will not be able to use our framework.