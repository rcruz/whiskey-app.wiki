Welcome to the whiskey-app wiki!

### Design Documents

* [[Tech Stack]]
* [[API Routes]]
* [[Source Code Structure]]

### Dev Environment
* Requires [VirtualBox](https://www.virtualbox.org/wiki/Downloads) and [Vagrant](https://www.vagrantup.com/)
* Clone the repo
* Run `vagrant up` to download and set up virtual machine
* Run `vagrant ssh` to gain shell access to the virtual machine
* Run `grunt test` in the `api` folder to run unit tests

**note** don't `npm install` from the host. 

#### Gotchas
The Vagrantfile specifies `config.vm.box_url = "https://www.dropbox.com/s/lfuwol4cpgtbtsx/precise32-node"`. However, depending on your vagrant version, you may get an error:
```
==> default: Adding box 'precise32-node' (v0) for provider: virtualbox
    default: Downloading: https://www.dropbox.com/s/lfuwol4cpgtbtsx/precise32-node
The box failed to unpackage properly. Please verify that the box
file you're trying to add is not corrupted and try again. The
output from attempting to unpackage (if any):

bsdtar: Error opening archive: Unrecognized archive format
```

If this happens, download the box manually at [https://www.dropbox.com/s/lfuwol4cpgtbtsx/precise32-node](https://www.dropbox.com/s/lfuwol4cpgtbtsx/precise32-node) and append `tar.gz`.

Then run `vagrant add precise-32 /path/to/precise32-node.tar.gz`. You can now run `vagrant up`

**Gotcha again** This box may be corrupt or the provisioning may need updating. Vagrant provision hangs at installing mysql

### Accounts

* Dev environment mysql server
 * password: strongpw
* Domain - [namecheap.com](http://namecheap.com)
 * rowellcruz / @zomgbest:password

### Time Tracking

Time tracker in [Google Docs](https://docs.google.com/spreadsheets/d/1KFJLsaX6U6Uj8c50HNgkfofsRnYfgDVGzryleGxIWYo/edit?usp=sharing)
* Create a new row
  * Fill out these fields:
  * **Date:** use =TODAY() for tracking time today
  * **Name** self-explanatory
  * **Task** point form use `ctrl+enter` or `alt+enter` to make line breaks, and link to a branch / issue / pull request if necessary
  * **Est Time In Hours**

**Cleanup:** Be it bi-weekly or monthly, we could extract individual time sheets using Google Spreadsheet's Data Sort.