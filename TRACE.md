
## A1. Finding the Server's IP Address

```
C:\Windows\System32>nslookup www.dorsu.edu.ph
Server:  UnKnown
Address:  192.168.1.1

Non-authoritative answer:
Name:    www.dorsu.edu.ph
Addresses:  2606:4700:3036::6815:1e68
          2606:4700:3036::ac43:acbf
          104.21.30.104
          172.67.172.191
```

## The journey of a URL

1. **The URL** — A URL is basically the full web address that tells my browser what site I want to visit and how to reach it. Using `https://www.wikipedia.org/wiki/Internet` (or `https://www.dorsu.edu.ph/`) as an example, **`https://`** is the protocol that sets the rules for a safe connection, **`www.wikipedia.org`** (or `www.dorsu.edu.ph`) is the domain name pointing to the specific website's server, and **`/wiki/Internet`** (or `/`) is the path showing the exact page I'm trying to open.

2. **DNS lookup** — Since computers only understand numerical IP addresses instead of words, the browser uses the Domain Name System (DNS)—kind of like the internet's contact list—to look up the domain. It checks its own saved memory (cache) first, and if it doesn't find a match, it asks a DNS resolver to track down the right name servers. Eventually, it gets back the server's actual IP address (like `198.35.26.96` in my example above) so it knows where to go.

3. **Connection** — Now that my browser has the IP address, it sets up a reliable link with the server through a quick back-and-forth check called a TCP three-way handshake. Because the link starts with **HTTPS**, the **"S"** stands for **Secure**, which adds an extra TLS security check right after connecting. During this step, the server shows its digital ID certificate and both sides set up encryption so nobody snooping on the network can read or mess with my data.

4. **HTTP request** — Once the secure connection is good to go, my browser sends over an HTTP request asking the server for the webpage. This message includes the **method**—usually `GET`, which just means "please send me this page"—along with the specific **path** I'm looking for, like `/` for the homepage. It also attaches a few extra notes (headers) telling the server things like what browser I'm using so it knows how to reply properly.

5. **HTTP response** — The server takes my request, finds the webpage files, and sends back an HTTP response. At the top of the reply is a **status code** like `200 OK` (meaning everything worked) followed by **headers** that describe the file type and size. Finally, the main part of the response delivers the actual **HTML** code for the page.

6. **Rendering** — When the HTML arrives, the browser reads it to build a structural map called the **DOM** (Document Object Model), and because external files aren't embedded directly inside the HTML, it makes extra HTTP requests to fetch linked CSS, JavaScript, and images. Next, it turns the downloaded stylesheets into the **CSSOM** (CSS Object Model) and combines it with the DOM to run **layout**, which calculates the exact size and position of every element on the screen. Finally, the browser performs the **paint** step to turn all those calculations into actual pixels so I can see the finished page.

## A3. Trace Diagram

![My URL trace diagram](images/trace-diagram.png)

*(Reminder: Sketch three boxes—**Client (My Browser)**, **DNS Server**, and **Web Server**—with arrows showing: 1) DNS Query to DNS Server, 2) IP Address Response back to Client, 3) TCP/TLS Handshake + HTTP GET Request to Web Server, and 4) HTTP Response (HTML, CSS, JS, Images) back to Client. Save your photo or drawing as `images/trace-diagram.png`!)*

## A4. Follow-up Questions

1. **In your trace, which computer is the client and which is the server?**  
   In my trace, **my own laptop/device (running the web browser)** is the **client** because it is the one starting the conversation and asking for information. The remote computer hosting the website files (such as DOrSU's web host or Wikipedia's server) is the **server** because it listens for incoming requests and sends back the requested webpage data.

2. **If the DNS lookup fails, what does the user see in the browser?**  
   If the DNS lookup fails, the browser never gets the IP address it needs to reach the website, so it displays an error page instead of the site. Depending on the browser, you'll usually see a message like **"This site can't be reached"** alongside an error code such as **`DNS_PROBE_FINISHED_NXDOMAIN`** (meaning the domain name couldn't be found) or **`ERR_NAME_NOT_RESOLVED`**.

3. **What is the difference between status codes 200, 301 and 404? Give a real-life situation for each.**  
   * **200 (OK):** This means the request succeeded and the server sent back the exact page you asked for. *Real-life situation:* You type `https://www.dorsu.edu.ph` into your browser and the official university homepage loads normally on your screen.
   * **301 (Moved Permanently):** This means the page or site has permanently moved to a new web address, so the server automatically redirects your browser to the updated URL. *Real-life situation:* You type an old address like `http://dorsu.edu.ph` (without `https://` or `www`), and the server automatically sends you to the secure `https://www.dorsu.edu.ph` version.
   * **404 (Not Found):** This means the server itself is working and reachable, but the specific page or file path you requested doesn't exist there. *Real-life situation:* You click an old link to a past school announcement or mistype the end of a URL (like `https://www.dorsu.edu.ph/nonexistent-page`), and the site displays a "Page Not Found" error.