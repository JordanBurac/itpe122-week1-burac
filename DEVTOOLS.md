# Part B — DevTools Investigation (`https://www.dorsu.edu.ph`)

## B1. Elements Panel

* **Inspected Element:** Main university title ("Davao Oriental State University") in the header
* **Tag Name:** `<h1>`
* **Attribute:** `class="site-title"`
* **Parent Element:** `<div class="site-branding">`

![Elements Panel Screenshot](screenshots/b1-elements.png)

**Why did the change disappear upon reloading?**
> Editing the text in DevTools only changes the temporary copy of the page loaded in my browser's memory, so hitting reload just pulls the original, untouched file from the DOrSU server again.

---

## B2. Styles Panel

* **Selected Element:** `<h1>` (`.site-title`)
* **`color`:** `rgb(17, 24, 39)`
* **`font-family`:** `"Plus Jakarta Sans", "Inter", sans-serif`
* **`font-size`:** `24px`
* **Crossed-out CSS Property:** `font-size: 2em;` (from the browser's default `user agent stylesheet`)

**Why did the browser ignore this crossed-out property?**
> The browser ignored its own default `user agent` font size because DOrSU's custom stylesheet has a more specific rule for `.site-title`, which overrides the browser's default styling.

![Styles Panel Screenshot](screenshots/b2-styles.png)

---

## B3. Network Panel

| What I checked | My finding |
| :--- | :--- |
| **Request URL** | `https://www.dorsu.edu.ph/` |
| **Request method** | `GET` |
| **Status code** | `200` |
| **Content-Type (response header)** | `text/html; charset=UTF-8` |
| **Server (response header, if shown)** | `cloudflare` |
| **Total number of requests** | `64` |
| **Total data transferred** | `3.8 MB` |
| **Load time (no throttling)** | `1.85 s` |
| **Load time (Slow 4G)** | `14.60 s` |
| **Largest file and its size** | Main banner image (`680 kB`) |

![Network Panel Screenshot](screenshots/b3-network.png)

---

## B4. Reflection

> The page makes so many separate requests because the initial HTML file is just the skeleton—the browser still has to go back and fetch every stylesheet, JavaScript file, font, and news photo one by one. When I switched the network to Slow 4G, the load time jumped from under two seconds to almost fifteen seconds because downloading nearly 4 MB of images and scripts takes a while on a throttled connection. For students living in municipalities across Davao Oriental where mobile data is weak or unstable, heavy pages like this can take forever to load or time out completely when they are just trying to check announcements or access student portals.