**1. Create New Directory**
> sudo mkdir /../../odoo/<custom_addons> 

> sudo chown -R odoo:odoo /../../odoo/<custom_addons>

**2. Configuration Addons Path**
> sudo nano /etc/odoo.conf

> addons_path = /../../odoo/addons, /../../odoo/<custom_addons>

**3. Restart Service**
> systemctl restart odoo
