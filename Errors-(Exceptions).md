# AternosError
Base class for all errors in this module.  
Inherited from [Exception](https://docs.python.org/3/library/exceptions.html#Exception).

# AternosCredentialsError
This error means a function can't parse credentials  
from cookies (`ATERNOS_SESSION`) or page (`TOKEN`).  
Inherited from [AternosError](#AternosError).

# AternosServerStartError
That means an error happened while starting a server.  
Details must be described in message.  
Inherited from [AternosError](#AternosError).