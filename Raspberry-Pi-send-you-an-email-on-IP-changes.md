If you have your Raspberry Pi connected to wifi with DHCP, (or connect it to different networks), The IP will probably change from time to time. 
We both know its really annoying to connect a monitor, keyboard and mouse just to get the current IP.

After this article you'll get your Raspberry Pi to automatically send you an email every time its IP changes!

There are ways of just sending GMails SMTP, but it is not really streight forward, and you need to install extra stuff in the raspberry pi. Instead, we'll use [Sendgrid](https://sendgrid.com/) as once we have an account there, we can just make a http get to their pi with the email configuration and they'll send it for us. They have a free option that can send up to 100 emails per day. We wont be even close to send those many with just this script, so we are safe to say its just free for this use case.

## Get SendGrid information
1. First create an account in sendgrid
2. Go to **Settings** -> **API Keys** and create a new API Key
4. Copy that API key as we will be using it soon

## Create the script that sends the emails
1. Create a script file with the following content:
```
#!/bin/sh

cd /home/pi/scripts/

currentIp=$(hostname -I)
read oldIp < ip.txt

if [ $currentIp = $oldIp ]
then
  exit
else
  echo $currentIp > ip.txt
 
  curl --request POST \
    --url https://api.sendgrid.com/v3/mail/send \
    --header "Authorization: Bearer <yout api key>" \
    --header 'Content-Type: application/json' \
    --data '{"personalizations": [{"to": [{"email": "<receivers email>"}]}],"from": {"email": "<any sender email>"},"subject": "Raspberry Pi IP: '"$currentIp"'","content": [{"type": "text/plain", "value": "Raspberry Pi is ready to go!"}]}'
fi
```
1. You'll need to modify a couple lines:
   1. cd **/home/pi/scripts/** replace the path with the path were the script is (so IP.txt gets created there)
   1. **\<yout api key>** put here your Sendgrid Api Key
   1. **\<receivers email>** replace it with the receiver email 

