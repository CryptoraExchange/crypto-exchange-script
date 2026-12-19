# Installing the Cryptora crypto exchange script

## Server requirements

| | |
| --- | --- |
| System | Ubuntu or Debian with root access over SSH (tested on Ubuntu 24.04 LTS) |
| Memory | 4 GB of RAM or more, or swap space on a smaller server |
| Disk | About 5 GB for the installed site plus your data, and about 9 GB free while the installer builds |
| Database | MariaDB 10.11 or MySQL, with an empty database and a user with full rights on it |
| Web server | Nginx, Apache or Virtualmin, passing your domain to port 3000 |
| Node.js | Node.js 20 and PM2 (the installer sets up both) |
| Redis | Optional, for more than one app instance |

## Steps

1. **Upload and install.** Upload the package and run `sudo bash installer.sh` in its folder. It installs Node.js 20, PM2 and the database client, saves your settings, builds the site and starts it on port 3000.
2. **Connect your domain.** Pass your domain to port 3000 and add an SSL certificate.
3. **Run the setup wizard.** Open `https://your-domain/setup`. It checks your licence, connects the database, creates the tables and your administrator account.
4. **Connect an exchange account.** Add the API keys of your Binance, KuCoin, XT.com, Bybit or OKX account in the admin panel.
5. **Make it yours.** Set the logo, colours, pages, fees, KYC levels and email sender.

Example Nginx block for step 2 (the WebSocket lines matter: live prices need them):

```nginx
server {
    listen 80;
    server_name your-domain.com;

    location / {
        proxy_pass http://127.0.0.1:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

## Before you open to the public

- Turn on two-factor login for every administrator.
- Give the exchange API key only the rights you use, and lock it to your server's IP address.
- Set up daily database backups and restore one as a test.
- Try a deposit, a trade and a withdrawal with a small amount.

The package includes the complete guide with screenshots. Need help? [Ask on Telegram](https://t.me/cryptoexdev).

[Back to the overview](../README.md)
