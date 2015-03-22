Whenever you need to communicate with a server that is not trusted by your system's certificate store or need an additional level of assurance against MitM attacks, you should Dataview's certificate pinning mechanism. 

# Implementation Details

The code for the storing pinned certificates is located in dataview/models.py (X509Certificate). The functions create_from_str() and get_file_from_str() can be used to store certificates and look them up based on their SHA256 thumbprint.