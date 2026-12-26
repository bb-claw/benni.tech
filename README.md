# benni.tech

Plain static site: hand-written HTML + three alternative CSS themes. No build
step, no JavaScript, no web fonts, no external requests.

```
index.html              first page: intro, Mini Feed (3 items), changelog link
cv/ projects/ bookmarks/ contact/   one index.html each (clean URLs)
articles/<slug>/        old blog posts (2021, converted from Hugo; same URLs)
about/                  redirect from the old Hugo /about/ page to /contact/
pub/                    flat file dump (shared via bin/dump_pub.sh)
style-clean.css         default theme; colours are CSS variables at the top (light + dark)
style-mono.css          terminal/monospace theme
style-brutal.css        brutalist theme
ping.txt                "ok\n" — tiny connectivity-check endpoint
bin/                    local tooling scripts (not deployed)
config/                 nginx config consumed by the server setup (not deployed)
```

## Add a note

Add one `<li>` at the top of the Mini Feed list in `index.html` and remove the
oldest so exactly 3 remain:

```html
<li><span class="date">2026-10-06</span> Text of the note. <a href="...">link</a></li>
```

## Add a page or article

Copy an existing `*/index.html`, change `<title>` and the content. For a new
top-level page also add it to the `<nav>` of every page.

## Preview locally

```sh
python3 -m http.server 8000   # or: busybox httpd -f -p 8000
```

## Deploy

Copy the files to any static web server document root, e.g.:

```sh
rsync -av --delete --exclude .git --exclude README.md --exclude LICENSE --exclude CLAUDE.md --exclude .githooks/ --exclude bin/ --exclude config/ ./ user@host:/var/www/benni.tech/
```

## Use as an Internet check

```sh
curl -fsS --max-time 5 https://benni.tech/ping.txt   # prints "ok" when online
```

Exit code 0 = online. Serve `ping.txt` with caching disabled so a proxy/cache
can't answer for a dead uplink, e.g. nginx:

```nginx
location = /ping.txt { add_header Cache-Control "no-store"; }
```
