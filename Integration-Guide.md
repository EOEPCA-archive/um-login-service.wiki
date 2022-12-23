* ⏬ [Getting Started](Home)
* ⏬ [Deploy and Configure the Login Service](Deploy-And-Configure-the-Login-Service)
* ⏬ [Chart Configuration](Chart-Configuration)
* ⏬ [Client Registration](Client-Registration)
* ⏬ [External Identity Providers](External-IDPs)
* ▶️ [Integration Guide (this page)](Integration-Guide)
* ⏬ [Token Type Reference](Token-Type-Reference)

The following Wiki page serves as an Integration Guide for Client Applications willing to utilize OIDC and UMA standards for Authentication and Authorization.

## Authentication
### Concepts and Approach

All endpoints described in this Integration Guide can be found in the following available discovery documents:

* OIDC Endpoints
```shell script
https://<HOSTNAME>/.well-known/openid-configuration
```
* UMA Endpoints: 
```shell script
https://<HOSTNAME>/.well-known/uma2-configuration
```


#### Authentication Flows

In order to interact with this service, it is necessary to implement one of the three authorization flows defined by OpenID Connect 1.0 standard: implicit flow, authorization code flow and hybrid flow.

* Implicit flow. This method is recommended for browser-based apps. Its main steps are:

> 1.	A request is made to the Authorization Endpoint. The Authorization Server will redirect the user to the sign-in page.
> 2.	The end-user will then authenticate with a set of required credentials.
> 3.	The Authorization Server will answer back with a redirection URI and an Access Token.
> 4.	The Access Token can be used to request information about the end-user via the User Info Endpoint.

* Authorization Code flow. This method is recommended for apps running on a web server or native mobile applications. Its main steps are:

> 1.	A request is made to the Authorization Endpoint. The Authorization Server service will redirect the user to the sign-in page.
> 2.	The end-user will then authenticate with a set of credentials required.
> 3.	The Authorization Server will answer back with an authorization code.
> 4.	The Client can now use the received code to request an Access Token through the Token Endpoint.
> 5.	Once the client application has acquired an Access Token, it will be possible to request information about the end-user via the User Info Endpoint.

* Hybrid Code flow. This method merges characteristic from both of the previously mentioned methods. Currently, the usage of this method is not recommended with the Authorization Server.

#### Client authentication

When accessing the Token Endpoint, clients using the implicit flow are not required to be authenticated, but if the client uses the Authorization Code Flow, it must provide its credentials.

These credentials will be generated through Client Registration (see Outline of this Wiki)

#### Request Endpoints for Authentication

All endpoints require a set of mandatory parameters in order to generate a valid response. Their URLs can be obtained by means of a Discovery URI that answers back with a set of endpoints and their URLs. All these URLs must be accessed by means of a GET request, and require a set of mandatory parameters:

* *Discovery URI*: /.well-known/openid-configuration

* *Authorization Endpoint* (GET): /oxauth/restv1/authorize
Parameters:
>* scope: The request should include an array of scopes, with one of them being “openid”.
>* response_type: Its value should be desired combination according to the OpenID Connect response type table.
>* response_mode: This values should be "form_post" by default.
>* client_id: Provided by the Registration process.
>* redirect_uri: It should point to the client application and match the URI given on the acceptance request.
>* state (optional): Opaque value used to maintain state between the request and the callback. Typically, Cross-Site Request Forgery (CSRF, XSRF) mitigation is done by cryptographically binding the value of this parameter with a browser cookie.
>* nonce (optional/*required for Implicit Flow*): String value used to associate a Client session with an ID Token, and to mitigate replay attacks (it can have ANY value)

.Example:

```shell script
curl https://<HOSTNAME>/oxauth/restv1/authorize?scope=openid&client_id=<CLIENT_ID>&redirect_uri=app://test&response_type=code&response_mode=form_post
```

If the application is trying to authenticate without user input, user credentials must be provided through the Authorization header. The code will be encoded as a parameter in the Location response header.

* *Token Endpoint* (POST): /oxauth/restv1/token
>* grant_type: implicit / authorization_code (depending on the authorization flow).
>* Code*: Used only with grant_type=authorization_code
>* redirect_uri: It should point to the client application and match the URI given on the acceptance request.
>* scope: The request should include an array of scopes, with one of them being “openid”.
>* client_id*: Provided by Triple-A, only necessary with grant_type#authorization_code.
>* client_secret*: Provided by Triple-A, only necessary with grant_type#authorization_code

### Client-side Implementation

#### Implementation Solutions for Clients with no back-end

For web-based clients, there are several Free and Open Source JavaScript solutions available that could implement the implicit flow. In general, all of them perform a call against the Authorization Endpoint:

* *Authorization Endpoint* (GET): /oxauth/restv1/authorize
>* scope: "openid user_name".
>* response_type: "id_token token".
>* client_id: Provided by Registration procedure.
>* redirect_uri: <TBD>

.Example:
```shell script
curl https://<HOSTNAME>/oxauth/restv1/authorize?scope=openid%20user_name&client_id=<TBD>&redirect_uri=<TBD>&response_type=id_token%20token
```

### Implementation Solutions for Clients with Back-end

For back-end powered clients, there are several Free and Open Source solutions available that could implement the authorization code flow. In general, all of them perform a call against the Authorization Endpoint to retrieve a code and then exchange it for a token on the Token Endpoint:

* *Authorization Endpoint* (GET): /oxauth/restv1/authorize
>* scope: "openid user_name".
>* response_type: "code".
>* response_mode: "form_post"
>* client_id: Provided by Registration procedure.
>* redirect_uri: <TBD>

.Example:
```shell script
curl https://<HOSTNAME>/oxauth/restv1/authorize?scope=openid%20geoss_user&client_id=<TBD>&redirect_uri=<TBD>&response_type=code&response_mode=form_post
```

* *Token Endpoint* (POST): /oxauth/restv1/token
>* scope: “openid geoss_user”.
>* grant_type: authorization_code.
>* code: Obtained on the previous request.
>* client_id: Provided by Triple-A.
>* client_secret: Provided by Triple-A
>* redirect_uri: <TBD>

.Example:
```shell script
curl -XPOST https://<HOSTNAME>/oxauth/restv1/token -d 'scope=openid%20geoss_user&client_id=<TBD>&client_secret=<TBD>&redirect_uri=<TBD>&grant_type=authorization_code&code=<CODE>
```

## Authorization

### Token Validation and End-user Authorization

Use this Endpoint to acquire user information:

* *User-Info Endpoint (GET)*: /oxauth/restv1/userinfo
** access_token: Acquired via Token or Authorization endpoints.

.Example:
```shell script
https://<HOSTNAME>/oxauth/restv1/userinfo?access_token=<TOKEN>
```

### Authorization: User Managed Access (UMA)

Client Applications must interact with the Login Service when performing Authorized requests. This might be necessary when the Resource Server is protected by a Policy Enforcement Point and returns a ticket after an access request.

#### RPT Retrieval

When acquiring a resource token using a ticket, the UMA service will try to check user claims (such as attributes, user ID, client ID). Some of those claims can’t be gathered using the service itself and the parameters on the request, so it might be necessary to gather those claims and get a new ticket.

```shell script
curl -XPOST https://<HOSTNAME>/oxauth/restv1/token -d'
    scope=<scopes>
    client_secret=<secret>
    ticket=<ticket>
    client_id=<client_id>
    grant_type=urn:ietf:params:oauth:grant-type:uma-ticket'
```

If the ticket is valid and the user claims are matched, a Resource Token a JSON response with the field “access_token” will be issued. If not, a 403 (Forbidden) response will be issued. 

This response can have another JSON attached explaining the error. If the error matches the “need_info” string, it is possible to extract an URL from the field “redirect_user” to gather any remaining claims.

```shell script
curl https://<redirect_user_URI>?ticket=<ticket>&client_id=<client_id>&claims_redirect_uri=<redirect_uri>
```

The redirect_uri in this request must be specified on the client configuration. This request will result will redirect the user to another location with the response parameters parsed in the URL. One of this parameters should be a new “ticket” that can be used to request the token again, taking into account the gathered claims.

In any case, with or without claims, the token endpoint can issue a 403 Forbidden response indicating that the policies in place forbid access to the resource.


## SMTP Configuration

In order to enable the functionallity there are some steps to follow in Gluu UI:

1. `Configuration`>`Organization Configuration`>`System Configuration`: 

*    `Self-Service Password Reset`: `Enable`

*    `SAML Support`: `Enable`

2- `Configuration`>`Organization Configuration`>`SMTP Server Configuration`:

*    `host`

*    `port`

*    `user`

*    `password`

3- `Configuration`>`Manage Custom Scripts`>`User Registration`:

*    `user_registration`: `enable ` + `enable_user=false`

*    `user_confirm_registration`: `enable`

With this configuration the following features are enabled:

Forgot Password Link: When clicking the Forgot Password link in the login it will send to the mail the option to update the password.

User registration mail check: The registration form will send a confirmation mail to the user to activate the account.



## External IDP Configuration

IDP stands for Identity Provider, a party that offers user authentication as a service. RP stands for Relying Party, an app that outsources its user authentication function to an IDP. A client must be created in the IDP to create a trusted relationship between platforms. In Gluu UI there's actions to be taken to configure this Provider.
The authentication between platforms is performed by OIDC through the passport service. In order to enable the functionallity there are some steps to follow in Gluu UI:

1. Create/Update Provider in Gluu UI:
`Passport`>`Providers`: 
*    Create or Configure existing Providers by adding client credentials from the IDP
`Configuration`>`Manage Authentication`>`Default Authentication Method`:
*    Enable it for Gluu UI login: `oxTrust authentication mode`: `passport_social`

For more information check the Official Gluu Documentation[https://gluu.org/docs/gluu-server/4.0/authn-guide/inbound-oauth-passport/](https://gluu.org/docs/gluu-server/4.0/authn-guide/inbound-oauth-passport/)

> ⏭️ Next step: [Token Type Reference](Token-Type-Reference)