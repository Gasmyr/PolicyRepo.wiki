# Introduction

This is a basic application showcasing the functionality of an API gateway. 
In this setup, the gateway interacts with cedarling (acting as the sidecar) to determine whether access to a specific endpoint should be granted. 
Access is permitted only if cedarling responds with a 'True' decision.
The diagram bellow illustrates the interaction between a User, an API Gateway, and a Sidecar.

# Sequence diagram
This sequence diagram illustrates the interaction between a User, an API Gateway, and a Sidecar for a protected resource access scenario. 
![image](https://github.com/user-attachments/assets/5b6e1370-8ddd-4e70-8e49-94ac7446acbb)
The diagram illustrates an authorization flow between three components:
- `User` making a protected resource request
- `API Gateway` handling the request routing
- Sidecar service(`cedarling`) performing JWT token validation

The flow shows successful (`200` OK) and failed (`403` Forbidden) authorization paths.

