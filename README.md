# TryHackMe — Kestrel (Volt Labs) Writeup

> Machine CTF légale sur environnement d'entraînement. Toutes les actions ont été réalisées sur une box volontairement vulnérable, à but pédagogique.

**Difficulté :** Medium
**OS :** Ubuntu 24.04 LTS
**Thèmes :** Anonymous FTP · Source code review · SSRF · Tar wildcard privilege escalation

---

## TL;DR

1. **Recon** — FTP anonyme + SSH + HTTP (Gunicorn/Flask) ouverts.
2. **Loot** — Un `backup.tar.gz` récupéré via FTP anonyme → code source de l'app interne.
3. **Foothold** — SSRF dans le "URL Preview Service" pour contourner le filtre source-IP et lire une page admin → fuite de credentials SSH.
4. **User** — Connexion SSH `webdev` → `user.txt`.
5. **Root** — Cron root sur `/opt/backups` avec `tar *` → tar wildcard injection → bash SUID root → `root.txt`.

---

## 1. Reconnaissance

Scan complet des services avec `nmap`. Trois ports ouverts : **FTP (anonymous autorisé)**, SSH, et un serveur **Gunicorn** (donc une app Python/Flask derrière).

![nmap scan](images/01-nmap.png)

---

## 2. FTP anonyme — récupération du backup

Login en `anonymous`, et dans `/pub` un fichier `backup.tar.gz` que je télécharge.

![ftp anonymous](images/02-ftp-anon.png)

Après extraction, je lis le code source de l'app (`app.py`). Deux détails clés :

- `ALLOWED_HOSTS = {"kestrel.thm"}` et ce hostname **résout vers `127.0.0.1`**.
- Les **routes admin sont protégées par un contrôle source-IP (localhost uniquement)**.

➡️ Si le serveur lui-même requête une page admin, je passe le contrôle localhost. C'est un **SSRF**.

![source review](images/03-source-review.png)

---

## 3. Foothold — SSRF → fuite de credentials

L'app expose un "URL Preview Service" : on lui donne une URL et **c'est le serveur** qui va la chercher.

![ssrf form](images/04-ssrf-form.png)

Je lui fais requêter la route admin interne (`http://kestrel.thm/admin/notes`). Comme la requête part de `127.0.0.1`, le contrôle source-IP est contourné → la note interne me donne les credentials SSH : `webdev : V0ltLabs#summer`.

![ssrf creds leak](images/05-ssrf-creds-leak.png)

> **Pourquoi ça marche ?** L'app vérifie *qui* fait la requête (source-IP), pas *ce qui* est demandé. Via le preview, c'est le serveur (localhost) qui requête la page admin à ma place.

---

## 4. User flag

Connexion SSH avec les credentials récupérés.

![ssh webdev](images/06-ssh-webdev.png)

![user flag](images/07-user-flag.png)

---

## 5. Privilege escalation — Tar wildcard injection

Dans les cron système, un job tourne **en tant que root** :
`cd /opt/backups && tar czf /var/backups/uploads.tgz *`

![cron job](images/08-cron-job.png)

Le `*` est le problème : `tar` traite les **noms de fichiers comme des arguments**. En créant des fichiers nommés comme des options `tar` dans `/opt/backups` (où `webdev` peut écrire), le wildcard les injecte dans la commande lancée par root.

Les fichiers piégés + le script exécuté :

![tar wildcard files](images/09-tar-wildcard-files.png)
![shell script](images/10-shell-script.png)

Au prochain passage du cron, root exécute `shell.sh`, qui crée une copie **SUID** de bash. Je la lance avec `-p` → shell root.

![rootbash](images/11-rootbash.png)

![root flag](images/12-root-flag.png)

---

## Remédiations

| Vulnérabilité | Correctif |
|---|---|
| FTP anonyme exposant un backup | Désactiver l'accès anonyme ; ne jamais stocker de code/secrets sur un partage public |
| Secrets dans le code source | Externaliser les credentials (vault, variables d'env) ; rotation des mots de passe |
| SSRF (contrôle source-IP) | Valider la destination, pas seulement la source ; bloquer loopback/IP internes |
| Cron `tar *` en root | Chemins absolus explicites, `--` avant les arguments, ou `find ... -print0` ; pas de wildcard dans un job privilégié |

---

## Compétences mises en œuvre

Énumération réseau · Analyse de code source · Exploitation **SSRF** pour contournement de contrôle d'accès · **Tar wildcard injection** (privesc Linux) · Rédaction de rapport & remédiations.

---

*Writeup réalisé dans le cadre d'un apprentissage en cybersécurité (TryHackMe).*
