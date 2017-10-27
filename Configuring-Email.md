# Configuring Email for Leaflet Bomb

Currently Email in Leafet Bomb is limited to the use of SMTP, in future releases there may be options for integrations directly with services like SendGrid.

The first thing to do is copy the `settings-sample.conf` over to `settings.conf`

The file by default contains the following:

```
server=example.com
username=jonsnow
password=winteriscoming
port=587
secure=true
```

The `server` option defines the mail (smtp) server that will be sending the Email. Under that is the smtp username, if you are using a Gmail account, this would be your Email address. SMTP services like SendGrid and Mailjet will tell you what needs to be put in both the username and password fields. If you are using your own Email, you'll know what to put here.

The `port` and `secure` options refer to the port that the service should use and whether to use SSL respectively. It's a good rule of thumb that ports **25, 2525, or 587** are typically used for unencrypted / TLS connections and thus secure would be set to `false`. However, if you want to use SSL, you would typically be using port **465**.

Once you save the `settings.conf` file, running startup.sh should display your changes. If you experience any issues with sending Email, make sure to refer to the console - an error should be provided there such as "invalid username/password" to help you narrow down the problem.