BCPy apart from returning the barycentric correction velocity, also returns an error string, warning string, and an error flag code. These are typically errors with the inputs.

The error flag depicts the status regarding warning and error message. The output is as follows -    
                0 - No warning or error.  
                1 - Warning message.  
                2 - Error message.  

Therefore when BCPy is called within your code, you can choose to ignore the warnings, but call to attention the errors by running a conditional block dependent on the error code. 

