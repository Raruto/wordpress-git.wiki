### Installing WP-CLI

##### Linux/Mac OS

0. Make sure you have php (ie through MAMP) installed and in your [PATH](#pro-tip---force-using-mamps-bundled-binaries-in-a-linuxmac-os).
1. Download **wp-cli.phar**: `curl -O https://raw.githubusercontent.com/wp-cli/builds/gh-pages/phar/wp-cli.phar`
2. Make the file executable: `chmod +x wp-cli.phar`
3. Add **wp** to your PATH: `sudo mv wp-cli.phar /usr/local/bin/wp`

##### Windows

0. Make sure you have php (ie through MAMP) installed and in your [PATH](#pro-tip---use-mamps-bundled-binaries-in-a-windows-os-windows-terminal).
1. Download **wp-cli.phar** and save it to a folder, eg **c:\wp-cli**
2. Create a file named **wp.bat** in **c:\wp-cli** with the following contents:
     ```
     @ECHO OFF
     php "c:/wp-cli/wp-cli.phar" %*
     ```
3. Add **c:\wp-cli** to your PATH (eg `setx path "%path%;c:\wp-cli"`)

<sub>see also: <a href="https://make.wordpress.org/cli/handbook/installing/">wp-cli docs</a></sub>

---

### Installing Composer

##### Linux/Mac OS

0. Make sure you have php (ie through MAMP) installed and in your [PATH](#pro-tip---force-using-mamps-bundled-binaries-in-a-linuxmac-os).
1. Download and run the installer: `curl -sS https://getcomposer.org/installer | php`
2. Make the file executable: `chmod +x composer.phar`
3. Add **composer** to your PATH: `sudo mv composer.phar /usr/local/bin/composer`

##### Windows

0. Make sure you have php (ie through MAMP) installed and in your [PATH](#pro-tip---use-mamps-bundled-binaries-in-a-windows-os-windows-terminal).
1. Download and run the installer: [Composer-Setup.exe](https://getcomposer.org/Composer-Setup.exe)
2. (Optional) "uninstall" the installer (anyway composer will remain..)
3. This entry `C:\ProgramData\ComposerSetup\bin` was already added to your PATH.

<sub>see also: <a href="https://getcomposer.org/doc/00-intro.md">composer docs</a></sub>

---

### Installing Git

Depending on operating system you may use the:
- [Linux installer](https://git-scm.com/download/linux)
- [Mac installer](https://git-scm.com/download/mac)
- [Windows installer](https://git-scm.com/download/win)

<sub>see also: <a href="https://git-scm.com/book/en/">git docs</a></sub>

---

**Useful resources:**
- **downloads:** [Git](https://git-scm.com/downloads), [GitHub Desktop](https://desktop.github.com/), [Atom.io](https://atom.io/), [MAMP](https://www.mamp.info/en/downloads/), [wpackagist](https://wpackagist.org/)
- **docs:** [Git](https://git-scm.com/book), [GitHub Desktop](https://help.github.com/desktop/guides/getting-started-with-github-desktop/), [Atom.io](https://flight-manual.atom.io/), [MAMP](http://documentation.mamp.info/), [MySQL](https://dev.mysql.com/doc/), [Apache](https://httpd.apache.org/docs/current/), [PHP](https://secure.php.net/manual/en/), [WP-CLI](https://make.wordpress.org/cli/handbook/), [Composer](https://getcomposer.org/doc/), [wpackagist](https://wpackagist.org/), [bash](https://www.gnu.org/software/bash/manual/html_node/index.html), [Windows Subsystem for Linux](https://docs.microsoft.com/en-us/windows/wsl/about)
- **tools:** [WP Gear](http://wpgear.org/)