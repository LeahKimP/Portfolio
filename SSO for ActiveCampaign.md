### Take note
- Any user in the Admin group can set up SSO in ActiveCampaign
- You must have an identity provider set up for your business
- This version of SSO works with any SAML provider, including but not limited to: Okta, Auth0, Microsoft Entra ID (Azure AD)
- Activating SSO will not affect two-factor authentication for your account
- Once set up, test your single sign-on settings before logging out of ActiveCampaign. Incorrect settings can result in account lockout
- Security Warning: As the Identity Provider (OneLogin) maintains SSO user logins and passes the credentials to ActiveCampaign, your organization may also want to increase security and require re-authentication at each login


### How it works
To set up SSO, connect your ActiveCampaign account to an external identity provider via the SAML protocol. This lets you use your existing user management or identity as a service (IDaaS) vendor to log in to your ActiveCampaign account. This step is completed in your ActiveCampaign account.

During setup in your ActiveCampaign account, you can further customize how your users sign in by choosing one of the following “Sign In Methods”:

1. **Hybrid Log In**
This option allows users to use SSO or Email and Password at login. Setting up SSO will not remove the option for users to log in with their Email and Password. Both options will remain in full effect at the time of login. 

2. **Enforce Single Sign-on**
This option requires users to use SSO at login. They will not have the option to use Email and Password to log in.
