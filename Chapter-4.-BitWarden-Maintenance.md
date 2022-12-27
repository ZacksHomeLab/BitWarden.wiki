# High-Level Steps:
* How-To Automate SSL Renewal
* How-To Automate Backups
* How-To Automate Software Updates/Upgrades
* How-To Restore From Backups

# How-To Automate SSL Renewal:
* This will vary upon your organization/environment but if you were using Let's Encrypt with an ACME Challenger like myself, you would follow these instructions.
* Essentially, we'll be using a script that'll copy the newly created SSL certificates to BitWarden's environment and restart the service.
* The following shell file will require tweaking to your environment. What will require tweaking?
** The URL of your Let's Encrypt (ideally, you've configured Let's Encrypt for bitwarden.example.com (but replace example.com with your domain name)
** Potentially, the DNS Propagation of your renewal. The default is 10 seconds which I don't trust. I'll be adding my ACME Challenger's plugin to adjust the propagation to 120 seconds. You may need to tweak this to match your ACME Challenger.
** The shell file is located here:
* Open an empty shell script on your BitWarden Server:

`sudo nano /opt/bitwarden/bitwarden_cert_renewal.sh`
 
* Copy the contents of the shell script linked here:
* Make the necessary adjustments mentioned earlier.
* Example of me tweaking the script for my environment:

| Old Values | New Values |
| :---        | :---    |
| | # Replace the URL with the URL of your BitWarden Instance |
| URL=bitwarden.example.com | URL=bitwarden.zackshomelab.com |
| | # This will vary on what ACME Challenger you used. |
| /usr/bin/certbot renew | /usr/bin/certbot renew --dns-cloudflare-propagation-seconds 120 |

* Save the file
* Create a cronjob to auto renewal your SSL certificate:

`sudo crontab -e`
 
* Add the following line to run the script twice a day at midnight and at noon:
`0       0,12    *       *       *       sleep "$(expr "$RANDOM" / 10)"; /opt/bitwarden/bitwarden_cert_renewal.sh`
 
* Save the file

