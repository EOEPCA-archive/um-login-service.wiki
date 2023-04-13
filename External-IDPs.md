* ⏬ [Getting Started](Home)
* ⏬ [Deploy and Configure the Login Service](Deploy-And-Configure-the-Login-Service)
* ⏬ [Chart Configuration](Chart-Configuration)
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
Take into consideration that the lack of content in the field where the client credentials are set in any of the Providers will return an error in the login page when selecting any of this options as login.

The Login Service is heavily dependent on Gluu Server, an Open Source solution provided by Gluu Inc. Instructions on how to connect external Identity Providers can be found in its documentation.

* [Gluu Inbound OIDC/OAuth2.0 Authentication](https://gluu.org/docs/gluu-server/4.1/authn-guide/inbound-oauth-passport/)

For external providers a custom script is used to manage different users and providers called social_passport. By navigating to the Gluu instance, under Configuration > Manage Custom Scripts > Person Authentication > passport_social you can edit parameters regarding that external login. The 'mail_enable' property define whether or not an OnBoarding Mail is sent to the external provider email account. If set to True, its mandatory to configure the SMTP Server, by default, any other option will not check the SMTP functionality.

# SMTP Server Configuration
This configuration can be found on Gluu's interface by navigating to:
Configuration > Organization Configuration > SMTP Server Configuration

Key | Value 
:-- | :--: 
SMTP Host| Hostname of the SMTP server
From Name| Name of the sender
From Email Address | Email Address of the Sender
Requires Authentication | This checkbox enables sender authentication
SMTP User Name | Username of the SMTP
SMTP Password | Password for the SMTP
Requires SSL | This checkbox enables the SSL
SMTP Port | Port number of the SMTP server


> ⏭️ Next step: [Integration Guide](Integration-Guide)