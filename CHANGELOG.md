# Changelog

Toutes les modifications notables de ce projet sont documentées dans ce fichier.
Le format suit [Keep a Changelog](https://keepachangelog.com/fr/1.0.0/) et ce projet respecte le
[Semantic Versioning](https://semver.org/lang/fr/).

## [1.1.0] - 2026-12-14

Première version étiquetée du dépôt (le paquet Debian en préparation est en 1.1-1). Aucun changement
du logiciel : cette version concerne le site de présentation.

### Added

- Pages légales : mentions légales, confidentialité, conditions d'utilisation ; fichier `LICENSE` (MIT).
- Référencement : `robots.txt`, `sitemap.xml`, canonical, Open Graph et Twitter Card (image 1200 x 630).
- Favicon complet (SVG, ICO, apple-touch-icon, icônes 192/512, `manifest.webmanifest`).
- Pages 404 et d'erreur soignées ; mesure d'audience Umami (auto-hébergée, sans cookie).
- Configuration nginx de référence (`deploy/dnsmasq-webui.nginx`) : HSTS, CSP, `nosniff`, anti-iframe,
  fichiers cachés en 404, aucun PHP, gzip, cache des statiques.

### Changed

- Le site de présentation est dans `site/` (racine web). Auparavant la racine web était celle du
  dépôt : `.git`, `build.sh`, `packaging/` (dont les scripts PHP de l'application, exécutables par
  PHP-FPM) et `docs/` étaient atteignables. Seul `repo/` reste servi, par un `alias` dédié.
