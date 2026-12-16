<p align="center">
    <img src="https://user-images.githubusercontent.com/244253/211920936-3280408e-5873-45e4-bc3c-b5a9f0bc1ad0.png#gh-light-mode-only" alt="Phase Two Logo" width="344px" height="auto" />
    <img src="https://user-images.githubusercontent.com/244253/211920950-dcc9ae85-d3b3-4029-a2dc-069c663d6ee9.png#gh-dark-mode-only" alt="Phase Two Logo" width="344px" height="auto" />
</p>

<p align="center"><b>Hosted Keycloak, plus the extensions that make it work for SaaS.</b></p>

<p align="center">
  <a href="https://phasetwo.io/?utm_source=github&utm_medium=profile&utm_campaign=p2-inc">Website</a> •
  <a href="https://phasetwo.io/docs/introduction">Docs</a> •
  <a href="https://phasetwo.io/pricing/?utm_source=github&utm_medium=profile&utm_campaign=p2-inc">Pricing</a> •
  <a href="https://phasetwo.io/blog">Blog</a> •
  <a href="mailto:support@phasetwo.io">Contact</a>
</p>

[Phase Two](https://phasetwo.io/?utm_source=github&utm_medium=profile&utm_campaign=p2-inc) builds on [Keycloak](https://keycloak.org/), one of the most widely used open source identity and access management systems in the world. Our open source extensions add multi-tenancy, passwordless login, audit logging and webhooks, a self-service admin portal, and more — and we run all of it for you as a managed service.

> [!TIP]
> **Run Keycloak in our cloud, no setup needed.** Every Phase Two cluster comes with all of our extensions built in. [Try it free with your own cluster →](https://dash.phasetwo.io/?utm_source=github&utm_medium=profile&utm_campaign=p2-inc)

## 🤖 Build with AI agents

[Keycloak Skills](https://github.com/p2-inc/keycloak-skills) ([launch post](https://phasetwo.io/blog/keycloak-skills-mcp-launch)) teach Claude Code, Cursor and Codex how to work with Keycloak and Phase Two. The `keycloak` skill configures your realm: passwordless login (magic link, email OTP, passkeys), organization-restricted login, corporate SSO by email domain, social and enterprise identity providers, IdP-initiated SSO, and cluster provisioning. The `securing-apps` skill wires Keycloak login into your own React, Angular, Vue, Next.js, mobile or backend app. The plugin connects to our hosted MCP server, so your agent can check its work against your live deployment.

```sh
# Install the skills (connects to our hosted MCP server)
claude plugin marketplace add p2-inc/keycloak-skills
claude plugin install phasetwo@keycloak-skills
# Or connect to the MCP server directly
claude mcp add --transport http keycloak https://mcp.phasetwo.io/mcp
```

## Our extensions ![stars](https://img.shields.io/github/stars/p2-inc)

**Multi-tenancy and SSO**
- [Organizations](https://github.com/p2-inc/keycloak-orgs) — Single-realm multi-tenancy and role delegation via API.
- [IdP Wizards](https://github.com/p2-inc/idp-wizard) — Identity provider setup wizards so organization admins can configure their own SSO.
- [OAuth 2.0 IdP](https://github.com/p2-inc/keycloak-idp-oauth2) — Federate with identity providers that speak plain OAuth 2.0 rather than OpenID Connect.
- [Admin Portal](https://github.com/p2-inc/phasetwo-admin-portal) — User self-management for their account and organizations.

**Authentication**
- [Magic Link](https://github.com/p2-inc/keycloak-magic-link) — Passwordless authentication with links sent by email, plus email OTP.
- [Native Apps](https://github.com/p2-inc/native-apps) — Your app's own login screens for iOS, Android, React Native, Flutter and the web, with no browser sheet or redirect, while Keycloak still runs the flow.
- [PIN](https://github.com/p2-inc/keycloak-pin) — Short numeric PIN codes as a second factor or for step-up, in the browser and in native login.
- [Atomic Auth Flows](https://github.com/p2-inc/keycloak-atomic-auth-flows) — Config as code to safely update authentication flows.

**Security**
- [Bot Protection](https://github.com/p2-inc/keycloak-bot-protection) — CAPTCHA on every login page (Cloudflare Turnstile, reCAPTCHA, hCaptcha or ALTCHA) and throttles for the password grant and email sends, against bots and credential stuffing.

**Events and email**
- [Events](https://github.com/p2-inc/keycloak-events) — Audit logging for compliance and webhooks for user and system activity.
- [Transactional Email](https://github.com/p2-inc/keycloak-transactional-email) — Send Keycloak's email through a transactional email provider.

**Look and feel**
- [Themes](https://github.com/p2-inc/keycloak-themes) — Easy login UI and email customization, plus Admin UI additions for managing our extensions directly from Keycloak.
- [Account Console v1](https://github.com/p2-inc/keycloak-account-v1) — Brings back the server-rendered account console that Keycloak removed in version 22.

**Operations**
- [Redis Cache](https://github.com/p2-inc/keycloak-redis-cache) — Replace Keycloak's Infinispan distributed caches with Redis or Valkey.
- [KMS](https://github.com/p2-inc/keycloak-kms) — Keep realm signing keys in a cloud KMS instead of in the database.

**Migration**
- [User Migration](https://github.com/p2-inc/keycloak-user-migration) — Migrate users from legacy systems as they log in.
- [WorkOS Migrator](https://github.com/p2-inc/workos-keycloak-migrator) — Move from WorkOS to Keycloak.

## 🐳 Run it yourself

- [Phase Two enhanced Keycloak](https://quay.io/repository/phasetwo/phasetwo-keycloak) — Drop-in replacement for Keycloak with all our extensions ([source](https://github.com/p2-inc/phasetwo-containers)).
- [Keycloak on CockroachDB](https://quay.io/repository/phasetwo/keycloak-crdb) — Our Keycloak fork with [CockroachDB](https://www.cockroachlabs.com/) support.
- [Terraform provider](https://registry.terraform.io/providers/p2-inc/phasetwo/latest) — Manage Phase Two hosted clusters and realms as code ([source](https://github.com/p2-inc/terraform-provider-phasetwo)).

## 🛠️ Tools

- [Java](https://github.com/p2-inc/phasetwo-java), [JS](https://github.com/p2-inc/phasetwo-js), [Python](https://github.com/p2-inc/phasetwo-python) and [Go](https://github.com/p2-inc/phasetwo-go) Phase Two API libraries.
- [Keycloak admin client](https://github.com/p2-inc/keycloak-admin) — A Java Keycloak admin client built on Apache HttpClient and Jackson, with no RESTEasy dependency.
- [Keycloak theme template](https://github.com/p2-inc/keycloak-theme-template) and [email theme template](https://github.com/p2-inc/keycloak-email-theme-template).
- [Framework examples](https://github.com/p2-inc/examples) for securing apps.

## 💜 Community

We sponsor [Keycloakify](https://www.keycloakify.dev/?utm_source=phasetwo), the open source toolkit for building Keycloak login, account and email themes with React. Its official [shadcn/ui + Tailwind starter](https://docs.keycloakify.dev/starter-themes/shadcn-ui-tailwind) is a ready-made place to begin.

## 👋 Come visit

- [Website](https://phasetwo.io/?utm_source=github&utm_medium=profile&utm_campaign=p2-inc)
- [Documentation](https://phasetwo.io/docs/introduction)
- [APIs](https://phasetwo.io/api/phase-two-admin-rest-api)
- [Blog](https://phasetwo.io/blog)
- [Keycloak guides](https://dev.to/phasetwo)
- [Contact us](mailto:support@phasetwo.io)
