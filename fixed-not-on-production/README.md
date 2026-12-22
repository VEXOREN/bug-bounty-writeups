<picture>
  <source media="(max-width: 700px)" srcset="./assets/cover-mobile.gif">
  <img src="./assets/cover.gif" width="100%" alt="Fixed, just not on production. A bug bounty write-up by VEXOREN.">
</picture>

I’d already received a bounty for reporting a leak of event organisers’ contact details. When I went back to check the fix, the same public API was still returning their email addresses and phone numbers.

**The patch worked. It was running on staging.** Production was still serving the old build.

I submitted both reports through CERT Polska’s bug bounty programme. I’ve anonymised the service, paths and personal data.

The [interactive version](https://vex-workbench.netlify.app/write-up) shows the request and the routing cookie behind the retest. It’s also available in Polish.

| Report | CVSS 4.0 | Outcome |
| :--- | :--- | :--- |
| 01 · Contact details in a public response | **6.9** Medium | Rewarded and closed |
| 02 · Production still exposed after the fix | **8.7** High | Rewarded and closed |

## 01 · What the page left out

The events page showed a title and a city. The response behind it also included a `contactData` object for each event. The page never displayed those fields, but the server had already sent them to the browser.

| Event field | On the page | In the public response |
| :--- | :---: | :---: |
| Title and city | Yes | Yes |
| Organiser’s email | No | **Yes** |
| Organiser’s phone number | No | **Yes** |

The exposure affected about a hundred organisers. Some numbers were private mobiles, and many email addresses revealed full names. The list was public, so no account was needed.

## 02 · Why the data was still there

The service ran on Azure App Service. Two deployment slots were serving different builds behind the same address. When I compared the results during the retest, the discrepancy was clear.

<picture>
  <source media="(max-width: 700px)" srcset="./assets/deployment-mobile.gif">
  <img src="./assets/deployment.gif" width="100%" alt="One public address, two different builds. Staging removed the contact details. Production still included email addresses and phone numbers.">
</picture>

The routing behaviour was expected. The deployment was incomplete. A check against staging could pass while production kept sending personal data.

I filed a second report. The analysts reproduced the issue in **22 minutes**. The report listed **CWE-359** and **CWE-668**. The production fix went live in late November.

## 03 · Closing the gap

I’d put two checks in place to keep this from happening again.

**At the API boundary**, build the public response from an explicit list of allowed fields. Add a regression test that fails if `contactData` appears in the response.

**At release time**, verify the patched build on production and every other slot that can serve public traffic. Restrict access to unused slots and reset any temporary traffic split after testing.

## Disclosure timeline

<picture>
  <source media="(max-width: 700px)" srcset="./assets/timeline-mobile.gif">
  <img src="./assets/timeline.gif" width="100%" alt="Early November: first report, confirmation and reward, then a retest finds production still exposed. Mid-November: analysts reproduce the issue in 22 minutes. Late November: the patch reaches production. December: both reports are rewarded and closed.">
</picture>

## What I took from it

A clean response from staging said nothing about production. My takeaway was to record **which build answered** alongside the result of a retest.

[Security portfolio](https://vex-workbench.netlify.app/?mode=security) · [More write-ups](../)

<a href="https://github.com/VEXOREN">
<picture>
  <source media="(max-width: 700px)" srcset="../assets/writeups/footer-mobile.gif">
  <img src="../assets/writeups/footer.gif" width="100%" alt="View VEXOREN on GitHub">
</picture>
</a>
