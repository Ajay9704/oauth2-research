# OAuth2 Research Repository

Research and experimentation repository for OAuth2 authentication with Spring Security 6 in Grails applications.

## Overview

This repository contains my research, configuration experiments, and implementation notes for integrating OAuth2 authentication (Google, GitHub) with Grails 7.x using Spring Security 6. The focus is on understanding OAuth2 flows, JWT token management, and practical implementation patterns.

## Current Focus

### OAuth2 Integration
- Authorization code flow implementation
- Spring Security 6 filter chain configuration
- Google OAuth2 provider integration
- GitHub OAuth2 provider integration

### JWT Token Management
- Token generation after OAuth success
- Token validation and refresh mechanisms
- Custom authentication providers
- Role-based authorization

## Architecture

```
OAuth Provider (Google/GitHub)
    ↓ (Authorization Code)
Grails Application (Spring Security 6)
    ↓ (Token Exchange)
User Database (GORM)
    ↓ (JWT Generation)
Client Application
```

## Configuration

### Application Setup

```yaml
spring:
  security:
    oauth2:
      client:
        registration:
          google:
            client-id: ${GOOGLE_CLIENT_ID}
            client-secret: ${GOOGLE_CLIENT_SECRET}
            redirect-uri: "{baseUrl}/oauth2/callback/{registrationId}"
```

## Implementation Status

### Phase 1: Single Provider
- [x] Google OAuth2 application setup
- [x] Spring Security 6 configuration
- [ ] Callback handling implementation
- [ ] User creation with GORM

### Phase 2: JWT Integration
- [ ] JWT token generation
- [ ] Token validation filter
- [ ] Refresh token mechanism

### Phase 3: Multiple Providers
- [ ] GitHub OAuth2 integration
- [ ] Multiple identity handling
- [ ] Provider-agnostic user linking

## Key Components

- **SecurityFilterChain** - OAuth2 login flow configuration
- **OAuth2LoginAuthenticationFilter** - Callback processing
- **JwtAuthenticationProvider** - Token validation
- **UserDetailsService** - GORM integration

## Resources

- [Spring Security 6 OAuth2](https://docs.spring.io/spring-security/reference/servlet/oauth2/index.html)
- [Google OAuth 2.0](https://developers.google.com/identity/protocols/oauth2)
- [Grails Spring Security](https://grails-plugins.github.io/grails-spring-security-core/)

## License

Apache License 2.0
