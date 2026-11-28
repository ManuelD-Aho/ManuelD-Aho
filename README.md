<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg">
    <img alt="PaulFolio — ManuelD-Aho, Développeur Full-Stack et Mobile — Le travail d'abord." src="./assets/banner-light.svg" width="100%">
  </picture>
</div>

<p align="center">
  <a href="#projets-phares"><strong>01 · Projets phares</strong></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="#depots-publics"><strong>02 · Dépôts publics</strong></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="#stack-et-ingenierie"><strong>03 · Stack &amp; ingénierie</strong></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="#contact"><strong>04 · Contact</strong></a>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <a href="mailto:ahoemmanuel30@gmail.com"><strong>ahoemmanuel30@gmail.com</strong></a>
</p>

---

Je suis **ManuelD-Aho** (`PaulFolio`), développeur **Full-Stack & Mobile**. Je conçois des produits complets — des applications mobiles **offline-first** chiffrées localement (Kotlin / Jetpack Compose, Flutter / Dart) aux plateformes web **TypeScript / Next.js / React** et APIs **Node.js / NestJS / Spring Boot** — avec une attention particulière portée aux frontières d'architecture, à la sécurité locale et aux vérifications automatisées en CI.

> **Pour les recruteurs et équipes techniques** — Mes projets les plus récents sont actuellement en dépôts privés (accès ou démonstration technique disponibles sur simple demande par email). La section **[02 · Dépôts publics](#depots-publics)** rassemble les dépôts ouverts directement consultables sur GitHub.

<br/>

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/pillars-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/pillars-light.svg">
    <img alt="Quatre axes d'ingénierie : Mobile et Offline, Web et Produit, Backend et Sécurité, Qualité et DevOps" src="./assets/pillars-light.svg" width="100%">
  </picture>
</div>

<br/>

<a id="projets-phares"></a>

<div>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/sec-01-projets-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/sec-01-projets-light.svg">
    <img alt="01 — Projets phares" src="./assets/sec-01-projets-light.svg" width="100%">
  </picture>
</div>

<br/>

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>Filys (Android)</strong> &nbsp;<code>Privé · v2.1.0</code><br/>
      <sub>Mobile natif · Indexation locale &amp; préparation hors ligne</sub>
      <br/><br/>
      Application Android native indexant et préparant des fichiers locaux sans <strong>aucune permission réseau</strong>, garantie à la compilation par une tâche Gradle dédiée (<code>verifyZeroNetworkPermissions</code>).
      <ul>
        <li>Index binaire plat en <em>Structure of Arrays</em> vérifié par <code>CRC32</code> et recherche multi-opérateurs sans allocation (<code>ext:</code>, <code>size:</code>, <code>dm:</code>).</li>
        <li>Pipeline de préparation en 8 étapes : fusion audio <code>.opus</code> → <code>.m4a</code> (Media3), fusion PDF, nettoyage EXIF/GPS, bordereau <code>SHA-256</code> et Sas PII réversible.</li>
        <li>APK release minifié R8 de <strong>3,38 Mo</strong>, 8 suites JUnit 4.</li>
      </ul>
      <code>Kotlin 2.3</code> <code>Jetpack Compose</code> <code>Material 3</code> <code>Media3</code> <code>PdfBox-Android</code> <code>Coil 3</code>
    </td>
    <td width="50%" valign="top">
      <strong>PaTef — Ma Caisse</strong> &nbsp;<code>Privé · v3.1.0</code><br/>
      <sub>Mobile Cross-Platform · Gestion financière chiffrée hors ligne</sub>
      <br/><br/>
      Application Flutter 100 % locale de suivi de trésorerie personnelle, sans serveur externe ni télémétrie, articulée autour de <strong>24 modules fonctionnels</strong>.
      <ul>
        <li>Isolation par espace de travail dans <code>Isar</code> et chiffrement au repos <strong>AES-256-GCM</strong> (segments JSON, sauvegardes <code>.bak</code>, notes et journaux).</li>
        <li>Génération de relevés PDF certifiés en isolate, import/export Excel &amp; JSON, PIN anti-brute-force et biométrie.</li>
        <li>5 règles de frontières inter-couches vérifiées en CI et variantes Android ARM64 <code>prod</code> / <code>beta</code>.</li>
      </ul>
      <code>Flutter 3.47</code> <code>Dart 3.13</code> <code>Riverpod</code> <code>Isar</code> <code>AES-256-GCM</code> <code>GitHub Actions</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong>Craft Your Career</strong> &nbsp;<code>Privé</code><br/>
      <sub>SaaS Web Full-Stack · Éditeur de CV ATS &amp; PDF WASM</sub>
      <br/><br/>
      Créateur de CV optimisé ATS avec aperçu temps réel, <strong>20 modèles synchronisés</strong>, internationalisation en 5 langues, PWA et mode invité local.
      <ul>
        <li>Éditeur riche <code>Lexical</code> et export <strong>PDF vectoriel 100 % client</strong> via <code>@formepdf</code> (WebAssembly en Web Worker) + prévisualisation <code>pdfjs-dist</code>.</li>
        <li>API Gateway Node.js sur <strong>Google Cloud Run</strong>, <code>PostgreSQL 16</code>, <code>Google Cloud Storage</code> et authentification JWT + <code>scrypt</code>.</li>
        <li>Chaîne <code>verify:repo</code> : audits d'architecture, Vitest, Playwright E2E, snapshots visuels PDF et budgets de bundle.</li>
      </ul>
      <code>React 18</code> <code>TypeScript</code> <code>Vite 7</code> <code>WASM</code> <code>Cloud Run</code> <code>PostgreSQL 16</code> <code>Playwright</code>
    </td>
    <td width="50%" valign="top">
      <strong>SmartGuard Presence</strong> &nbsp;<code>Privé</code><br/>
      <sub>Backend distribué · Validation de présence anti-fraude</sub>
      <br/><br/>
      Système de gestion de présence combinant plusieurs preuves physiques et cryptographiques pour neutraliser l'usurpation et le rejeu.
      <ul>
        <li>Validation multi-facteurs : géofencing GPS, balises BLE, signatures cryptographiques <strong>Ed25519</strong> et proximité BLE mesh.</li>
        <li>Moteur pondéré de <em>Trust Score</em> avec challenge-response, empreinte d'appareil et journalisation d'audit.</li>
        <li>Architecture NestJS + panneau d'administration Next.js, cache Redis, temps réel Socket.io et documentation Swagger/OpenAPI.</li>
      </ul>
      <code>NestJS 10</code> <code>Next.js 16</code> <code>PostgreSQL 15</code> <code>Redis 7</code> <code>Ed25519</code> <code>Socket.io</code> <code>Docker</code>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong>MiageSondage</strong> &nbsp;<code>Privé</code><br/>
      <sub>Plateforme Web Temps Réel · Analytics &amp; Industrialisation</sub>
      <br/><br/>
      Plateforme de sondages, visualisations et administration temps réel industrialisée pour la production.
      <ul>
        <li>Exports PDF et PowerPoint (<code>@react-pdf/renderer</code>, <code>pptxgenjs</code>), cartographie Leaflet et WebSockets natifs (<code>ws</code>).</li>
        <li>Image <strong>Docker multi-stage Alpine &lt; 200 Mo</strong> en utilisateur non-root, durcissement Redis et analyse <code>CodeQL</code> à 0 alerte.</li>
        <li>Tests unitaires Vitest, E2E Playwright et campagnes de charge <code>k6</code> (<code>login-spike</code>, <code>survey-endurance</code>, <code>admin-analytics</code>).</li>
      </ul>
      <code>Next.js 16</code> <code>React 19</code> <code>Prisma</code> <code>MySQL</code> <code>Redis</code> <code>Docker</code> <code>k6</code>
    </td>
    <td width="50%" valign="top">
      <strong>Paul&apos;Folio</strong> &nbsp;<code>Privé</code><br/>
      <sub>Portfolio interactif · Infographies &amp; Design System</sub>
      <br/><br/>
      Plateforme web présentant mon parcours, mes compétences et une bibliothèque de ressources techniques, adossée à la charte <em>Grille &amp; Matière</em>.
      <ul>
        <li>Visualisations interactives (timeline, constellation de technologies, heatmap) et interface d'administration protégée via <code>NextAuth.js</code>.</li>
        <li>Validation stricte <code>Zod</code>, CSP avec nonces, conformité accessibilité <strong>WCAG 2.1 AA</strong>.</li>
        <li>Conteneurisation Docker, tests Vitest / Playwright et suivi de performance <code>Lighthouse CI</code>.</li>
      </ul>
      <code>Next.js 15</code> <code>TypeScript</code> <code>Tailwind CSS</code> <code>Prisma</code> <code>PostgreSQL</code> <code>Lighthouse CI</code>
    </td>
  </tr>
</table>

<br/>

<a id="depots-publics"></a>

<div>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/sec-02-publics-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/sec-02-publics-light.svg">
    <img alt="02 — Dépôts publics explorables" src="./assets/sec-02-publics-light.svg" width="100%">
  </picture>
</div>

<br/>

| Dépôt | Domaine | Stack principale | Points d'architecture vérifiables dans le code |
| :--- | :--- | :--- | :--- |
| **[`eduplatlearn`](https://github.com/ManuelD-Aho/eduplatlearn)** | API Backend | `Java` · `Spring Boot 3` · `JPA/Hibernate` | Clean Architecture en couches, pattern DTO complet, héritage JPA `JOINED`, `GlobalExceptionHandler` et Swagger UI. |
| **[`ParcAuto`](https://github.com/ManuelD-Aho/ParcAuto)** | Desktop & Métier | `Java` · `JavaFX` · `MySQL` · `Docker` | Architecture 4 couches (`Présentation / Service / DAO / Modèle`), contrôle d'accès RBAC à 4 rôles, suivi flotte, missions et TCO. |
| **[`GestionMySoutenance`](https://github.com/ManuelD-Aho/GestionMySoutenance)** | Web Full-Stack | `PHP 8.2` · `FastRoute` · `MySQL` · `Docker` | Authentification 2FA (TOTP + QR Code), génération PDF (`TCPDF`), export Excel (`PhpSpreadsheet`), tests `PHPUnit` *(2 forks)*. |
| **[`portfolio-electoral`](https://github.com/ManuelD-Aho/portfolio-electoral)** | Frontend Web | `Next.js` · `TypeScript` · `Tailwind` | App Router, API Routes, SEO dynamique (OG, sitemap, robots), mode sombre/clair, Framer Motion et manifeste PWA. |

<br/>

<a id="stack-et-ingenierie"></a>

<div>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/sec-03-stack-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/sec-03-stack-light.svg">
    <img alt="03 — Stack et disciplines d'ingénierie" src="./assets/sec-03-stack-light.svg" width="100%">
  </picture>
</div>

<br/>

| Axe | Technologies & outils utilisés sur mes projets |
| :--- | :--- |
| **Mobile & Offline-First** | `Kotlin` · `Jetpack Compose` · `Material 3` · `Android Media3` · `Coil 3` · `Flutter` · `Dart` · `Riverpod` · `Isar` · `AES-256-GCM` |
| **Frontend & Web** | `TypeScript` · `React 18/19` · `Next.js 15/16` · `Vite` · `Tailwind CSS` · `Radix UI` · `Zustand` · `TanStack Query` · `Lexical` · `Framer Motion` · `WebAssembly` |
| **Backend & Données** | `Node.js` · `NestJS` · `Java` · `Spring Boot 3` · `JPA / Hibernate` · `PHP 8.2` · `Prisma` · `PostgreSQL` · `MySQL` · `Redis` · `WebSockets` · `Socket.io` · `OpenAPI / Swagger` |
| **Sécurité, Tests & DevOps** | `Docker` · `Docker Compose` · `Google Cloud Run` · `GCS` · `GitHub Actions` · `Vitest` · `Playwright` · `k6` · `JUnit 4` · `PHPUnit` · `Lighthouse CI` · `CodeQL` · `Ed25519` |

<br/>

<a id="contact"></a>

<div>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/sec-04-approche-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="./assets/sec-04-approche-light.svg">
    <img alt="04 — Principes et contact" src="./assets/sec-04-approche-light.svg" width="100%">
  </picture>
</div>

<br/>

- **Frontières vérifiées plutôt que promises** — Les règles de couches (`PaTef`), l'absence totale de permission réseau (`Filys`), les budgets de bundle (`Craft Your Career`) et les images Docker durcies (`MiageSondage`) sont contrôlés automatiquement en CI.
- **Sécurité & sobriété par conception** — Chiffrement local `AES-256-GCM`, signatures `Ed25519`, exécution hors ligne quand le cloud n'apporte rien, et interfaces accessibles conformes WCAG.
- **Livraison de bout en bout** — De la modélisation des données et de l'identité visuelle jusqu'aux tests automatisés (unitaires, E2E, charge) et au déploiement reproductible.

<br/>

<div align="center">
  <a href="mailto:ahoemmanuel30@gmail.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/footer-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="./assets/footer-light.svg">
      <img alt="PaulFolio — Me contacter à ahoemmanuel30@gmail.com" src="./assets/footer-light.svg" width="100%">
    </picture>
  </a>
</div>
