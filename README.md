# TechCorp IAM Implementation using Keycloak

Identity and Access Management project for my Cybersecurity internship.
Built with Keycloak for the TechCorp Enterprises scenario.

Author: Shreyash Maurya 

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

## Important Commands

### 1. Install Java 21 (Ubuntu)
```
sudo apt update
sudo apt install openjdk-21-jdk -y
java -version
```

### 2. Start Keycloak
```
cd ~/Downloads/keycloak-26.8.2
export KC_BOOTSTRAP_ADMIN_USERNAME=admin
export KC_BOOTSTRAP_ADMIN_PASSWORD=admin123
bin/kc.sh start-dev
```
Then open http://localhost:8080 in the browser.

### 3. Stop Keycloak
Press Ctrl + C in the terminal where Keycloak is running.

### 4. Fix "Permission denied" error
```
chmod +x bin/*.sh
```

### 5. Check that Keycloak is running
```
ss -tlnp | grep 8080
```

### 6. Export the TechCorp realm (backup)
Stop Keycloak first, then run:
```
cd ~/Downloads/keycloak-26.8.2
mkdir -p ~/export
bin/kc.sh export --dir ~/export --realm TechCorp --users realm_file
ls ~/export
```

### 7. Import the TechCorp realm on another laptop
```
cd keycloak-26.8.2
mkdir -p data/import
cp TechCorp-realm.json data/import/
bin/kc.sh start-dev --import-realm
```

### 8. Find the VM IP address (to open Keycloak from Windows)
```
ip a
sudo ufw allow 8080
```
Then open http://VM_IP:8080 in the Windows browser.

### 9. Run with Docker (alternative)
```
docker run -p 8080:8080 \
  -e KC_BOOTSTRAP_ADMIN_USERNAME=admin \
  -e KC_BOOTSTRAP_ADMIN_PASSWORD=admin123 \
  -v "$(pwd)/data/import:/opt/keycloak/data/import" \
  quay.io/keycloak/keycloak:latest start-dev --import-realm
```

## Important URLs
| Purpose | URL |
|---|---|
| Admin console | http://localhost:8080 |
| User account page | http://localhost:8080/realms/TechCorp/account |

## Demo Users
| Username | Role |
|---|---|
| emp.rahul | Employee |
| mgr.priya | Manager |
| hr.neha | HR_Analyst |
| app.admin.amit | Application_Administrator |
| sec.admin.sara | Security_Administrator |

Admin login: admin / admin123
