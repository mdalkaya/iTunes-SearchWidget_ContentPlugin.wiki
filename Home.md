# Prerequisites

Before proceeding with the tutorial, please install the following software:

- JS Editor (Visual Studio Code or Sublime)
URL: https://code.visualstudio.com (default Installation)

- Node.js 
URL: https://nodejs.org/en  (default Installation)

- Git for Windows
URL: https://git-scm.com/download/win (default Instalation)



# Creating the Project Structure



# Connect to the Client-API (OpenMedia or NewsBoard)


# Cross-Origin Resource Sharing (CORS)
Cross-origin resource sharing, or CORS, is a security feature of modern web browsers. It enables web browsers to negotiate which domains can make requests of external websites or services. CORS is an important consideration when developing browser applications with the AWS SDK for JavaScript because most requests to resources are sent to an external domain, such as the endpoint for a web service. If your JavaScript environment enforces CORS security, you must configure CORS with the service.
CORS determines whether to allow sharing of resources in a cross-origin request based on:
•	The specific domain that makes the request
•	The type of HTTP request being made (GET, PUT, POST, DELETE and so on)

How CORS Works
In the simplest case, your browser script makes a GET request for a resource from a server in another domain. Depending on the CORS configuration of that server, if the request is from a domain that's authorized to submit GET requests, the cross-origin server responds by returning the requested resource.

![CORS](https://docs.aws.amazon.com/sdk-for-javascript/v2/developer-guide/images/cors-overview.png)

If either the requesting domain or the type of HTTP request is not authorized, the request is denied. However, CORS makes it possible to preflight the request before actually submitting it. In this case, a preflight request is made in which the OPTIONS access request operation is sent. If the cross-origin server's CORS configuration grants access to the requesting domain, the server sends back a preflight response that lists all the HTTP request types that the requesting domain can make on the requested resource.


 
