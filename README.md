# CVEille

Veille quotidienne automatisée sur les vulnérabilités CVE ciblant les technologies Spring Boot et Angular. Les données proviennent du NIST NVD 2.0, du catalogue CISA KEV et des scores FIRST EPSS.

**Dashboard en ligne** : [https://florianppn.github.io/CVEille/](https://florianppn.github.io/CVEille/)

---

<!-- CVEILLE_SUMMARY_START -->
### Top 8 des menaces les plus dangereuses et prioritaires

> **Dernière synchronisation** : `2026-12-05T14:57:56.997079635Z`

| CVE ID | Sévérité | CVSS | EPSS | KEV | Stack | Description |
|---|---|---|---|---|---|---|
| [CVE-2026-134292](https://nvd.nist.gov/vuln/detail/CVE-2026-134292) | `CRITICAL` | 9.8 | 0.7% | Non | `javascript` | SurrealDB 1.0.0 before 4.0.0 contains a capability check bypass in its embe... |
| [CVE-2026-112788](https://nvd.nist.gov/vuln/detail/CVE-2026-112788) | `CRITICAL` | 9.8 | 0.4% | Non | `kubernetes, docker` | Missing Authentication for Critical Function in Apache Texera (incubating).... |
| [CVE-2026-137090](https://nvd.nist.gov/vuln/detail/CVE-2026-137090) | `CRITICAL` | 9.8 | 2.3% | Non | `node.js` | build-git-clone before 1.0.4 contains an OS command injection vulnerability... |
| [CVE-2026-115867](https://nvd.nist.gov/vuln/detail/CVE-2026-115867) | `CRITICAL` | 9.8 | 0.9% | Non | `nginx` | The Database for Contact Form 7, WPforms, Elementor forms plugin for WordPr... |
| [CVE-2026-58982](https://nvd.nist.gov/vuln/detail/CVE-2026-58982) | `CRITICAL` | 9.8 | 0.7% | Non | `java` | In isEapOnlySafeMethod of EapSessionConfig.java, there is a possible permis... |
| [CVE-2026-58983](https://nvd.nist.gov/vuln/detail/CVE-2026-58983) | `CRITICAL` | 9.8 | 0.7% | Non | `java` | In isEapOnlySafeMethod of EapSessionConfig.java, there is a possible permis... |
| [CVE-2026-142005](https://nvd.nist.gov/vuln/detail/CVE-2026-142005) | `CRITICAL` | 9.8 | 1.2% | Non | `java` | Wren:AM up to and including 15.3.0 deserializes the jato.clientSession requ... |
| [CVE-2026-18168](https://nvd.nist.gov/vuln/detail/CVE-2026-18168) | `CRITICAL` | 9.8 | 1.2% | Non | `javascript` | IBM Financial Transaction Manager (FTM) 4.0.6.0 through 4.0.6.0 iFix6, 4.0.... |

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
