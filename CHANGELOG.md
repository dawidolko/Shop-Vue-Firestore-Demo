# Changelog

What changed for the people who use the project. Versions follow [SemVer](https://semver.org).

## Unreleased

- New security rules: a person reads only their own account, cart, orders and addresses, and nobody makes themselves an administrator. Publish them in the Firebase console.
- The checkout no longer saves card details.
- The project has its own logo, shown at the top of the README.

## 1.1 (2026-12-07)

The Firestore shop demo runs in Docker, upgrades Firebase to 13 and gets the shared accessibility panel.

### Highlights
- Docker setup with build and run instructions.
- Firebase upgraded to 13 to clear critical advisories.
- Watermarked stock product photos replaced with placeholders.
- Shared accessibility panel.

### Added
- Docker setup with build and run instructions.
- Shared accessibility panel.
- Demo video in the README.

### Changed
- The Docker Compose project has an explicit name.
- README rewritten in the shared format; code comments in English.

### Fixed
- Firebase upgraded to 13 and the lockfile refreshed.
- Watermarked stock product photos replaced with placeholders.

**Live demo:** https://www.youtube.com/watch?v=WTi2i2wHPt0 (video)

**Full changelog:** https://github.com/dawidolko/Shop-Vue-Firestore-Demo/compare/ver1.0...ver1.1

## 1.0 (2026-02-15)

First release of the Firestore shop demo, a Vue.js store with admin and user panels on Firebase Firestore, built for the Non-relational Databases course.

### Highlights
- Admin and user panels with full CRUD on Firestore.
- Database security rules.
- Presentation and documentation of the CRUD operations.

### Added
- Admin and user panels with Firestore integration.
- Firestore rules file.
- Presentation and documentation.

### Fixed
- A service account key file removed from the repository.

**Live demo:** https://www.youtube.com/watch?v=WTi2i2wHPt0 (video)

**Full changelog:** https://github.com/dawidolko/Shop-Vue-Firestore-Demo/commits/ver1.0
