**Step 1: Update the system**
> sudo apt-get update
> sudo apt-get upgrade
> sudo reboot

**Step 2: Add the Odoo package repository**
> sudo wget -O - https://nightly.odoo.com/odoo.key | apt-key add -
> sudo echo "deb http://nightly.odoo.com/12.0/nightly/deb/ ./" >> /etc/apt/sources.list.d/odoo.list
> sudo apt-get update

**Step 3: Install and configure PostgreSQL**
> sudo apt-get install postgresql
> sudo systemctl start postgresql
> sudo systemctl enable postgresql


> sudo su - postgres
> createuser odoo -U postgres -dRSP
> exit

**Step 4: Install Odoo**
> sudo apt-get install odoo

> systemctl start odoo
> systemctl enable odoo

**Step 5: Configure Odoo**
> http://[your-vultr-instance-IP]:8069