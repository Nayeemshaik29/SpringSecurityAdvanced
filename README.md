<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset=".github/assets/banner-light.svg">
    <img src=".github/assets/banner-dark.svg" width="100%" alt="Spring Security Advanced: planned notes on the token lifecycle, from login to a refreshed access token.">
  </picture>
</p>

> **Status: no content yet.** This repository only holds this README. The topics below are planned.

Notes on the second half of Spring Security.

![Spring Security](https://img.shields.io/badge/Spring_Security-0E2F2A?logo=springsecurity&logoColor=FFC9A3)
![Status](https://img.shields.io/badge/status-planned-FFC9A3?labelColor=0E2F2A)

## Planned topics

| Topic | The question it answers |
|---|---|
| Access and refresh tokens | Why not one long-lived token, and what if a refresh token leaks? |
| OAuth2 client login | How does sign-in with Google or GitHub work? |
| JWT session management | How do you keep sessions per device and rotate refresh tokens? |
| Roles and authorities | What is the difference between a role and an authority? |
| Method security | `@Secured` or `@PreAuthorize`? |

## Start with the basics

The JWT filter chain this builds on is in [Spring-Security](https://github.com/Nayeemshaik29/Spring-Security).

## Author

**Shaik Nayeem Basha**, Associate Software Engineer.
[GitHub](https://github.com/Nayeemshaik29) · [LinkedIn](https://www.linkedin.com/in/nayeem-shaik29/)
