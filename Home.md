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

### Accounts

* Domain - [namecheap.com](http://namecheap.com)
 * rowellcruz / @zomgbest:password

### Time Tracking

Time tracker in [Google Docs](https://docs.google.com/spreadsheets/d/1KFJLsaX6U6Uj8c50HNgkfofsRnYfgDVGzryleGxIWYo/edit?usp=sharing)
* Create a new row above row 2
  * Fill out these fields:
  * **Date:** use =TODAY() for tracking time today
  * **Name** self-explanatory
  * **Task** point form, and link to a branch / issue / pull request if necessary
  * **Est Time In Hours**

**Cleanup:** Be it bi-weekly or monthly, we could extract individual time sheets using Google Spreadsheet's Data Sort.