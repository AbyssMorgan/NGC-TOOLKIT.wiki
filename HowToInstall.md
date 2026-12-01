# Installation

#### Windows
1. Install Microsoft Visual C++ Redistributable for Visual Studio 2019 if you don't have
2. Install [NGC-UTILITIES v1.5.0](https://drive.google.com/file/d/1gEuVbLzm7Q-xzk6vFL-pF49Hc4Qul32v/view) once.
3. Install [NGC-TOOLKIT](https://github.com/AbyssMorgan/NGC-TOOLKIT/releases)

#### Linux

1. Install PHP for you distribution (8.4 - 8.6)
2. Download ``NGC-TOOLKIT-v3.0.0-PHP-8.6.ngcp``
3. Add executable permission via chmod +x ``NGC-TOOLKIT-v3.0.0-PHP-8.6.ngcp``
4. Run ``NGC-TOOLKIT-v3.0.0-PHP-8.6.ngcp``

This guide describes the installation of PHP 8.6 CLI with the following extensions:

### Required extensions

- `php8.6-cli`
- `php8.6-bcmath`
- `php8.6-bz2`
- `php8.6-curl`
- `php8.6-gd`
- `php8.6-intl`
- `php8.6-mbstring`
- `php8.6-sqlite3`
- `php8.6-zip`
- `php8.6-fileinfo`
- `php8.6-readline`

### Feature-specific extensions

- `php8.6-imagick` — required for media image processing on Linux and for the NGC face detector
- `php8.6-ftp` — required only for FTP Tools
- `php8.6-mysql` — provides PDO MySQL (`PDO_MySQL`), required only for MySQL Tools

For Debian and Ubuntu, package names use the PHP version prefix. On RPM-based distributions and Arch Linux, packages normally use names without the PHP version number.

> **Note:** `fileinfo` and `readline` are often included in the CLI/common package. The `imagick`, FTP and MySQL extensions are not needed to launch every basic function, but must be present before using the corresponding tools.

---

## 1. Debian 12 / Debian 13

PHP 8.6 availability in Debian repositories depends on the distribution version. You can use the PHP repository maintained by Ondřej Surý.

### Add the PHP repository

```bash
sudo apt update

sudo apt install -y \
    ca-certificates \
    curl \
    lsb-release

sudo curl -sSLo /tmp/debsuryorg-archive-keyring.deb \
    https://packages.sury.org/debsuryorg-archive-keyring.deb

sudo dpkg -i /tmp/debsuryorg-archive-keyring.deb

echo "deb [signed-by=/usr/share/keyrings/deb.sury.org-php.gpg] https://packages.sury.org/php/ $(lsb_release -sc) main" \
    | sudo tee /etc/apt/sources.list.d/php.list

sudo apt update
```

### Install PHP 8.6

```bash
sudo apt install -y \
    php8.6-cli \
    php8.6-bcmath \
    php8.6-bz2 \
    php8.6-curl \
    php8.6-gd \
    php8.6-intl \
    php8.6-mbstring \
    php8.6-sqlite3 \
    php8.6-zip \
    php8.6-imagick \
    php8.6-fileinfo \
    php8.6-readline \
    php8.6-ftp \
    php8.6-mysql
```

The `fileinfo` extension is included in `php8.6-common`.

### Verify the installation

```bash
php -v

php -m | grep -E 'bcmath|bz2|curl|gd|intl|mbstring|sqlite3|zip|imagick|ftp|mysql'
```

---

## 2. Ubuntu 22.04 / 24.04 / 26.04

For Ubuntu, the easiest solution is Ondřej Surý's PPA repository, for versions where it is available.

### Add the PHP repository

```bash
sudo apt update

sudo apt install -y software-properties-common

sudo add-apt-repository -y ppa:ondrej/php

sudo apt update
```

If the PPA does not yet provide packages for a particular Ubuntu version, check package availability in the `packages.sury.org` repository.

### Install PHP 8.6

```bash
sudo apt install -y \
    php8.6-cli \
    php8.6-bcmath \
    php8.6-bz2 \
    php8.6-curl \
    php8.6-gd \
    php8.6-intl \
    php8.6-mbstring \
    php8.6-sqlite3 \
    php8.6-zip \
    php8.6-imagick \
    php8.6-fileinfo \
    php8.6-readline \
    php8.6-ftp \
    php8.6-mysql
```

The `fileinfo` extension is included in `php8.6-common`.

### Verify the installation

```bash
php -v

php -m | grep -E 'bcmath|bz2|curl|gd|intl|mbstring|sqlite3|zip|imagick|ftp|mysql'
```

---

## 3. Fedora 44 / Fedora 45

PHP 8.6 is available in the official repositories of current Fedora releases.

### Installation

```bash
sudo dnf install -y \
    php-cli \
    php-bcmath \
    php-bz2 \
    php-curl \
    php-gd \
    php-intl \
    php-mbstring \
    php-pdo \
    php-sqlite3 \
    php-pecl-zip \
    php-pecl-imagick \
    php-common \
    php-mysqlnd
```

Some FTP builds include FTP in `php-common` or `php-cli`; if `php-ftp` is available in the enabled repositories, it may be installed separately. MySQL support is provided by `php-mysqlnd`/PDO MySQL.

Mapping of the required packages:

| Requirement | Fedora package |
|---|---|
| php8.6-cli | php-cli |
| php8.6-mbstring | php-mbstring |
| php8.6-readline | php-cli |
| php8.6-curl | php-curl |
| php8.6-sqlite3 | php-sqlite3 |
| php8.6-fileinfo | php-common |
| php8.6-imagick | php-pecl-imagick |
| php8.6-mysql | php-mysqlnd |
| php8.6-zip | php-pecl-zip |

You can check the PHP version and loaded modules:

```bash
php -v
php -m | grep -E 'bcmath|bz2|curl|gd|intl|mbstring|sqlite3|zip|imagick|ftp|mysql'
```

---

## 4. Rocky Linux / AlmaLinux / RHEL 8, 9 and 10

For Enterprise Linux distributions, using the Remi repository is recommended.

### Install repositories

Example for Rocky Linux and AlmaLinux 9:

```bash
sudo dnf install -y epel-release

sudo dnf install -y \
    https://rpms.remirepo.net/enterprise/remi-release-9.rpm

sudo dnf config-manager --set-enabled crb
```

For other versions, change the repository release number appropriately:

- EL 8 – `remi-release-8.rpm`
- EL 9 – `remi-release-9.rpm`
- EL 10 – `remi-release-10.rpm`

On RHEL, enable the appropriate CodeReady Builder repository instead of `crb`.

### Enable PHP 8.6

For systems using DNF 4:

```bash
sudo dnf module reset php -y

sudo dnf module switch-to php:remi-8.6/common -y
```

Fedora using DNF 5 requires a different module configuration procedure.

### Install the required extensions

```bash
sudo dnf install -y \
    php-cli \
    php-bcmath \
    php-bz2 \
    php-curl \
    php-gd \
    php-intl \
    php-mbstring \
    php-pdo \
    php-sqlite3 \
    php-pecl-zip \
    php-pecl-imagick \
    php-common \
    php-mysqlnd
```

`readline` is provided by `php-cli`, `fileinfo` by `php-common`, and MySQL support by `php-mysqlnd`/PDO MySQL. Install the FTP extension as `php-ftp` if it is available in the enabled repositories.

---

## 5. Arch Linux / Manjaro

PHP 8.6 is available in Arch Linux's official Extra repository.

### Installation

```bash
sudo pacman -Syu

sudo pacman -S --needed php php-mysql php-imagick
```

The `php` package includes the CLI interpreter and commonly used extensions. If the FTP extension is not loaded, install it from the PHP package set available for the enabled repositories.

The following PHP modules should be enabled for NGC-TOOLKIT:

- mbstring
- readline
- curl
- sqlite3
- fileinfo
- ftp
- mysql or mysqli/PDO MySQL
- imagick

### Verification

```bash
php -v
php -m
php --ri PDO | grep -i mysql
```

---

## 6. Summary

| Distribution | Package manager | PHP package |
|---|---|---|
| Debian | APT | php8.6-cli |
| Ubuntu | APT | php8.6-cli |
| Fedora | DNF | php-cli |
| Rocky Linux | DNF | php-cli |
| AlmaLinux | DNF | php-cli |
| RHEL | DNF | php-cli |
| Arch Linux | Pacman | php |
| Manjaro | Pacman | php |

**Important:** In RPM-based and Arch Linux distributions, package names do not include the PHP version number. Before installing, ensure that the enabled repositories provide PHP 8.6.