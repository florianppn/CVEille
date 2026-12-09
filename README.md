# CVEille

Veille quotidienne automatisée sur les vulnérabilités CVE ciblant les technologies Spring Boot et Angular. Les données proviennent du NIST NVD 2.0, du catalogue CISA KEV et des scores FIRST EPSS.

**Dashboard en ligne** : [https://florianppn.github.io/CVEille/](https://florianppn.github.io/CVEille/)

---

<!-- CVEILLE_SUMMARY_START -->
### Top 8 des menaces les plus dangereuses et prioritaires

> **Dernière synchronisation** : `2026-12-09T19:48:32.249280491Z`

| CVE ID | Sévérité | CVSS | EPSS | KEV | Stack | Description |
|---|---|---|---|---|---|---|
| [CVE-2026-85282](https://nvd.nist.gov/vuln/detail/CVE-2026-85282) | `CRITICAL` | 10.0 | 0.6% | Non | `javascript, node.js` | Enclave is a secure JavaScript sandbox designed for safe AI agent code exec... |
| [CVE-2026-85283](https://nvd.nist.gov/vuln/detail/CVE-2026-85283) | `CRITICAL` | 10.0 | 0.8% | Non | `javascript, node.js` | Enclave is a secure JavaScript sandbox designed for safe AI agent code exec... |
| [CVE-2026-133354](https://nvd.nist.gov/vuln/detail/CVE-2026-133354) | `CRITICAL` | 9.9 | 0.7% | Non | `kubernetes` | A privilege escalation flaw was found in OpenShift Operator Lifecycle Manag... |
| [CVE-2026-136558](https://nvd.nist.gov/vuln/detail/CVE-2026-136558) | `CRITICAL` | 9.9 | 1.3% | Non | `kubernetes` | Incorrect authorization in Microsoft Azure Kubernetes Service allows an aut... |
| [CVE-2026-48739](https://nvd.nist.gov/vuln/detail/CVE-2026-48739) | `CRITICAL` | 9.9 | 0.9% | Non | `docker` | Coolify is an open-source and self-hostable tool for managing servers, appl... |
| [CVE-2026-59737](https://nvd.nist.gov/vuln/detail/CVE-2026-59737) | `CRITICAL` | 9.9 | 0.9% | Non | `docker` | Coolify is an open-source and self-hostable tool for managing servers, appl... |
| [CVE-2026-137090](https://nvd.nist.gov/vuln/detail/CVE-2026-137090) | `CRITICAL` | 9.8 | 2.3% | Non | `node.js` | build-git-clone before 1.0.4 contains an OS command injection vulnerability... |
| [CVE-2026-115867](https://nvd.nist.gov/vuln/detail/CVE-2026-115867) | `CRITICAL` | 9.8 | 0.9% | Non | `nginx` | The Database for Contact Form 7, WPforms, Elementor forms plugin for WordPr... |

*Données détaillées historisées chaque jour dans [`data/`](data/) • Alimenté par NVD 2.0, CISA KEV & EPSS*
<!-- CVEILLE_SUMMARY_END -->

---

## Structure

```
├── backend/    # Service Spring Boot (ingestion NVD/KEV/EPSS, analyse, export JSON)
├── frontend/   # Dashboard statique (HTML, CSS, JS) hébergé sur GitHub Pages
└── data/       # Historique quotidien des vulnérabilités au format JSON (14 fichiers max / 2 semaines)
```

## Stack surveillée

- **Backend** : Java, Spring, Spring Boot, Spring Security, Tomcat, Hibernate, Jackson, Log4j, Logback
- **Frontend** : JavaScript, TypeScript, Angular, RxJS, Node.js, npm
- **Infrastructure** : Docker, Kubernetes, PostgreSQL, Nginx, Keycloak

*Configurable dans `backend/src/main/resources/application.yml`.*

## Lancement local

### Backend (Java 25 / Maven)

```bash
cd backend

# Lancer la synchronisation
mvn spring-boot:run -Dspring-boot.run.arguments="--sync"

# Exécuter les tests unitaires
mvn test
```

### Frontend

```bash
python3 -m http.server 3000 --directory frontend
# Ouvrir http://localhost:3000
```

## Licence

[MIT](LICENSE)
