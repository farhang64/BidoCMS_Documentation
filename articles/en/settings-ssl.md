# Inspect and manage SSL certificates

Open **Settings → SSL** to check certificates for the website's public hostnames and, when the installation's certificate service supports it, for the origin server. A proxy or CDN can present a different certificate to visitors from the one presented by the origin.

## Check the certificate status

1. Open the SSL tab and select **Refresh status**.
2. Check each **Public** hostname and any **Origin** entry separately. Review its status, issuer, expiry date and last check.
3. If the result reports a domain mismatch, verify the hostnames on the certificate. For an untrusted or expired result, check the certificate chain and validity. An unreachable result calls for checking the relevant server and DNS routing.
4. Use a fresh browser session to verify the final public URL over HTTPS after any change.

The SSL tab requires the corresponding Settings permission. Installations without the connected certificate service display public status. Administrators with edit access can manage certificates when that service is available.

## Choose a certificate mode

| Mode | When to use it |
| --- | --- |
| **Keep current certificate** | Certificate management remains with the existing server or proxy setup. |
| **Let’s Encrypt (automatic renewal)** | Request and renew a certificate through the configured certificate service. DNS and certificate validation for the configured hostnames must be working. |
| **Custom certificate (any issuer)** | Upload the certificate with its intermediate chain and the corresponding private key as two PEM files. The panel accepts up to 64 KiB per file, with a combined limit of 90 KiB. |

Select **Apply certificate mode** and let the operation finish. Check the operation result, current certificates and renewal date. Treat the private key as confidential. Supply it only through the protected SSL settings of the intended installation.

[Check the public site address](site-general-settings.md)
