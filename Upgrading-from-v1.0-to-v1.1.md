If you already have a Production server running RapidFTR v1.0, follow these steps to upgrade to RapidFTR v1.1. The major change between v1.0 and v1.1 is that we're now using Ruby 1.9.3 instead of Ruby 1.8.7.

0. Uninstall previous Ruby and Nginx
```
sudo apt-get --purge remove ruby1.8 rubygems1.8 nginx-full
sudo apt-get --purge autoremove
```

0. Make sure there are no ruby or nginx packages in your system now:
```
sudo dpkg --get-selections | grep nginx
# You should not see any nginx packages here
# If you do, then run: sudo apt-get --purge remove <nginx-package-name>
sudo dpkg --get-selections | grep ruby
# Similarly you should not see any ruby packages here
# Finally run the below command to remove obsolete packages:
sudo apt-get --purge autoremove
```

0. Make sure you take a backup of the SSL keys and delete the Nginx folder:
```
# Take a backup of SSL keys
sudo rm -Rf /etc/nginx
```

0. Now follow instructions in [[Production-Deployment]] **EXCEPT** installing CouchDB. Do not Re-install CouchDB at all, because then **you will lose production data**. So ignore anything related to CouchDB in the [[Production Deployment]] page when you upgrade.
