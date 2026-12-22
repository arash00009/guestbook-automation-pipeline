

# Cloud-Native Guestbook: OpenShift Distributed System

[![Build and Deploy](https://github.com/arash00009/guestbook-automation-pipeline/actions/workflows/main.yml/badge.svg)](https://github.com/arash00009/guestbook-automation-pipeline/actions)
![Platform: OpenShift](https://img.shields.io/badge/Platform-OpenShift-red.svg)
![Architecture: Multi-tier](https://img.shields.io/badge/Architecture-Multi--tier-blue.svg)

Detta projekt demonstrerar en modern, distribuerad gästboksapplikation byggd för **OpenShift**. Systemet är designat enligt *cloud-native* principer och implementerar en robust arkitektur med fokus på skalbarhet, säkerhet och prestanda.

## 🚀 Teknisk Stack & Arkitektur

Applikationen är uppdelad i tre logiska lager som samverkar i ett OpenShift-kluster:

*   **Frontend:** Nginx-baserad webbserver optimerad för OpenShift DNS-uppslag.
*   **Backend:** Golang API som hanterar affärslogik och datakommunikation.
*   **Data Tier:** PostgreSQL för persistent lagring och Redis för distribuerad caching.

### Systemöversikt
```mermaid
graph TD
    User((Internet)) --> Route[OpenShift Route]
    Route --> FE_Svc[Frontend Service]
    FE_Svc --> FE_Pod[Frontend Pods - Nginx]
    FE_Pod --> BE_Svc[Backend Service]
    BE_Svc --> BE_Pod[Backend Pods - Golang]
    BE_Pod --> DB[(PostgreSQL)]
    BE_Pod --> Cache[(Redis Cache)]
```

---

## 🛠 Nyckelfunktioner

*   **CI/CD Automation:** GitHub Actions bygger, publicerar och deployar vid push till `main`.
*   **Container Optimization:** Använder *multi-stage builds* (Red Hat UBI-images) för att minimera attackytan och hålla image-storleken nere.
*   **State Management:** Implementerad persistent lagring (PV/PVC) för databasstabilitet.
*   **Säkerhet:** Separation av känslig data via **Secrets** och applikationsinställningar via **ConfigMaps**.
*   **Service Discovery:** Sömlös intern kommunikation via OpenShift-klustrets inbyggda DNS.

---

## 📦 Komponenter & Konfiguration

### Backend (Golang)
API:et kräver följande miljövariabler för att etablera anslutningar:

| Variabel | Beskrivning | Standardvärde |
| :--- | :--- | :--- |
| `DB_HOST` | Hostname för PostgreSQL | `localhost` |
| `DB_USER` | Databasanvändare | `guestbook` |
| `REDIS_HOST` | Hostname för Redis cache | `localhost` |
| `PORT` | Lyssningsport | `8080` |

### Frontend (Nginx)
Konfigurerad för att använda klustrets DNS-resolver för att dynamiskt hitta backend-tjänsten:
```nginx
resolver dns-default.openshift-dns.svc.cluster.local valid=30s;
upstream backend {
    server backend:8080;
}
```

---

## 🤖 Automatisering (GitHub Actions)

Workflowet i `.github/workflows/main.yml` körs vid push till `main`:
1.  **Bygge:** container-images för frontend och backend.
2.  **Publicering:** images skickas till GitHub Container Registry.
3.  **Deploy:** manifesten i `deployment/` appliceras med `oc`. Kräver `OCP_TOKEN` och `OCP_SERVER` som GitHub Secrets.

Det finns inga automatiska tester, ingen linting och ingen säkerhetsskanning.

---

## 🚦 Komma igång

### Förutsättningar
*   Tillgång till ett OpenShift-kluster (eller OKD/Minishift).
*   `oc` CLI installerat.

### Installation i urval
1.  **Kloning:** `git clone https://github.com/arash00009/guestbook-automation-pipeline.git`
2.  **Deploy av databas:** Skapa PersistentVolumeClaims och kör PostgreSQL/Redis pods.
3.  **Konfiguration:** Applicera Secrets och ConfigMaps:
    ```bash
    oc create secret generic db-password --from-literal=username=guestbook --from-literal=password=YOUR_SECURE_PASS
    oc create secret generic redis-password --from-literal=password=YOUR_SECURE_PASS
    oc apply -f deployment/config.yaml
    ```
4.  **Exponering:** Skapa en Route för att nå frontend externt:
    ```bash
    oc expose svc/frontend
    ```

---

## 🧪 Verifiering & Testning

När systemet är uppe, använd följande för att verifiera hälsostatus:

```bash
# Kontrollera API-hälsa
curl -i http://<route-url>/health

# Verifiera Caching (titta efter X-Cache header)
curl -i http://<route-url>/api/stats
```

---

## 🧠 Reflektion & Designval
Som en del av arkitekturen har följande val gjorts:
*   **High Availability:** Backend är konfigurerad för horisontell skalning (2+ repliker).
*   **Caching Strategi:** Redis minskar belastningen på PostgreSQL för lästunga operationer (statistik).
*   **Säkerhet:** Lösenord injiceras som miljövariabler från Secrets i klustret. Tidigare versioner hade demolösenord incheckade som base64; de är borttagna och ska inte återanvändas.

---
*Skolprojekt och fork. Applikationskoden kommer från kursmaterialet av Jonas Björk, och andra studerande har bidragit (se commit-historiken). Vid frågor, vänligen kontakta Arash Rahimi: arash_rahimi92@hotmail.com.*

---
