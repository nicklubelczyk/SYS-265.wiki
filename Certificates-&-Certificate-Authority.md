In this lab I created a root CA, sub CA, and learned how to issue certificates through a domain. I also learned about auto-enrollment of certificates and creating cert templates.

### New Tools Used
* Root CA: Top hierarchy of issuing certificates, should only be used to issuing sub CAs and not any website.
* Sub CA: below Root CA in the hierarchy, can issue certificates to websites and should be used instead of the root.
* Enterprise CA: CA that works with the AD DS for automation and management.
*Windows Admin Center: web based gui managment tool for managing servers and pcs instead of the console
* Enterprise Admins domain group: Group needed to be given to any user trying to establish an Enterprise CA.

### Troubleshooting problems
The only problem I ran into is that I forgot to turn off the IIS webpage, so it took priority over the Windows Admin Center and I couldn't get to the login page.