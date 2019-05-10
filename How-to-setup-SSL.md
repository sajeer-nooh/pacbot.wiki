## How to Setup SSL for PacBot?
You can secure PacBot by enabling SSL. To enable this you have to follow the below steps

Configure the below variables in local.py
   * Set **ALB_PROTOCOL** to **HTTPS**
   * Set **SSL_CERTIFICATE_ARN** with the ARN obtained from ACM
   * Set **PACBOT_DOMAIN** if you have any else remove it.

Example 1: With self signed AWS internal URL
``` 
     ALB_PROTOCOL = "HTTPS" 
     SSL_CERTIFICATE_ARN = "arn:aws:acm:us-east-1:5555555555:certificate/54d327ce-5f17-4a3a-9cb3-77dc10fa8371"
     PACBOT_DOMAIN = ""
```
Example 2: With external domain
``` 
     ALB_PROTOCOL = "HTTPS" 
     SSL_CERTIFICATE_ARN = "arn:aws:acm:us-east-1:5555555555:certificate/54d327ce-5f17-4a3a-9cb3-77dc10fa8371"
     PACBOT_DOMAIN = "pacbot.com"
```
After making the above changes, you can run install command if you are installing for first time or redeploy command if you already installed PacBot

### Configure SSL with AWS internal URL
  If you don't have any domain for PacBot and want to use AWS internal URL with https, follow the below steps
1. Create a self signed certificate for the internal URL
2. Upload it in AWS ACM (Certificate Manager) and copy ARN of that certificate
3. Update local.py to have the **ALB_PROTOCOL=HTTPS** and **SSL_CERTIFICATE_ARN=**< copied-arn-value >
4. Run **sudo python manager.py install** if you are installing for first time or **sudo python manager.py redeploy** if you already installed PacBot
5. Refer Example 1

### Configure SSL for specific domain
1. Create a domain for PacBot
2. Obtain SSL certificate for the domain Or Create a self signed certificate
3. Upload it in AWS ACM (Certificate Manager) and copy ARN of that certificate
4. Update local.py to have the 
  *  **ALB_PROTOCOL=HTTPS**, 
  *  **SSL_CERTIFICATE_ARN=**< copied-arn-value > and 
  *  **PACBOT_DOMAIN=**< created-domain-name >
5. Run **sudo python manager.py install** if you are installing for first time or **sudo python manager.py redeploy** if you already installed PacBot
6. Refer Example 2