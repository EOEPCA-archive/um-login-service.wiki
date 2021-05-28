* ⏬ [Getting Started](Home)
* ⏬ [Deploy and Configure the Login Service](Deploy-And-Configure-the-Login-Service)
* ⏬ [Client Registration](Client-Registration)
* ▶️ [External Identity Providers (this page)](External-IDPs)
* ⏬ [Integration Guide](Integration-Guide)
* ⏬ [Token Type Reference](Token-Type-Reference)

The Login Service allows for external services to act as Identity Providers. For this, it utilizes the Passport module to support authentication for external SAML, OAuth and OpenID Connect provider. The basis of this authentication method is as follows:

![Sample External Auth flow](https://gluu.org/docs/gluu-server/4.1/img/user-authn/passport/simple_flow.png)

This feature is enabled for our current implementation, so the baseline script and enabling steps have already been performed. External IDPs can then be added via the Passport > Providers tab inside the Login Service administration UI, such as in this example:

![External IDP example tab](https://gluu.org/docs/gluu-server/4.1/img/user-authn/passport/oidc_provider.png)

Currently, the Login Service supports external authentication with:
* GitHub
* COIH

This can be performed via the User Profile module, as defined in [Connecting to the User Profile](https://github.com/EOEPCA/um-user-profile/wiki/Connecting-to-the-User-Profile).
The COIH External Provider must be configured in the host machine in order to connect to the COIH Client, for that there is a environtment variable that specifies coih client id and client secret values. This information can't be public.