# Lets Encrypt Posh-Acme IIS SSL Certificate Generation
This guide will show you how to generate a lets encrypt SSL certificate with Posh-Acme via PowerShell and install to a site hosted on IIS. 

## Prerequisites
1. A website hosted on IIS
2. Posh-Acme installed, via [here.](https://github.com/rmbolger/Posh-ACME)

## Process
1. Open powershell and type `New-PACertificate site1.example.com -AcceptTOS -Contact 'admin@example.com'`
2. It will give you asking to add a txt record to the DNS records of your site. Do what it says. 
3. Press a button to continue, PS will wait two minutes for the DNS record to propogate and once done it will produce your record. 
4. The record is stored in the localappdata folder. E.g. `C:\Users\indraniadmin\AppData\Local\Posh-ACME\acme-v02.api.letsencrypt.org\121747720\!.indranibridal.co.uk`
5. Import the SSL certificate (cert) into IIS server under `server certificates`.
6. The password is `poshacme`
7. Go to the bindings of the website you wish to add the certificate too, find the bindings of the https record and add the certificate.
