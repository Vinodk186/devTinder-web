# Connect a GoDaddy Domain to Cloudflare

This guide documents how the DevTinder domain was connected to Cloudflare for DNS management. It covers domain onboarding, nameserver activation, DNS mapping to AWS EC2, and the current temporary SSL/TLS configuration.

## 1. Setup overview

- **Project:** DevTinder
- **Domain:** `devtinderhub.in`
- **Domain registrar:** GoDaddy
- **DNS provider:** Cloudflare
- **Cloudflare plan:** Free ($0/month)
- **Activation date:** December 21, 2026
- **Cloudflare status:** Active
- **Application hosting:** AWS EC2
- **EC2 public IPv4 address:** `3.108.55.224` (as configured on December 21, 2026)
- **Cloudflare DNS proxy:** Proxied
- **Current SSL/TLS mode:** Flexible (temporary testing only)
- **SSL certificate installation on EC2:** Pending

GoDaddy remains responsible for domain registration, ownership and renewal. Cloudflare manages DNS records and can provide web proxying, HTTPS at its edge, CDN and security features once the application is configured appropriately.

No domain transfer or additional Cloudflare subscription is required for this basic setup.

The domain is active on Cloudflare, and its root DNS record now points to the EC2 instance. Origin HTTPS configuration and final application verification remain pending.

## 2. Prerequisites

- A registered domain purchased through GoDaddy.
- Access to the GoDaddy account containing the domain.
- A Cloudflare account.
- A record of any existing website and email DNS configurations, especially if the domain is already in use.

## 3. Add the existing domain to Cloudflare

1. Open the [Cloudflare Dashboard](https://dash.cloudflare.com/) and sign in.
2. Navigate to **Domains → Overview** in the left sidebar.
3. Click **Add domain**.
4. Select **Connect an existing domain**.

   Do not select **Buy a new domain** or **Transfer a domain** because the domain is already registered with GoDaddy.

5. Enter the root domain name:

   ```text
   devtinderhub.in
   ```

   Do not include `https://`, `www.`, a port or a URL path.

6. Under **Additional configuration**, keep the following initial settings:

   - **Bot policies:** Recommended
   - **Import DNS records:** Automatic

7. Click **Continue**.

## 4. Select the Free plan

On the plan selection screen, choose **Free ($0)** by clicking **Select plan** in the Free column.

The Free plan is sufficient for this initial DNS setup and includes basic web security features, CDN, Universal SSL and DDoS protection. Origin-server HTTPS must still be configured separately when connecting the AWS application.

## 5. Review the imported DNS records

Cloudflare automatically discovered five existing DNS records during the initial scan:

- **A record — `devtinderhub.in`**
  - Content: `15.197.148.33`
  - Initial proxy status: Proxied
- **A record — `devtinderhub.in`**
  - Content: `3.33.130.190`
  - Initial proxy status: Proxied
- **CNAME record — `_domainconnect.devtinderhub.in`**
  - Content: GoDaddy Domain Connect hostname
  - Initial proxy status: Proxied
- **CNAME record — `www.devtinderhub.in`**
  - Content: `devtinderhub.in`
  - Initial proxy status: Proxied
- **TXT record — `_dmarc.devtinderhub.in`**
  - Content: Existing DMARC policy
  - Initial proxy status: DNS only

The existing A records appeared to be registrar parking records, not confirmed DevTinder EC2 addresses. The original parking addresses were later removed from the root domain during the EC2 mapping process (see Section 11).

Cloudflare's automatic scan may miss records. Compare the imported records with the original GoDaddy DNS records before switching nameservers, particularly if the domain already serves a website or email.

### Proxied vs. DNS only

- **Proxied (orange cloud):** Supported HTTP/HTTPS traffic passes through Cloudflare.
- **DNS only (gray cloud):** DNS returns the record's target without Cloudflare's web proxy.

For a non-web configuration CNAME such as `_domainconnect`, **DNS only** is preferable if the service requires the original CNAME target. Changing that setting was not required for initial Cloudflare activation and was deferred in this setup.

The missing MX record notification can be addressed later if receiving email at `@devtinderhub.in` is required. Do not ignore missing MX records if the domain already receives email.

Click **Continue to activation**.

## 6. Get the assigned Cloudflare nameservers

Cloudflare displayed two nameservers assigned to this domain.

**Old GoDaddy nameservers:**

```text
ns33.domaincontrol.com
ns34.domaincontrol.com
```

**New Cloudflare nameservers:**

```text
brit.ns.cloudflare.com
dexter.ns.cloudflare.com
```

Always use the nameservers assigned to the specific domain in the Cloudflare dashboard. These values are specific to this setup and may differ for another domain.

## 7. Update the nameservers in GoDaddy

1. Open the [GoDaddy Domain Portfolio](https://dcc.godaddy.com/) in a separate browser tab.
2. Sign in and select `devtinderhub.in`.
3. Navigate to **DNS → Nameservers**.
4. If DNSSEC is enabled, disable it at the old DNS provider and ensure the old DS records are removed at the registrar before changing nameservers. This prevents stale DNSSEC information from breaking DNS resolution. DNSSEC can be set up again for Cloudflare after activation.
5. Click **Change Nameservers**.
6. Choose **I'll use my own nameservers** (custom nameservers).
7. Replace the existing GoDaddy nameservers with:

   ```text
   brit.ns.cloudflare.com
   dexter.ns.cloudflare.com
   ```

8. Save the changes and complete any requested verification.
9. Confirm that GoDaddy displays **Using custom nameservers** and lists both Cloudflare nameservers.

GoDaddy displayed **Domain configuration changes underway**, indicating that the update was being processed.

> Do not add the Cloudflare nameservers as ordinary A or CNAME records. Change the domain's authoritative nameserver settings.

## 8. Request Cloudflare activation

1. Return to the Cloudflare domain activation screen.
2. Click **I updated my nameservers**.
3. Cloudflare checks whether the domain is delegated to its assigned nameservers.

During propagation, the dashboard may show **Waiting for your registrar to propagate your new nameservers**.

The dashboard for this setup indicated an expected wait of 1–2 hours, potentially up to 24 hours. GoDaddy notes that DNS changes can take up to 48 hours globally. There is no need to repeatedly change the nameserver settings while waiting.

If needed, click **Check nameservers now** on the domain overview screen. Cloudflare also checks automatically.

## 9. Verify nameserver activation

### Method 1: Cloudflare dashboard (primary confirmation)

1. Open the Cloudflare dashboard.
2. Navigate to **Domains → Overview**.
3. Find `devtinderhub.in`.
4. Check the **Status** column.

- **Pending / waiting for nameservers:** Cloudflare has not yet confirmed delegation.
- **Active:** Cloudflare has verified the nameserver delegation.

**Actual result:** The Cloudflare dashboard displayed **Active** for `devtinderhub.in` on the Free plan.

### Method 2: Verify using Windows Command Prompt

Open CMD and run:

```cmd
nslookup -type=NS devtinderhub.in 8.8.8.8
```

Expected nameserver values (order may differ):

```text
devtinderhub.in    nameserver = brit.ns.cloudflare.com
devtinderhub.in    nameserver = dexter.ns.cloudflare.com
```

Optionally check another public DNS resolver:

```cmd
nslookup -type=NS devtinderhub.in 1.1.1.1
```

These checks confirm the nameservers visible to the queried DNS resolvers. They do not by themselves guarantee that every resolver worldwide has refreshed.

### Method 3: Verify using Linux

On a Linux machine with `dig` installed, run:

```bash
dig @8.8.8.8 devtinderhub.in NS +short
```

Expected output:

```text
brit.ns.cloudflare.com.
dexter.ns.cloudflare.com.
```

### Method 4: Check worldwide DNS propagation

1. Open [DNS Checker](https://dnschecker.org/#NS/devtinderhub.in).
2. Enter the domain and select the **NS** record type.
3. Click **Search**.
4. Check whether the displayed resolvers return the two Cloudflare nameservers.

> The command outputs above are examples of the expected results. The actual successful activation was confirmed through the Cloudflare dashboard; these optional external DNS checks were not performed as part of the documented walkthrough.

## 10. Current configuration and responsibilities

- **GoDaddy:** Domain ownership, registration, renewal, and registrar-level settings such as nameservers and DS records
- **Cloudflare:** Authoritative DNS, DNS records, and supported web proxy/security features
- **AWS EC2:** Hosting the DevTinder application

Manage new DNS records at:

**Cloudflare → devtinderhub.in → DNS → Records**

The available DNS record types include:

- **A:** Map a hostname to an IPv4 address
- **AAAA:** Map a hostname to an IPv6 address
- **CNAME:** Map a hostname to another hostname
- **MX:** Configure mail delivery
- **TXT:** Publish verification and email authentication information

## 11. Map the domain to AWS EC2

The DevTinder application was already accessible directly over HTTP at the EC2 public IPv4 address:

```text
http://3.108.55.224
```

### 11.1. Update the root A record

1. Sign in to the Cloudflare dashboard.
2. Select **devtinderhub.in → DNS → Records**.
3. Click **Edit** on the first existing A record (previous IPv4 address: `15.197.148.33`).
4. Keep the name as `devtinderhub.in` (equivalent to `@`).
5. Set the IPv4 address to `3.108.55.224`.
6. Keep the proxy status as **Proxied** and TTL as **Auto**.
7. Click **Save**.
8. Edit the second obsolete A record pointing to `3.33.130.190`, click **Delete**, and confirm deletion.

When a domain uses a single EC2 origin, retaining obsolete A records for the same hostname can send requests to an unintended server.

### 11.2. Final DNS records

The Cloudflare dashboard confirmed four DNS records:

- **A — `devtinderhub.in`**
  - IPv4 address: `3.108.55.224`
  - Proxy status: Proxied
  - TTL: Auto
- **CNAME — `www.devtinderhub.in`**
  - Target: `devtinderhub.in`
  - Proxy status: Proxied
  - TTL: Auto
- **CNAME — `_domainconnect.devtinderhub.in`**
  - Target: Existing GoDaddy Domain Connect hostname
  - Proxy status: Proxied (unchanged; review later if Domain Connect is needed)
  - TTL: Auto
- **TXT — `_dmarc.devtinderhub.in`**
  - Content: Existing DMARC policy
  - Proxy status: DNS only
  - TTL: Auto

With proxying enabled, public DNS queries will return Cloudflare IP addresses rather than the EC2 IP. Verify the origin IP in the Cloudflare DNS record itself.

To check public DNS resolution in Windows CMD:

```cmd
nslookup devtinderhub.in 8.8.8.8
nslookup www.devtinderhub.in 8.8.8.8
```

> AWS may change an automatically assigned public IPv4 address when an EC2 instance is stopped and started. Verify whether the current address is persistent, and consider an Elastic IP if required. Update the Cloudflare A record if the public IP changes. AWS public IPv4 charges may apply.

## 12. Troubleshoot Cloudflare connection errors

### 12.1. Error 522 — Connection timed out

After the A record was updated, opening the domain returned Cloudflare Error 522, even after the obsolete A record had been deleted.

The direct EC2 HTTP URL still loaded the DevTinder application.

Error 522 indicates a timeout between Cloudflare and the origin. Common causes include blocked connections, incorrect origin IP addresses, and unavailable services on the destination port.

### 12.2. Verify SSL/TLS mode and EC2 listening ports

In Cloudflare, navigate to **SSL/TLS → Overview**.

The initial encryption mode was **Full**.

On the EC2 Ubuntu server, run:

```bash
sudo ss -tlnp
sudo ufw status
```

Observed results:

- Port `80`: Nginx was listening on IPv4 and IPv6.
- Port `7777`: The backend process was listening.
- Port `22`: SSH was listening.
- Port `443`: No service was listening.
- Ubuntu UFW: `Status: inactive`.

The HTTPS request could not be served by EC2 because Nginx was not yet configured for HTTPS. With Full mode, Cloudflare uses HTTPS to reach the origin for HTTPS visitor requests. Full mode does not prevent plain HTTP visitor requests from using HTTP to the origin, so an HTTP timeout should be investigated separately if it persists.

Additional read-only diagnostic commands:

```bash
sudo systemctl status nginx --no-pager
pm2 list
curl -I --max-time 10 http://localhost
```

### 12.3. Inspect EC2 security group inbound rules

In the AWS console:

1. Navigate to **EC2 → Instances**.
2. Select the DevTinder instance.
3. Open the **Security** tab.
4. Select its security group and open **Inbound rules**.

The original rules permitted inbound TCP ports 22 (SSH), 80 (HTTP) and 7777 (backend).

An HTTPS rule for TCP port 443 was then added with source `0.0.0.0/0`.

After the rule was added, the dashboard showed four rules, all with source `0.0.0.0/0`.

### 12.4. Error 521 — Web server is down

After allowing port 443, an HTTPS request through Cloudflare returned Error 521 instead of Error 522.

Error 521 indicates that the origin refused the connection. The transition was consistent with the security group permitting the HTTPS connection while Nginx still had no service listening on port 443.

Allowing port 443 does not automatically configure Nginx or install a certificate.

## 13. Configure temporary Flexible SSL mode

For the current testing phase, installation of an SSL certificate on EC2 was deliberately deferred.

The following change was made in Cloudflare:

1. Select **devtinderhub.in → SSL/TLS → Overview**.
2. Click **Configure**.
3. Select the manual/custom encryption setting as needed.
4. Select **Flexible** encryption and save.

**Observed result:** The Cloudflare dashboard displayed **Current encryption mode: Flexible**; automatic SSL/TLS mode was disabled.

With the standard web configuration:

- Browser to Cloudflare: HTTPS on port 443 (encrypted for HTTPS requests).
- Cloudflare to EC2/Nginx: HTTP on port 80 (not encrypted).

The Cloudflare edge certificate is separate from an SSL certificate on the EC2 origin. Flexible mode does not install an origin certificate.

> **Security warning:** Flexible mode is temporary and suitable only for development connectivity checks using non-sensitive test data. Do not allow real users to submit passwords, tokens or personal information over this setup. Configure end-to-end HTTPS with a validated origin certificate and Full (strict) mode before production use.

### 13.1. Is the EC2 port 443 inbound rule required in Flexible mode?

No. For standard HTTPS visitor requests, Flexible mode communicates with the origin over HTTP port 80.

- Keeping the HTTPS inbound rule temporarily will not conflict with Flexible mode.
- Removing the unused port 443 rule is preferable for least-privilege network access.
- If removing it, add it again when the origin is ready to accept HTTPS connections.
- The last observed AWS screenshot showed port 443 open. Removal has been recommended but has not been confirmed.

### 13.2. Verify the domain after changing SSL mode

Use a browser to open the website:

```text
https://devtinderhub.in/
```

Or use Windows CMD to inspect the response without submitting credentials:

```cmd
curl.exe -I --max-time 20 https://devtinderhub.in/
```

Verify that the domain loads correctly and no longer returns Cloudflare Error 521 or 522.

**Verification status:** The Flexible mode change was confirmed in the Cloudflare dashboard. Successful application access using the domain after this change has not yet been confirmed.

## 14. Pending: Install SSL certificate on EC2

**Status: PENDING — intentionally deferred.**

Complete these steps before using the application with real accounts or sensitive data:

1. In Cloudflare, navigate to **SSL/TLS → Origin Server → Create Certificate**. Generate a Cloudflare Origin CA certificate for the required domain names, or use a publicly trusted certificate on EC2.
2. Securely install the certificate and its private key on EC2. Never paste the private key into a README, chat or GitHub repository.
3. Configure the existing Nginx server block to listen on port 443 using the certificate and key. Preserve the existing frontend and backend routing.
4. Make sure the EC2 security group permits HTTPS traffic from Cloudflare.
5. Validate the Nginx configuration before reloading:

   ```bash
   sudo nginx -t
   sudo systemctl reload nginx
   sudo ss -tlnp
   ```

6. Confirm that Nginx is listening on port 443 and the origin presents the correct certificate.
7. Change Cloudflare's SSL/TLS mode to **Full (strict)**.
8. Verify HTTPS access and safe HTTP-to-HTTPS redirection.
9. Test the frontend, backend and authentication over end-to-end HTTPS.

If using a Cloudflare Origin CA certificate, keep the Cloudflare proxy enabled; browsers normally do not trust Origin CA certificates when connecting directly to the origin.

### 14.1. Additional security hardening

- Restrict port 22 (SSH) to the required administrative IP address or trusted access method.
- After confirming that Nginx forwards all required backend traffic, restrict or remove public inbound access to port 7777 and keep the backend reachable locally by Nginx.
- Consider restricting public HTTP/HTTPS access at the origin to Cloudflare's published IP ranges after testing.
- Review existing Domain Connect and email DNS records if those services are required.

## 15. Deployment progress

### Completed

- [x] Purchase the domain from GoDaddy.
- [x] Connect the existing domain to Cloudflare.
- [x] Select the Cloudflare Free plan.
- [x] Import existing DNS records.
- [x] Change GoDaddy nameservers to Cloudflare nameservers.
- [x] Verify that the Cloudflare dashboard shows Active.
- [x] Update the A record to the AWS EC2 public IP address (`3.108.55.224`).
- [x] Remove the obsolete second A record.
- [x] Retain the WWW CNAME and keep Cloudflare proxying enabled.
- [x] Verify direct EC2 HTTP access and existing Nginx port 80 listener.
- [x] Diagnose Cloudflare Errors 522 and 521.
- [x] Add the EC2 HTTPS inbound rule for port 443.
- [x] Change Cloudflare SSL/TLS mode to Flexible for temporary testing.

### Pending

- [ ] Confirm that the domain loads successfully after the Flexible mode change.
- [ ] Decide whether to remove the currently unused port 443 inbound rule until SSL installation.
- [ ] **Install SSL certificate and private key on EC2.**
- [ ] Configure Nginx to listen on port 443 and verify the origin certificate.
- [ ] Enable Cloudflare Full (strict) SSL/TLS mode.
- [ ] Verify end-to-end HTTPS, frontend, backend and authentication.
- [ ] Harden EC2 security group rules and verify backend isolation.

**Current milestone:** Cloudflare activation and DNS mapping to AWS EC2 are complete. Flexible mode is configured temporarily. SSL certificate installation on EC2 and end-to-end HTTPS verification remain pending.

## 16. References

- [Cloudflare — Set up a primary zone (full setup)](https://developers.cloudflare.com/dns/zone-setups/full-setup/setup/)
- [GoDaddy — Change domain nameservers](https://www.godaddy.com/en-in/help/change-my-domain-nameservers-664)
- [Cloudflare — DNS proxy status](https://developers.cloudflare.com/dns/proxy-status/)
- [Cloudflare — Troubleshoot full DNS setup](https://developers.cloudflare.com/dns/zone-setups/full-setup/troubleshooting/)
- [Cloudflare — Error 522](https://developers.cloudflare.com/support/troubleshooting/http-status-codes/cloudflare-5xx-errors/error-522/)
- [Cloudflare — Error 521](https://developers.cloudflare.com/support/troubleshooting/http-status-codes/cloudflare-5xx-errors/error-521/)
- [Cloudflare — Flexible SSL/TLS](https://developers.cloudflare.com/ssl/origin-configuration/ssl-modes/flexible/)
- [Cloudflare — Full SSL/TLS](https://developers.cloudflare.com/ssl/origin-configuration/ssl-modes/full/)
- [Cloudflare — Full (strict) SSL/TLS](https://developers.cloudflare.com/ssl/origin-configuration/ssl-modes/full-strict/)
- [Cloudflare — Origin CA certificates](https://developers.cloudflare.com/ssl/origin-configuration/origin-ca/)
- [AWS — Security group rules for different use cases](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/security-group-rules-reference.html)
- [AWS — EC2 instance state changes](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-lifecycle.html)
