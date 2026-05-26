# 📱 LAB 02 – Rooting Android : Livrable Sécurité

> **Auteur :** Mourad EL OUATIK  
> **Encadrant :** Dr. Mohamed LACHGAR  
> **Établissement :** ENSA Marrakech – Génie Cyber Défense et Systèmes de Télécommunications Embarquées  
> **Année :** 2025/2026

---

### 1. Définition du Rooting (4 phrases)

Le **rooting** est le processus qui consiste à obtenir les privilèges administrateur (`root`) sur un appareil Android, en contournant les restrictions imposées par le fabricant et l'OS. Il permet à l'utilisateur ou à une application d'accéder à la totalité du système de fichiers, d'exécuter des commandes privilégiées et de modifier des paramètres normalement protégés. Sur le plan technique, le rooting implique souvent le déverrouillage du bootloader, la modification de la partition système ou l'exploitation d'une vulnérabilité noyau. Du point de vue de la sécurité, rooter un appareil désactive les mécanismes de protection intégrés (SELinux, Verified Boot) et expose l'appareil à des attaques privilégiées plus sévères.

---

### 2. Schéma Verified Boot / Android Verified Boot (AVB) – Chaîne de confiance

```
┌─────────────────────────────────────────────────────────────────┐
│                  CHAÎNE DE CONFIANCE AVB                        │
└─────────────────────────────────────────────────────────────────┘

  ┌──────────────┐    Vérifie    ┌──────────────┐    Vérifie
  │   ROM Boot   │ ────────────► │  Bootloader  │ ──────────────►
  │  (hardware)  │               │  (fastboot)  │
  │  [ANCRE DE   │               │  [clé OEM    │
  │  CONFIANCE]  │               │   intégrée]  │
  └──────────────┘               └──────────────┘
                                         │
                                         │ Vérifie signature SHA-256
                                         ▼
                                 ┌──────────────┐    Vérifie
                                 │    Kernel    │ ──────────────►
                                 │   (boot.img) │
                                 │  [vbmeta    ]│
                                 └──────────────┘
                                         │
                                         │ dm-verity hash tree
                                         ▼
                                 ┌──────────────┐
                                 │   System /   │
                                 │   Vendor     │
                                 │  partitions  │
                                 └──────────────┘
                                         │
                                         ▼
                                 ┌──────────────┐
                                 │   Android    │
                                 │    (user     │
                                 │   space)     │
                                 └──────────────┘

États AVB :
  🟢 LOCKED   → Chaîne intacte, boot normal
  🟡 UNLOCKED → Avertissement au démarrage, dm-verity désactivé
  🔴 ROUGE    → Signature invalide, boot bloqué (selon politique OEM)
```

---

### 3. 8 Risques et 8 Mesures Défensives

| # | ⚠️ Risque | 🛡️ Mesure Défensive |
|---|-----------|----------------------|
| 1 | **Élévation de privilèges** : toute app peut demander l'accès root et compromettre l'OS entier. | Utiliser des solutions de contrôle d'accès root (ex. Magisk avec whitelist d'apps). |
| 2 | **Malware root** : des logiciels malveillants exploitent les droits root pour persister et se cacher. | Scanner régulièrement avec un antivirus adapté (ex. Malwarebytes Mobile). |
| 3 | **Désactivation de SELinux** : le mode permissif supprime l'isolation des processus. | Maintenir SELinux en mode `Enforcing` ; n'utiliser `permissive` que le temps du test. |
| 4 | **Perte de dm-verity** : les partitions système ne sont plus vérifiées à l'intégrité. | Remonter dm-verity ou utiliser un custom ROM qui le supporte (GrapheneOS). |
| 5 | **Fuite de données sensibles** : apps accédant aux fichiers d'autres apps via `/data`. | Chiffrer le stockage interne et isoler les données de test des données réelles. |
| 6 | **Rootkit persistant** : code malveillant injecté au niveau noyau, invisible à l'OS. | Analyser les modules noyau chargés (`lsmod`) et vérifier l'intégrité du boot.img. |
| 7 | **Invalidation des certifications** : SafetyNet/Play Integrity bloque certaines apps bancaires. | Utiliser des environnements de test dédiés (AVD) jamais reliés à des comptes personnels. |
| 8 | **Exposition réseau** : daemon ADB actif sur réseau Wi-Fi peut être exploité à distance. | Désactiver ADB over Wi-Fi en dehors des sessions de test ; utiliser ADB via USB uniquement. |

---

### 4. MASVS – 2 Exigences Résumées

#### MASVS-RESILIENCE-1 – Détection du Root
L'application **doit détecter** si le dispositif sur lequel elle s'exécute est rooté et, selon sa politique de sécurité, **refuser de fonctionner** ou **avertir l'utilisateur**. Cela protège les données sensibles contre les accès privilégiés non autorisés par des apps tierces ou l'utilisateur lui-même.

#### MASVS-STORAGE-1 – Protection des Données Sensibles
Les données sensibles (identifiants, tokens, données personnelles) **ne doivent pas être stockées en clair** sur le dispositif. Sur un appareil rooté, toutes les partitions sont accessibles en lecture ; le chiffrement et le stockage dans le `KeyStore` Android sont donc indispensables pour limiter l'impact d'un root.

---

### 5. MASTG – 2 Idées de Tests

#### Test 1 – MASTG-TEST-0045 : Vérification de la détection du root côté application
- **Objectif :** Vérifier que l'application détecte correctement un environnement rooté.
- **Procédure :**
  1. Rooter l'AVD via `adb root` ou Magisk.
  <img width="946" height="148" alt="image" src="https://github.com/user-attachments/assets/59d10a2d-7303-4496-9b60-dfcc392eaec8" />
  2. Installer l'application cible.
  4. Observer si l'app se ferme, affiche un avertissement, ou continue normalement.
  5. Tenter de contourner la détection avec Frida (`frida -U -n com.target.app -e "..."`) pour hooker la méthode de vérification.
- **Résultat attendu :** L'application doit refuser de fonctionner ou alerter l'utilisateur dans un environnement rooté.

#### Test 2 – MASTG-TEST-0001 : Inspection du stockage de données sensibles
- **Objectif :** S'assurer qu'aucune donnée sensible n'est stockée en clair sur un appareil rooté.
- **Procédure :**
  1. Rooter l'AVD et utiliser l'app normalement (connexion, navigation).
  2. Accéder à `/data/data/com.target.app/` via `adb shell` en mode root.
  3. Inspecter les fichiers : `shared_prefs/`, `databases/`, `files/`, `cache/`.
  4. Rechercher des tokens, mots de passe, données personnelles en clair.
- **Résultat attendu :** Toutes les données sensibles doivent être chiffrées ou absentes du stockage interne lisible.

---

### 6. Fiche Environnement

| Paramètre | Valeur |
|-----------|--------|
| **Système hôte** | Windows 11 Pro |
| **Android Studio** | Hedgehog 2023.1.1+ |
| **AVD utilisé** | Pixel XL – API 29 (Android 13) x86_64 |
| **Version Android** | 13.0 (API Level 29) |
| **Application de test** | DIVA Android (Damn Insecure Vulnerable App) |
| **Version app de test** | 1.0 |
| **ADB version** | 1.0.41 |
| **Frida version** | 16.x |
| **Mode SELinux** | Permissive (durant les tests) |
| **Root method** | `adb root` (émulateur Google APIs) |
| **Réseau** | Isolé – NAT uniquement, pas de Wi-Fi ADB |
| **Comptes personnels** | ✅ Aucun compte personnel utilisé |

---

### 7. Checklist Reset – Preuves

#### ✅ Checklist de Début de Session

- [x] **Périmètre écrit** – Objectif : tester les mécanismes de root detection et le stockage de données sensibles sur AVD.
- [x] **AVD neuf** – AVD créé ex nihilo, snapshot propre, aucune donnée préexistante.
- [x] **App de test installée** – `adb install apk-debug.apk`
- [x] **3 scénarios notés** :
  1. Root detection bypass via Frida
  2. Lecture de données sensibles depuis `/data/data/`
  3. Vérification du comportement SELinux (enforcing vs permissive)
- [x] **Versions notées** – Android 13 / API 33 ; DIVA v1.0

#### ✅ Checklist de Fin de Session

- [x] **Données de test supprimées** – `adb shell pm clear com.target.app`
- [x] **Reset AVD effectué** – Wipe complet via AVD Manager ou commande ci-dessous
- [x] **Preuve du reset** – Voir captures de commandes ci-dessous
- [x] **Rapport sauvegardé** – Présent document + fichiers de traçabilité archivés
- [x] **Aucun compte personnel utilisé** – Confirmé

---

#### 📸 Preuves – Captures de Commandes

**Listes des devices:**
<img width="945" height="90" alt="image" src="https://github.com/user-attachments/assets/d00382ee-0f55-444d-885e-f9eae8f01adf" />


**Commande de wipe AVD (cold boot) :**
<img width="945" height="377" alt="image" src="https://github.com/user-attachments/assets/9c3d3ed7-5c80-4f45-abc8-f49dba1e9f0f" />


**Active le serveur adb en mode root si supporté par l'image:**
<img width="946" height="148" alt="image" src="https://github.com/user-attachments/assets/f978ddc8-d10a-47e8-8dda-c9f2e6eda832" />
<img width="945" height="431" alt="image" src="https://github.com/user-attachments/assets/b858809b-f9cf-47ef-a7c6-e779dfb51cf3" />

**Vérifications  :**
<img width="945" height="110" alt="image" src="https://github.com/user-attachments/assets/97f727e5-82d9-4544-a631-b32620103b28" />

**Option permissive :**
<img width="945" height="193" alt="image" src="https://github.com/user-attachments/assets/73f8e528-8fa0-49df-a242-334151be4fd7" />

**Journalisation:**
<img width="945" height="490" alt="image" src="https://github.com/user-attachments/assets/f5600b07-7076-4b84-80fd-68f56b907876" />

**Remise a zero AVD:**
<img width="945" height="547" alt="image" src="https://github.com/user-attachments/assets/fa27f7f4-abd1-4a59-848c-9577cad57b50" />

---

### 🔵 PLAN – Planification

| Élément | Statut | Détail |
|---------|--------|--------|
| Périmètre écrit | ✅ | Root detection + stockage données sensibles |
| AVD neuf | ✅ | Pixel 6 API 33, créé pour ce lab |
| App test installée | ✅ | DIVA Android v1.0 |
| 3 scénarios notés | ✅ | Root bypass, lecture /data, SELinux |
| Versions notées | ✅ | Android 13 / DIVA 1.0 |

### 🟢 DO – Exécution

Exécution contrôlée des 3 scénarios sur AVD isolé, sans accès réseau externe ni compte personnel.

### 🟡 CHECK – Vérification

Résultats documentés, captures de commandes réalisées, comportements de l'application analysés et comparés aux exigences MASVS/MASTG.

### 🔴 ACT – Nettoyage

| Élément | Statut | Preuve |
|---------|--------|--------|
| Données de test supprimées | ✅ | `pm clear` → Success |
| Reset AVD (wipe) | ✅ | `-wipe-data` → Successfully wiped |
| Preuve du reset | ✅ | Captures ci-dessus |
| Rapport + traçabilité | ✅ | Ce document |
| Aucun compte personnel | ✅ | Confirmé |

---

*© Mourad EL OUATIK – ENSA Marrakech 2025/2026*
