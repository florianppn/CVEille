# CVEille

Veille quotidienne automatisée sur les vulnérabilités CVE ciblant les technologies Spring Boot et Angular. Les données proviennent du NIST NVD 2.0, du catalogue CISA KEV et des scores FIRST EPSS.

**Dashboard en ligne** : [https://florianppn.github.io/CVEille/](https://florianppn.github.io/CVEille/)

---

<!-- CVEILLE_SUMMARY_START -->
### Top 8 des menaces les plus dangereuses et prioritaires

> **Dernière synchronisation** : `2027-01-02T12:50:57.641004351Z`

| CVE ID | Sévérité | CVSS | EPSS | KEV | Stack | Description |
|---|---|---|---|---|---|---|
| [CVE-2026-161211](https://nvd.nist.gov/vuln/detail/CVE-2026-161211) | `CRITICAL` | 9.8 | 3.0% | **OUI** | `docker, java` | The Nu Html Checker (vnu) checks HTML, CSS, and SVG documents for conforman... |
| [CVE-2026-155117](https://nvd.nist.gov/vuln/detail/CVE-2026-155117) | `HIGH` | 7.8 | 0.6% | **OUI** | `npm` | A vulnerability in the NuPoint Unified Messaging (NPM) component of Mitel M... |
| [CVE-2026-102738](https://nvd.nist.gov/vuln/detail/CVE-2026-102738) | `CRITICAL` | 10.0 | 0.7% | Non | `nginx` | NPMplus is a fork of Nginx Proxy Manager with expanded features. In version... |
| [CVE-2026-158912](https://nvd.nist.gov/vuln/detail/CVE-2026-158912) | `CRITICAL` | 10.0 | 2.9% | Non | `npm` | A command injection vulnerability, MTLVULN-1631, has been identified in the... |
| [CVE-2026-160651](https://nvd.nist.gov/vuln/detail/CVE-2026-160651) | `CRITICAL` | 10.0 | 1.3% | Non | `kubernetes` | sshpiper before 1.6.4 contains an authentication bypass vulnerability in th... |
| [CVE-2026-156530](https://nvd.nist.gov/vuln/detail/CVE-2026-156530) | `CRITICAL` | 9.9 | 0.7% | Non | `javascript` | OpenPanel before 3.38.0 contains a sandbox escape vulnerability in the webh... |
| [CVE-2026-161268](https://nvd.nist.gov/vuln/detail/CVE-2026-161268) | `CRITICAL` | 9.9 | 0.8% | Non | `javascript` | ArangoDB is a native multi-model database for documents, graphs, and key-va... |
| [CVE-2026-161273](https://nvd.nist.gov/vuln/detail/CVE-2026-161273) | `CRITICAL` | 9.9 | 0.6% | Non | `javascript` | ArangoDB is a native multi-model database for documents, graphs, and key-va... |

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
