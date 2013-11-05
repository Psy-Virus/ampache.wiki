# Installation
## Prerequisites

This document assumes that you have installed and configured all prerequisites listed in the README.

## Download

Release tarballs are available [here](https://github.com/ampache/ampache/tags). Versions older than 3.6alpha3 are completely unsupported; depending on the feature and how recently it's changed, support might only be available for git HEAD.

Management of your deployment can be much easier if you use a git checkout rather than a tarball.

## Emplacement

Whichever method you choose, place the extracted source tree somewhere served by your webserver. The details will depend on your precise setup and desired web path; it's fairly common to put it in a folder called ampache underneath the WWW root.

#### git checkout example (Gentoo)
    cd /var/www/localhost/htdocs
    git clone https://github.com/ampache/ampache.git

#### tarball example (Fedora)
    cd /var/tmp
    wget https://github.com/ampache/ampache/archive/3.6-alpha4.tar.gz
    tar -xvzf 3.6-alpha4.tar.gz
    mv ampache-3.6-alpha4 /var/www/html/ampache

## Web-based Installer

Assuming your web stack is set up properly and you chose the standard web path, [this link](http://localhost/ampache/) should now take you to the first step of the online installer. If you set things up in a non-standard way, navigate to your chosen install root manually.

Any potential problems with your PHP installation should show up on this initial page.

![Installation screenshot](../images/ampache_installation_01.png)

Select a language and press "Start Installation".

![Installation screenshot](../images/ampache_installation_02.png)

Fill out the form with the database information.

![Installation screenshot](../images/ampache_installation_03.png)

Fill out the form with the configuration information. You will need to re-enter the database password, it will not be carried over from the previous screen. If PHP is able to write to the config/ directory, you will be able to write out the config file directly from this page. If not, or if you just prefer to do it manually, select "Download" and then copy it into the config/ directory manually.

![Installation screenshot](../images/ampache_installation_04.png)

Once the config file is in place the two checks on this page should show up in green. The most common issue at this point is attempting to use a blank database password; since this is a crazy thing to do, Ampache's sanity check of the config file will fail.

![Installation screenshot](../images/ampache_installation_05.png)

The final step of installation is to create the initial administrative user.
