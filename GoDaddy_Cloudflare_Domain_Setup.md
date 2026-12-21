# Connect a GoDaddy Domain to Cloudflare

This guide documents how the DevTinder domain was connected to Cloudflare for DNS management. It covers the completed domain onboarding and nameserver activation process.

## 1. Setup overview

- **Project:** DevTinder
- **Domain:** `devtinderhub.in`
- **Domain registrar:** GoDaddy
- **DNS provider:** Cloudflare
- **Cloudflare plan:** Free ($0/month)
- **Activation date:** December 21, 2026
- **Cloudflare status:** Active
- **Application hosting:** AWS EC2 (domain mapping is the next step)

GoDaddy remains responsible for domain registration, ownership and renewal. Cloudflare manages DNS records and can provide web proxying, HTTPS at its edge, CDN and security features once the application is configured appropriately.

No domain transfer or additional Cloudflare subscription is required for this basic setup.

The domain is active on Cloudflare. Connecting it to the DevTinder application hosted on AWS EC2 is the next step.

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

The existing A records appeared to be registrar parking records, not confirmed DevTinder EC2 addresses. They will be reviewed and replaced as appropriate when connecting the application.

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

## 11. Deployment progress

- [x] Purchase the domain from GoDaddy.
- [x] Connect the existing domain to Cloudflare.
- [x] Select the Cloudflare Free plan.
- [x] Import existing DNS records.
- [x] Change GoDaddy nameservers to Cloudflare nameservers.
- [x] Verify that the Cloudflare dashboard shows Active.
- [ ] Review and configure DNS records for the AWS EC2 public IP address.
- [ ] Configure or verify the Nginx reverse proxy for the application.
- [ ] Configure and verify HTTPS, including the origin certificate and Cloudflare SSL/TLS mode.
- [ ] Test the DevTinder frontend and backend using the domain.

**Current milestone:** Domain successfully connected to Cloudflare. Application hosting, DNS mapping to EC2 and end-to-end HTTPS are separate next steps and have not been verified in this guide.

## 12. References

- [Cloudflare — Set up a primary zone (full setup)](https://developers.cloudflare.com/dns/zone-setups/full-setup/setup/)
- [GoDaddy — Change domain nameservers](https://www.godaddy.com/en-in/help/change-my-domain-nameservers-664)
- [Cloudflare — DNS proxy status](https://developers.cloudflare.com/dns/proxy-status/)
- [Cloudflare — Troubleshoot full DNS setup](https://developers.cloudflare.com/dns/zone-setups/full-setup/troubleshooting/)
