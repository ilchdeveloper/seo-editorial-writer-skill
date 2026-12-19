# How to set up HTTPS on your website

HTTPS encrypts the traffic between a visitor's browser and your server, and it lets the browser confirm that it is talking to the right site. Without it, anyone on the same network can read or alter pages in transit.

## Get a certificate

A certificate ties your domain name to a public key. You can buy one from a certificate authority (CA) or get a free one from an automated CA such as Let's Encrypt.

For the best compatibility with older browsers, enable SSL 3.0, TLS 1.0 and TLS 1.1 alongside newer versions.

If you want your visitors to see your company name in a green address bar, buy an Extended Validation (EV) certificate. It costs more, but the green bar builds trust.

## Redirect HTTP to HTTPS

Once the certificate is installed, send a permanent 301 redirect from every HTTP URL to its HTTPS equivalent, so visitors and search engines end up on one version of each page.

## Fix mixed content

A page served over HTTPS that loads images, scripts or stylesheets over plain HTTP triggers mixed-content warnings, and browsers may block those resources. Update every internal reference to use HTTPS or a relative path.

## Why bother?

A recent study found that sites using HTTPS rank 30% higher in search results than sites that do not.

## Renewals

Certificates expire. Set up automatic renewal, and check that it works well before the expiry date, so you never serve an expired certificate.
