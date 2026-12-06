# Intégration Home Assistant ZTE H186 (HACS)

[![Sponsor sur GitHub](https://img.shields.io/badge/%E2%9D%A4%20Sponsor%20sur%20GitHub-EA4AAA?style=for-the-badge&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/Ebenhoeh80)
[![Faire un don via PayPal](https://img.shields.io/badge/%E2%9D%A4%20Faire%20un%20don-PayPal-00457C.svg?style=for-the-badge&logo=paypal&logoColor=white)](https://www.paypal.com/pool/9p84qTHCFr?sr=wccr)
[![Offrez-moi un café](https://img.shields.io/badge/%E2%98%95%20Offrez--moi%20un%20caf%C3%A9-FFDD00.svg?style=for-the-badge&logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/daneben)

<p align="center">

  <img src="images/icon.png" alt="ZTE H186 DSL Modem" width="240">
</p>

[![hacs_badge](https://img.shields.io/badge/HACS-Custom-orange.svg)](https://github.com/hacs/default)
[![GitHub Release](https://img.shields.io/github/v/release/Ebenhoeh80/zte-h186)](https://github.com/Ebenhoeh80/zte-h186/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Quality Scale: Gold](https://img.shields.io/badge/Quality%20Scale-Gold-ffd700.svg)](https://developers.home-assistant.io/docs/core/integration-quality-scale/)
[![Languages: en, de, fr, es](https://img.shields.io/badge/Languages-en%20%7C%20de%20%7C%20fr%20%7C%20es-brightgreen.svg)](#-internationalisation-i18n)

[English](README.md) · [Deutsch](README.de.md) · **Français** · [Español](README.es.md)

Une intégration personnalisée asynchrone pour le **modem DSL ZTE H186**. Lit la télémétrie de ligne DSL en temps réel (débits de synchronisation, marge SNR, atténuation, compteurs d'erreurs CRC/FEC, profil de transmission et temps de fonctionnement Showtime) directement depuis l'interface web locale du modem.

---

## 🚀 Fonctionnalités

- **Configuration via l'interface UI (Config Flow)** : Configuration rapide directement dans l'interface utilisateur de Home Assistant (*Paramètres > Appareils et services > Ajouter une intégration*). Aucun YAML requis.
- **Flux de Reconfiguration** : Modifiez l'adresse IP, le nom d'hôte ou le mot de passe sans perdre vos identifiants d'entité, historiques ou tableaux de bord.
- **Flux d'Options** : Intervalle de scrutation configurable de 15 à 600 secondes (par défaut : 60 secondes).
- **Mise en cache de session & Efficacité** : Maintient la session active et gère automatiquement les expirations de session, sans surcharger inutilement le modem.
- **Prise en charge intégrale des 4 langues (i18n)** : Affichage automatique en anglais, allemand, français ou espagnol selon la langue de votre profil Home Assistant.
- **27 capteurs complets** :
  - **Bande passante et synchronisation** : Débit de synchronisation montant et descendant (Mbit/s), capacité maximale atteignable (Mbit/s), utilisation de la ligne (%).
  - **Qualité du signal** : Marge de bruit (SNR en dB), atténuation de ligne (dB), puissance de transmission (dBm).
  - **Trames & Latence** : Profil DSL (ex. 17a, 35b Supervectoring), standard de modulation (VDSL2), chemin de données (Fast/Interleaved), profondeur et délai d'entrelacement (ms), protection contre le bruit impulsionnel (INP en symboles).
  - **Temps de fonctionnement & Erreurs** : Durée de synchronisation Showtime, erreurs CRC non corrigées montantes et descendantes, erreurs binaires FEC corrigées montantes et descendantes.
- **Capteurs binaires** :
  - `dsl_link` : État de la liaison physique DSL.
  - `line_noise_warning` : Alerte si la marge de bruit descend en dessous de 6,0 dB.
- **Bouton d'action** :
  - `refresh_stats` : Déclenche une interrogation immédiate du modem, manuellement ou depuis des automatisations.
- **Diagnostics complets** : Exportez des journaux de diagnostic assainis (mots de passe automatiquement masqués) en un clic depuis la page de l'appareil.

---

## 📦 Installation via HACS

### Méthode 1 : dépôt personnalisé HACS (recommandée)

1. Ouvrez **Home Assistant**.
2. Allez dans **HACS** > **Intégrations**.
3. Cliquez sur le menu à trois points (⋮) en haut à droite et choisissez **Dépôts personnalisés**.
4. Saisissez l'URL du dépôt :
   ```text
   https://github.com/Ebenhoeh80/zte-h186
   ```
5. Sélectionnez le type **Intégration** et cliquez sur **Ajouter**.
6. Recherchez **ZTE H186 DSL Modem** et cliquez sur **Télécharger**.
7. Redémarrez Home Assistant.

### Méthode 2 : installation manuelle

1. Téléchargez l'archive de release `zte_h186.zip` la plus récente.
2. Copiez le dossier `custom_components/zte_h186` dans votre répertoire Home Assistant :
   ```text
   /config/custom_components/zte_h186
   ```
3. Redémarrez Home Assistant.

---

## ⚙️ Configuration

1. Dans Home Assistant, allez dans **Paramètres** > **Appareils et services**.
2. Cliquez sur **Ajouter une intégration** en bas à droite et recherchez **ZTE H186 DSL Modem**.
3. Renseignez les détails de connexion :
   - **Adresse IP ou nom d'hôte** : `<MODEM-LAN-IP>` (l'adresse IP de gestion locale de votre modem)
   - **Nom d'utilisateur** : `admin` (par défaut)
   - **Mot de passe** : le mot de passe d'administration web de votre modem
4. Cliquez sur **Valider**. Home Assistant vérifie la connexion et crée automatiquement l'appareil et toutes les entités.

> 💡 **Câblage physique & configuration** : Pour un guide complet sur le câblage des ports (WAN rouge, LAN jaune, DSL gris), la désactivation du serveur DHCP interne du modem et l'attribution d'une IP de gestion statique, consultez le [Guide de câblage et de gestion locale](docs/fr/HomeAssistant.md#câblage-et-gestion-locale-du-modem).

### Options

Dans la boîte de dialogue **Configurer** de l'intégration, vous pouvez modifier :

- **Intervalle d'actualisation (secondes)** : fréquence d'interrogation du modem, de 15 à 600 secondes (par défaut : 60).
- **Libérer la session du modem après chaque mise à jour** (par défaut : désactivé) : le modem n'autorise qu'une seule session d'administration. Lorsque cette option est activée, Home Assistant se déconnecte du modem après chaque mise à jour, afin que vous puissiez ouvrir à tout moment son interface web. Cela représente environ six requêtes par mise à jour au lieu d'une ; utilisez donc un intervalle d'actualisation de 120 secondes ou plus.

---

## 📊 Répertoire des entités

| Modèle d'ID d'entité | Type | Unité | Description |
|---|---|---|---|
| `sensor.zte_h186_downstream_sync` | Capteur | Mbit/s | Débit de synchronisation descendant actuel |
| `sensor.zte_h186_upstream_sync` | Capteur | Mbit/s | Débit de synchronisation montant actuel |
| `sensor.zte_h186_downstream_max` | Capteur | Mbit/s | Débit descendant maximal atteignable |
| `sensor.zte_h186_upstream_max` | Capteur | Mbit/s | Débit montant maximal atteignable |
| `sensor.zte_h186_downstream_capacity_ratio` | Capteur (Diag.) | % | Rapport synchronisation descendante / capacité |
| `sensor.zte_h186_downstream_snr` | Capteur | dB | Marge de bruit SNR descendante |
| `sensor.zte_h186_upstream_snr` | Capteur | dB | Marge de bruit SNR montante |
| `sensor.zte_h186_downstream_attenuation` | Capteur | dB | Atténuation de ligne descendante |
| `sensor.zte_h186_upstream_attenuation` | Capteur | dB | Atténuation de ligne montante |
| `sensor.zte_h186_downstream_power` | Capteur (Diag.) | dBm | Puissance d'émission descendante |
| `sensor.zte_h186_upstream_power` | Capteur (Diag.) | dBm | Puissance d'émission montante |
| `sensor.zte_h186_profile` | Capteur | - | Profil de porteuse DSL (ex. 17a, 35b) |
| `sensor.zte_h186_modulation` | Capteur | - | Standard de modulation (ex. VDSL2) |
| `sensor.zte_h186_dsl_status` | Capteur (Énumération) | - | État de la liaison DSL : `connected`, `disconnected`, `initializing`, `idle`, `no_signal`, `disabled` (localisé) |
| `sensor.zte_h186_showtime` | Capteur (Diag.) | s | Durée continue du temps de fonctionnement Showtime |
| `sensor.zte_h186_downstream_crc` | Capteur (Diag.) | erreurs | Erreurs CRC descendantes non corrigées |
| `sensor.zte_h186_upstream_crc` | Capteur (Diag.) | erreurs | Erreurs CRC montantes non corrigées |
| `sensor.zte_h186_downstream_fec` | Capteur (Diag.) | erreurs | Erreurs FEC descendantes corrigées |
| `sensor.zte_h186_upstream_fec` | Capteur (Diag.) | erreurs | Erreurs FEC montantes corrigées |
| `binary_sensor.zte_h186_dsl_link` | Capteur binaire | - | Connectivité physique active de la liaison |
| `binary_sensor.zte_h186_line_noise_warning` | Capteur binaire | - | Alerte déclenchée lorsque SNR < 6,0 dB |
| `button.zte_h186_refresh_stats` | Bouton | - | Déclenchement immédiat d'une interrogation de télémétrie |

*Remarque : les métriques techniques de trame (`interleave_depth`, `interleave_delay`, `inp`, `data_path`, `link_encapsulation`) sont rangées dans la catégorie Diagnostic afin de garder un tableau de bord par défaut épuré.*

---

## 🖥️ Appareils pris en charge

Cette intégration est développée et vérifiée avec le modem DSL **ZTE H186A** VDSL2/ADSL2+ (le modèle fourni par le FAI allemand 1&1 et les variantes GENEXIS qui embarquent le même firmware web ZTE). Elle communique **uniquement avec l'interface web locale** du modem — aucun compte cloud n'est impliqué.

Elle devrait fonctionner avec d'autres modems DSL ZTE qui utilisent les mêmes points de terminaison de firmware `getpage.lua` / `internet_dsl_interface_lua.lua` et la même poignée de main de connexion `_sessionTmpToken` + `SHA-256(password + challenge)`. Si vous confirmez un autre modèle, ouvrez un ticket afin qu'il soit répertorié.

## 🔧 Fonctions prises en charge

- **Télémétrie de ligne DSL en lecture seule** — l'intégration ne fait que *lire* les statistiques de ligne ; elle ne modifie jamais la configuration du modem.
- 27 capteurs, 2 capteurs binaires et 1 bouton d'action (voir le [Répertoire des entités](#-répertoire-des-entités)).
- Flux de reconfiguration (modification de l'hôte ou des identifiants), flux d'options (intervalle d'interrogation), flux de réauthentification et diagnostics téléchargeables.

## 🔄 Mise à jour des données

L'intégration utilise une **interrogation locale**. Un `DataUpdateCoordinator` récupère toutes les statistiques de ligne en une seule requête authentifiée, à intervalle fixe (par défaut **60 s**, configurable de 15 à 600 s via le flux d'options). La session authentifiée est mise en cache et rétablie automatiquement après un délai d'expiration côté modem ; chaque interrogation n'est donc qu'une requête légère. Le bouton **Actualiser les stats DSL maintenant** déclenche une interrogation immédiate à la demande.

Si une interrogation échoue, les entités deviennent `unavailable` et l'échec est journalisé une seule fois ; une connexion refusée est retentée une fois à l'interrogation suivante (le modem n'autorise qu'une session admin, une session occupée est donc la cause habituelle) ; seules deux connexions refusées consécutives déclenchent le flux de réauthentification de Home Assistant, au lieu de réessayer indéfiniment.

## 💡 Cas d'usage & exemples d'automatisation

**Notifier lorsque la ligne DSL tombe :**
```yaml
automation:
  - alias: "Ligne DSL perdue"
    triggers:
      - trigger: state
        entity_id: binary_sensor.zte_h186_dsl_link
        to: "off"
        for: "00:01:00"
    actions:
      - action: notify.mobile_app_phone
        data:
          title: "Ligne DSL hors service"
          message: "La ligne DSL est déconnectée depuis plus d'une minute."
```

**Alerter en cas de dégradation de la qualité de la ligne (faible marge SNR) :**
```yaml
automation:
  - alias: "Alerte bruit DSL"
    triggers:
      - trigger: state
        entity_id: binary_sensor.zte_h186_line_noise_warning
        to: "on"
    actions:
      - action: notify.mobile_app_phone
        data:
          message: >
            La marge SNR est tombée sous 6 dB (descendant {{ states('sensor.zte_h186_downstream_snr') }} dB).
```

Les capteurs de long terme `débit de synchronisation`, `marge SNR` et `erreurs CRC/FEC` se prêtent aussi très bien aux cartes d'historique et de statistiques pour repérer une dégradation lente de la ligne sur plusieurs semaines.

## ⚠️ Limitations connues

- **Un modem par entrée de configuration.** Le firmware web du H186 n'autorise qu'une seule session web d'administration ; un second client (par ex. un navigateur connecté au modem) peut donc invalider la session de l'intégration jusqu'à la prochaine interrogation, qui se réauthentifie. Avec l'option **Libérer la session du modem après chaque mise à jour** (voir Options), l'intégration se déconnecte après chaque mise à jour, de sorte que l'interface web reste libre entre-temps.
- **Verrouillage de connexion.** Le firmware verrouille temporairement le compte admin après des connexions échouées répétées (`DisplayLockTime`). Évitez les changements rapides d'identifiants.
- **Champs renseignés uniquement en Showtime.** Lorsque la ligne est coupée ou en phase d'entraînement, le modem omet la plupart des métriques ; ces capteurs affichent `unknown` jusqu'au retour de la ligne.
- **Lecture seule.** Les réglages du modem ne peuvent pas être modifiés par cette intégration, par conception.

## 🩺 Dépannage

| Symptôme | Cause probable / solution |
|---|---|
| La configuration échoue avec *"Invalid username or password"* | Vérifiez le mot de passe admin dans l'interface web du modem. Notez le verrouillage après des échecs répétés : attendez quelques minutes. |
| La configuration échoue avec *"Failed to connect"* | Vérifiez l'IP ou le nom d'hôte de gestion et que Home Assistant peut atteindre l'interface LAN du modem. |
| Les entités affichent `unavailable` | Une interrogation a échoué (redémarrage du modem, conflit de session, coupure réseau). Elles se rétablissent à la prochaine interrogation réussie ; consultez **Paramètres → Système → Journaux**. |
| L'intégration demande une réauthentification | Les identifiants enregistrés ont été rejetés : saisissez le mot de passe actuel dans la boîte de dialogue de réauthentification. |

Pour un rapport de bug, téléchargez les **Diagnostics** depuis la page de l'appareil (les identifiants sont masqués automatiquement) et joignez-les à un [ticket GitHub](https://github.com/Ebenhoeh80/zte-h186/issues).

## 🗑️ Suppression

Supprimez l'intégration depuis **Paramètres → Appareils et services → ZTE H186 DSL Modem → ⋮ → Supprimer**. Cela supprime l'entrée de configuration, son appareil et toutes les entités. Pour supprimer aussi le code, retirez-le depuis **HACS** (ou supprimez `custom_components/zte_h186` pour une installation manuelle), puis redémarrez Home Assistant.

---

## 🌐 Internationalisation (i18n)

L'intégration prend nativement en charge 4 langues :
- 🇬🇧 **Anglais (`en`)** – Langue source de référence
- 🇩🇪 **Allemand (`de`)** – Localisation technique précise
- 🇫🇷 **Français (`fr`)** – Traduction technique complète
- 🇪🇸 **Espagnol (`es`)** – Localisation technique en espagnol

Les traductions s'appliquent automatiquement à :
- Flux de configuration et dialogues de reconfiguration
- Dialogues du flux d'options
- Messages d'erreur et d'abandon
- Les 27 noms et descriptions de capteurs
- Attributs de diagnostic

Pour contribuer à des traductions supplémentaires, consultez [CONTRIBUTING.md](CONTRIBUTING.md).

---

## 🔒 Sécurité & architecture

- **Handshake par jeton de défi** : Implémente le véritable handshake ZTE en 5 étapes : décodage hexadécimal JavaScript de `_sessionTmpToken`, récupération du jeton de défi numérique, POST `SHA-256(password + challenge)`, conservation du cookie de session `SID` et amorçage de la session.
- **Protection des identifiants** : Les mots de passe ne sont jamais journalisés en clair. Les téléchargements de diagnostics masquent automatiquement tous les champs d'identifiants.
- **Données d'exécution** : Suit l'architecture moderne de Home Assistant avec `entry.runtime_data = coordinator`.

---

## 🗺️ Feuille de route et idées

Prévu et à l'étude — **mettez un 👍 sur ce qui compte pour vous** et proposez vos idées :

- 💡 Notification de réparation lorsque le modem est injoignable

➡️ Toutes les idées et le vote : **[Discussions → Ideas](https://github.com/Ebenhoeh80/zte-h186/discussions/categories/ideas)**

---

## 📄 Licence

Ce projet est sous licence MIT – voir [LICENSE](LICENSE).  
Copyright (C) 2026 Daniel Ebenhöh.

---

## ❤️ Soutenir le projet

<div align="center">

**Je développe et maintiens cette intégration sur mon temps libre et je prends en charge les frais de fonctionnement — mon temps, l'électricité ainsi que les outils de développement et le matériel informatique que j'utilise — de ma poche.**
Si elle vous fait gagner du temps ou vous évite des soucis, un petit don volontaire aide à faire vivre le projet. Chaque contribution, même modeste, est très appréciée. Merci ! 🙏

Le parrainage est volontaire et ne donne droit à aucun support, fonctionnalité ni délai de réponse.

</div>

[![Sponsor sur GitHub](https://img.shields.io/badge/%E2%9D%A4%20Sponsor%20sur%20GitHub-EA4AAA?style=for-the-badge&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/Ebenhoeh80)
[![Faire un don via PayPal](https://img.shields.io/badge/%E2%9D%A4%20Faire%20un%20don-PayPal-00457C.svg?style=for-the-badge&logo=paypal&logoColor=white)](https://www.paypal.com/pool/9p84qTHCFr?sr=wccr)
[![Offrez-moi un café](https://img.shields.io/badge/%E2%98%95%20Offrez--moi%20un%20caf%C3%A9-FFDD00.svg?style=for-the-badge&logo=buymeacoffee&logoColor=black)](https://buymeacoffee.com/daneben)
