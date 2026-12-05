# TechCorp IAM Implementation using Keycloak

Identity and Access Management project for my Cybersecurity internship.
Built with Keycloak for the TechCorp Enterprises scenario.

Author: Shreyash Maurya (1/24/SET/BCS/279)

## 1. Realm
![Realm](01-realm.png)

## 2. Roles (RBAC)
![Roles](02-roles.png)

## 3. Users
![Users](03-users.png)

## 4. Role Mapping
![Role Mapping](04-role-mapping.png)

## 5. Multi-Factor Authentication
![MFA](05-mfa-login.png)

## 6. Password Policy
![Password Policy](06-password-policy.png)

## 7. Offboarding (Disabled User)
![Offboarding](07-offboarding.png)

## 8. Audit Log: User Events
![User Events](08-user-events.png)

## 9. Audit Log: Admin Events
![Admin Events](09-admin-events.png)

## How to run
1. Install Keycloak and Java 21.
2. Download TechCorp-realm.json from this repo.
3. Put it in the keycloak folder: data/import/
4. Run: bin/kc.sh start-dev --import-realm
5. Open http://localhost:8080
