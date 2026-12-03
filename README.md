# Lab 14.3: OAuth Integration

## 1. CSRF and the `state` Parameter

A CSRF attack in an OAuth flow can happen when an application doesn't properly verify who initiated the login request. For example, an attacker could start a login using their own account and trick another user into completing the request. The user could then unknowingly be logged into the attacker's account and enter personal information.

The `state` parameter helps prevent this by generating a random value when the user starts the login process. When the user is redirected back to the application, the application checks that the value matches the original one. If it doesn't match, the request is rejected. This helps ensure that the login request belongs to the correct user session.

## 2. Redirect URI Attacks

A redirect URI determines where the user is sent after authorization. If an application allows any path within a domain instead of a specific URL, it creates a potential security issue.

For example, if a page on an approved domain redirects users to an external website, an attacker could take advantage of that page to redirect an authorization code to a website they control. They could potentially exchange that code for an access token.

This is why it's important to validate the entire redirect URI rather than just the domain.

## 3. User Experience vs. Security

I think the main trade-off with OAuth is convenience versus the added complexity of keeping the application secure. Being able to log in with Google or GitHub makes the process easier for users because they don't have to create and remember another password.

However, just because an application uses a trusted third-party service doesn't mean the application itself is secure. Developers are still responsible for protecting user data, managing tokens, and making sure the login process is implemented correctly.

Overall, I think OAuth is beneficial as long as the development team understands the potential vulnerabilities and takes the necessary steps to prevent them.

## Reference

[Common OAuth Vulnerabilities — Doyensec](https://blog.doyensec.com/2025/01/30/oauth-common-vulnerabilities.html)# lab14.3
