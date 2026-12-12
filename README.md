<div align="center">

<img src="logo.png" width="120" alt="Corral logo">

# Corral

**A fast, all-in-one local PHP development environment for Windows.**

Sites, PHP, Node, databases, mail and more, in one app. No XAMPP, no manual config.

[![Download](https://img.shields.io/github/v/release/codingspider/corral?label=Download&style=for-the-badge&color=f5a623)](https://github.com/codingspider/corral/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/codingspider/corral/total?style=for-the-badge)](https://github.com/codingspider/corral/releases)

**[⬇ Download the latest installer](https://github.com/codingspider/corral/releases/latest)**

</div>

---

## Install

1. Open the **[latest release](https://github.com/codingspider/corral/releases/latest)** and download `Corral-Setup-x.y.z.exe` under **Assets**.
2. Run the installer.
   If Windows shows *"Windows protected your PC"*, click **More info → Run anyway**. This appears because the installer is new and not yet code-signed.
3. Follow the first-run setup and click **Yes** on the Windows prompts (trusting the local HTTPS certificate and the one-time admin prompt for the hosts file).

Corral updates itself: when a new version is released, the app offers to install it.

## Requirements

- Windows 10 or 11, 64-bit
- An internet connection for first-time setup
- About 1 GB of free disk space, plus your databases
- Ports **80** and **443** free: quit Laravel Herd, XAMPP, WAMP, Laragon or IIS first

## Features

| | |
|---|---|
| **Sites** | Park a folder and every project inside becomes `project.test`. Link single folders, subdomains, 19 framework drivers (Laravel, WordPress, Symfony, Statamic, Drupal, Magento…) |
| **HTTPS** | One-click trusted local HTTPS, wildcard certificates, reverse proxies for Vite and friends |
| **Dashboard** | Every service Corral runs (nginx, PHP, mail, databases, queue workers) on one screen, with Start, Stop and Restart |
| **PHP** | PHP 7.4 – 8.5, global version or per-site, `php` / `composer` shims, php.ini editor |
| **Node** | Any Node.js version, per-site or from `.nvmrc` |
| **Databases & services** | MySQL, MariaDB, PostgreSQL, Redis, MongoDB, Meilisearch, MinIO, Laravel Reverb. Several versions side by side, one-click `.env` wiring |
| **phpMyAdmin** | Built in at `http://phpmyadmin.test`, no login needed |
| **Cron & queues** | Laravel scheduler, queue workers, Horizon and custom cron jobs, managed for you |
| **Mail** | Catches every email your app sends, with a built-in inbox |
| **Dumps & logs** | Live `dump()` / `dd()` viewer, query and log streaming, Laravel log viewer |
| **Sharing** | Share a local site publicly with one click |

## Reporting a problem

Open an **[issue](https://github.com/codingspider/corral/issues)** and include your Windows version, your Corral version (bottom of the sidebar) and what happened.

---

<div align="center">

© Rokon. All rights reserved.

</div>
