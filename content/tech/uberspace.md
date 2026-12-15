---
title: "Setting up routes and subdomains on an Uberspace asteroid"
date: "2026-12-15"
draft: false
tags:
  - selfhosting
---

Here's some advice for how to have your services running on specific routes (like `https://example.uber.space/flux`) and subdomains (like `https://nextcloud.example.uber.space/`) on your Uberspace asteroid. That stuff is probably in the [Uberspace manual](https://u7manual.uberspace.de/), but I had a bit of a hard time getting things set up with the info I found there, because those docs kind of assume you are only running one service/software on your asteroid (that's your Uberspace server). So here's my addendum:

## Routes

There's basically two cases for this:

- You have a backend service running on a certain port and you want to point a specific route like `https://example.uber.space/flux` to point to whatever port that software -- in this case, say, [Miniflux](https://u7lab.uberspace.de/guide_miniflux/) -- is running on. Confirm that your service is running (e.g. on port 9000) and it's as simple as running `uberspace web backend set /flux --http --port 9000` on your asteroid.

- But then there's full-stack PHP software like the URL shortener [YOURLS](https://u7lab.uberspace.de/guide_yourls/), which you will install into a folder like `/var/www/virtual/example/html/yourls`. Now you need to tell Uberspace to run an HTTP server for the `/yourls` route and handle all the PHP files. If you cloned yourls into the correct folder (named like your desired route), you can now set up an Apache server for this folder by running: `uberspace web backend set /yourls --apache`. YOURLS will now be available under `https://example.uber.space/yourls`.

## Subdomains

In order to create subdomains you do mostly the same.

- If it's a backend service like Miniflux, just run `uberspace web backend set nextcloud.example.uber.space --http --port 9000`.

- If it's a PHP service like [Nextcloud](https://u7lab.uberspace.de/guide_nextcloud/) and you want it to be accessible via `https://nextcloud.example.uber.space`, instead of downloading the files to a new folder inside `/var/www/virtual/example/html/`, you create a new folder called `nextcloud.example.uber.space` inside of `/var/www/virtual/example/` and put all the Nextcloud files in there. Now in order to set up an Apache server for the subdomain, you run `uberspace web backend set nextcloud.example.uber.space --apache`.

And that's it! Actually, it's pretty straightforward. I think most confusion steams from the fact that the Uberspace docs tell you to put everything into `/var/www/virtual/example/html/` folder, which is the correct way, if you want to have some software accessible through the root URL (`https://example.uber.space` in our case). But if you're running several softwares in parallel on your asteroid, routes and subdomains are the way.
