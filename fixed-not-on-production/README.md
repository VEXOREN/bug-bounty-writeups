<img src="./assets/hero.svg" width="100%" alt="Fixed. Just not on production. Staging is patched, production still returns email and phone.">

# Fixed, just not on production

A public endpoint returned the e-mail addresses and phone numbers of about a hundred event organisers. After my report, the fix reached only the staging slot, and production kept serving the same data.

[Interactive version, also in Polish](https://vex-workbench.netlify.app/write-up)

Both reports went through CERT Polska's bug bounty program and were rewarded. The service name, paths and data are anonymised.

| | First report | Second report |
| --- | --- | --- |
| Problem | API returned more than the page showed | Fix deployed to staging only |
| Weakness | Personal data exposure | CWE-359, CWE-668 |
| CVSS 4.0 | 6.9 Medium | 8.7 High |
| Login required | No | No |
| Status | Rewarded, closed | Rewarded, closed |

## The leak

<img src="./assets/leak.svg" width="100%" alt="The page shows a title and a city. The API response also contains contactData with an e-mail address and a phone number.">

The site had a public list of events loaded with a POST request. Every record in the response carried a `contactData` object that the page never displayed:

```json
{
  "title": "Example event",
  "contactData": {
    "email": "name.surname@example.com",
    "phone": "+48 000 000 000"
  }
}
```

Some of the numbers were private mobiles, and many addresses gave away a full name. Pagination let anyone walk through every record without logging in.

This is excessive data exposure: the backend sends the whole object and trusts the frontend to hide part of it.

## The retest

<img src="./assets/slots.svg" width="100%" alt="With the routing cookie set to staging the response has no contactData. With the cookie set to self the request reaches production, which still returns it.">

The app ran on Azure App Service, which can keep several versions of an app in separate deployment slots. The `x-ms-routing-name` cookie decides which slot answers. The client can set it, and `self` means production.

I sent the same request to both slots:

```http
POST /api/events HTTP/2
Host: target.example
Content-Type: application/json
Cookie: x-ms-routing-name=self
```

| Cookie value | Slot | `contactData` in the response |
| --- | --- | --- |
| `staging` | Staging | Gone |
| `self` | Production | Still there |

The fix itself worked. It had never been moved to production, so one cookie was enough to reach the old code every time.

The `Set-Cookie` headers also mentioned `TiPMix`, Azure's traffic-splitting mechanism. Some ordinary visitors were probably landing on the vulnerable slot without changing anything.

The cookie is a standard platform feature, not a vulnerability. The problem was two versions of the code answering behind one address, with the old one still exposing personal data.

## The fix

<img src="./assets/swap.svg" width="100%" alt="A slot swap moves the patched build to production, then both slots are checked separately.">

1. Return only fields from an explicit allowlist, and drop contact data on the server.
2. Move the patched build to production with a slot swap or a redeploy.
3. Check every slot separately by forcing it with the cookie.
4. Restrict public access to slots that don't serve users, and reset traffic splitting after testing.
5. Add a test that fails if `contactData` ever appears in a public response.

## Timeline

<img src="./assets/timeline.svg" width="100%" alt="Early November: exposure reported, confirmed and rewarded, then the retest shows production still leaking. Mid November: reproduced by analysts in 22 minutes. Late November: fix live on production. December: both reports rewarded and closed.">

## What I took from it

- **Retest every fix.** "Fixed" means someone deployed a patch, not that it reached every environment.
- **Read `Set-Cookie`.** `x-ms-routing-name` and `TiPMix` hint that several versions may sit behind one address.
- **Compare the API with the page.** Fields that appear in the response but not on screen are a good place to start.
