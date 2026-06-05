# LAB 3 : Observation du trafic HTTP(S) Android avec Burp Suite

## Objectif

Observer et analyser le trafic HTTP et HTTPS émis par une application Android à l'aide de Burp Suite. Ce laboratoire couvre la configuration de l'environnement, l'interception du trafic, et la validation via certificat SSL.

## Prérequis

- Un ordinateur avec Burp Suite installé
- Un appareil Android ou un émulateur
- Une application Android à tester
- Un proxy configuré pour rediriger le trafic vers Burp Suite

## Étapes

1. Démarrer Burp Suite
   - Ouvrir Burp Suite et vérifier que le proxy est activé sur le port `8080`.

2. Configurer le proxy sur l'appareil Android
   - Paramétrer l'adresse IP de l'ordinateur hôte et le port `8080` dans les paramètres Wi-Fi.
   - S'assurer que l'appareil et l'ordinateur sont sur le même réseau.

3. Installer le certificat Burp sur Android
   - Depuis l'appareil Android, ouvrir le navigateur et accéder à `http://burp`.
   - Télécharger et installer le certificat CA de Burp Suite.
   - Nommer le certificat, par exemple `BurpCA`.

4. Intercepter le trafic HTTP(S)
   - Lancer l'application Android cible.
   - Dans Burp Suite, aller dans l'onglet `Proxy` > `Intercept`.
   - Activer l'interception si nécessaire.
   - Observer les requêtes HTTP/HTTPS qui transitent via le proxy.

5. Analyser les requêtes et les réponses
   - Vérifier les en-têtes HTTP, les paramètres, et les données échangées.
   - Identifier les endpoints contactés par l'application.
   - Déterminer si le trafic HTTPS est correctement décrypté grâce au certificat installé.

## Résultats attendus

- Le proxy Burp doit capter les requêtes envoyées par l'application Android.
- Les requêtes HTTP doivent s'afficher dans l'onglet `HTTP history`.
- Les requêtes HTTPS doivent être décryptées si le certificat Burp est installé avec succès.

## Captures d'écran

### Proxy Burp Suite en cours d'écoute

![Burp Suite Proxy actif](1.png)

### Trafic intercepté depuis l'application Android

![Trafic HTTP(S) intercepté](2.png)

## Remarques

- Si le trafic HTTPS ne s'affiche pas, vérifier que le certificat Burp est installé et que l'application n'utilise pas de pinning SSL.
- Pour des tests plus approfondis, utiliser l'onglet `Repeater` pour rejouer les requêtes.

---

**LAB 3** : Observation et analyse du trafic HTTP(S) Android avec Burp Suite.
