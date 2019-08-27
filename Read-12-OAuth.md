# What is OAuth?
If we host our REST API on the internet as is, then anybody can add, modify, or remove parts at their will.

To avoid this, we can use the OAuth 2.0 Client Credentials Flow. This is a way of letting two servers communicate with each other, without the context of a user. The two servers must agree ahead of time to use a third-party authorization server. Assume there are two servers, A and B, and an authorization server. Server A is hosting the REST API, and Server B would like to access the API.

* Server B sends a secret key to the authorization server to prove who they are and asks for a temporary token.
* Server B then consumes the REST API as usual but sends the token along with the request.
* Server A asks the authorization server for some metadata that can be used to verify tokens.
* Server A verifies the Server B’s request.
* If it’s valid, a successful response is sent and Server B is happy.
* If the token is invalid, an error message is sent instead, and no sensitive information is leaked.

## Roles
The Third-Party Application: "Client"
The client is the application that is attempting to get access to the user's account. It needs to get permission from the user before it can do so.

The API: "Resource Server"
The resource server is the API server used to access the user's information.

The Authorization Server
This is the server that presents the interface where the user approves or denies the request. In smaller implementations, this may be the same server as the API server, but larger-scale deployments will often build this as a separate component.

The User: "Resource Owner"
The resource owner is the person who is giving access to some portion of their account.