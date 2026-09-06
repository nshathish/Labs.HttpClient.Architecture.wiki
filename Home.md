**Step-by-step login & session flow** (Blazor Server + Duende IdentityServer)

Here is exactly what happens during the initial login and what happens on every subsequent request:

### 1. First request (unauthenticated)
- User opens the browser and navigates to the Blazor Web app (`https://app.example.com`).
- Blazor Server detects there is no valid session cookie → starts the OIDC login.

### 2. Redirect to IdentityServer (Authorization Code Flow)
- Blazor Server returns an HTTP 302 redirect to the browser:
  ```
  Location: https://identity.example.com/connect/authorize?client_id=blazor&response_type=code&redirect_uri=...&scope=...&state=...
  ```
- Browser follows the redirect and lands on IdentityServer’s login page.

### 3. User authenticates at IdentityServer
- User enters username/password (or uses external login, passkey, etc.).
- IdentityServer validates the credentials and creates its own authentication session.

### 4. Redirect back to Blazor Server with authorization code
- IdentityServer returns another 302 redirect:
  ```
  Location: https://app.example.com/signin-oidc?code=ABC123&state=...
  ```
- Browser follows this redirect and sends the authorization `code` to the Blazor Server.

### 5. Server-side token exchange (browser is not involved)
- Blazor Server receives the `code`.
- It makes a **direct server-to-server** call to IdentityServer’s token endpoint (back-channel):
  ```
  POST https://identity.example.com/connect/token
  Body: code=ABC123&client_id=blazor&client_secret=...&grant_type=authorization_code...
  ```
- IdentityServer returns the **access token**, ID token, and refresh token.
- Blazor Server **never sends these tokens to the browser**.

### 6. Session creation & cookie issuance
- Blazor Server stores the tokens in its own server-side session store (memory, Redis, etc.), keyed by a session ID.
- It creates an authentication cookie (usually an ASP.NET Core authentication cookie containing the session ID or claims).
- It returns this cookie to the browser in the `Set-Cookie` header and redirects the user to the originally requested page.

### 7. Every future request (authenticated)
- Browser sends the authentication cookie with every request:
  ```
  Cookie: .AspNetCore.Identity.Application=xxx...
  ```
- Blazor Server reads the cookie → looks up the corresponding server-side session → retrieves the stored access token.
- When the Blazor Server needs to call a protected API, it attaches the access token:
  ```
  Authorization: Bearer eyJhbGciOi...
  ```
- The API validates the token and returns data.
- The access token is **never** exposed to the browser.

```

### Summary of what the browser **never** sees
- The access token  
- The refresh token  
- Any direct communication with the protected APIs

The only thing the browser ever carries after login is the opaque session cookie that points to the server-side session where the real tokens live. This is the core benefit of the Backend-for-Frontend (BFF) pattern used here.

<img width="2028" height="1800" alt="image" src="https://github.com/user-attachments/assets/5c23e18e-5d7a-4316-9e6d-4e426ce6a307" />
