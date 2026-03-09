# Web-Security-Notes

## 1. Scan IP
nmap -sC -sV -A -oN (nama file) (IP)

## 2. Scan Directory
wfuzz -c -w /usr/share/wfuzz/wordlist/general/common.txt --hc 404 -u http://YOUR_IP/FUZZ

## 3. Try SQL Injection
sqlmap -u (url) --dbs (yang di capture --dbs)

## 3.1. Try Using Burp Suite
Intercept ON --> Click Right on POST method --> Send to Repeater --> Try to adding characters or symbol to the username --> Check Respond --> Analyze the script

## 4. JWT Token Manipulation (on Burp Suite)
Intercept ON --> Click Right on POST method --> Send to Repeater --> Check Respond --> Copy Token on Responds --> Send to https://tribestream.io/tools/jwt/ --> Copy to Burp suite on the proxy panel

## Username Enumeration (on Burp Suite)
Intercept ON --> Click Right on POST method --> Send to Intruder --> Hight light the username word --> create a payload --> Start Attack --> Result 200 is OK
