The Login Service is heavily dependent on Gluu Server, an Open Source solution provided by Gluu Inc. Instructions on how to connect external Identity Providers can be found in its documentation.

* [Gluu Inbound OIDC/OAuth2.0 Authentication](https://gluu.org/docs/gluu-server/4.1/authn-guide/inbound-oauth-passport/)

For external providers a custom script is used to manage different users and providers called social_passport. By navigating to the Gluu instance, under Configuration > Manage Custom Scripts > Person Authentication > passport_social you can edit parameters regarding that external login. The 'mail_enable' property define whether or not an OnBoarding Mail is sent to the external provider email account. If set to True, its mandatory to configure the SMTP Server, by default, any other option will not check the SMTP functionality.

** SMTP Server Configuration
Configuration > Organization Configuration > SMTP Server Configuration

dog | bird | cat
:-- | :--: | --:
foo | foo  | foo
bar | bar  | bar
baz | baz  | baz


SMTP Host
	

Hostname of the SMTP server

From Name
	

Name of the sender

From Email Address
	

Email Address of the Sender

Requires Authentication
	

This checkbox enables sender authentication

SMTP User Name
	

Username of the SMTP

SMTP Password
	

Password for the SMTP

Requires SSL
	

This checkbox enables the SSL

SMTP Port
	

Port number of the SMTP server