= SSO with the current Admin Console

Can be done by authenticating in the old admin and passing the authentication token via POST request to the new admin.

== How it works

When the old admin logs in, it gets a token, see RestUtil.getRestToken(). When the old admin redirects to the new admin, it can pass this token in the URL, e.g. in a POST request or in the header. A filter could store the token in the session. This token can be passed with a rest request in the cookie named "gfresttoken".

== Notes about logging out:

Currently, the old admin doesn't delete the token when logging out but I think it could, so that the new admin will lose access if the token is deleted. The new admin should always expect that the token can be invalid and redirect to the login page. It could also expose a URL to log out, which could be triggered when logging out from the old Admin.

Invalidating the token from the new admin is not possible - it requires user and password. And even if it was possible, the old admin is not designed to handle that the token is invalid and gives an exception instead of logging out. The new admin console could, however, initiate logging out from the old admin via an URL in the old admin (there's no URL like that but it's not a problem to created it, similar to the shutdown.jsf URL)

= Deployment to Admin listener

An application can be deployed to the admin listener via CLI but not via the Admin console.

In production, the new admin should be deployed as a system app so that it cannot be undeployed.

In development, it can be deployed as a regular application. URLs to redirect between old and new admin should be configurable via system properties.
