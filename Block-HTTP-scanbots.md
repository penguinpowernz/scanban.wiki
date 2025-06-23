This allows to block scan bots that try to exploit your HTTP endpoints.  You could copy this code and paste it into `/etc/scanban.d/http.toml`.  Note that you could drop the 

```toml
files = [
  "/var/log/nginx/access.log",
  "/var/log/apache/access.log",
]

[[rules]]
threshold = 1
bantime = 24
patterns = [
  "\\.php\" for",
  "\\.pl\" for",
  "\\.aspx\" for",
  "\\.cgi\" for",
  "XDEBUG_SESSION_START=phpstorm",
  "/cgi-bin/",
  "/phpMyAdmin/",
  "/webfig/",
  "/wp-admin/",
  "/wp-includes/",
  "/wordpress",
  "/boaform/",
  "/kube-system/daemonsets/",
  "/autodiscover/autodiscover.json\\?@zdi/Powershell",
  "/kube-system/daemonsets/",
  "/api/sonicos/auth",
  "/dana-na/",
  "/\\.git/",
  "/\\.env\" for",
]
```


## Nginx logs

Look at these guys trying to access non-existent PHP files:
```
79.124.58.198 - - [22/Jun/2025:18:44:06 +0000] "GET /users/sign_in HTTP/1.1" 200 1563 "https://xx.xx.xx.xx:443/?XDEBUG_SESSION_START=phpstorm" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/78.0.3904.108 Safari/537.36"
159.89.170.59 - - [22/Jun/2025:22:16:53 +0000] "GET /systembc/password.php HTTP/1.1" 301 194 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/108.0.0.0 Safari/537.36"
159.89.170.59 - - [22/Jun/2025:22:16:53 +0000] "GET /password.php HTTP/1.1" 301 194 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/108.0.0.0 Safari/537.36"
159.89.170.59 - - [22/Jun/2025:22:16:55 +0000] "GET /upl.php HTTP/1.1" 301 194 "-" "Mozilla/5.0"
159.89.170.59 - - [22/Jun/2025:22:16:55 +0000] "GET /1.php HTTP/1.1" 301 194 "-" "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/108.0.0.0 Safari/537.36"
52.169.143.120 - - [22/Jun/2025:22:30:25 +0000] "GET /wp-content/plugins/hellopress/wp_filemanager.php HTTP/1.1" 301 194 "-" "-"
52.169.143.120 - - [22/Jun/2025:22:30:25 +0000] "GET /wp-content/plugins/hellopress/wp_filemanager.php HTTP/1.1" 404 738 "-" "-"
52.169.143.120 - - [22/Jun/2025:22:30:26 +0000] "GET /wp-content/languages/index.php HTTP/1.1" 301 194 "-" "-"
52.169.143.120 - - [22/Jun/2025:22:30:26 +0000] "GET /wp-content/languages/index.php HTTP/1.1" 404 738 "-" "-"
52.169.143.120 - - [22/Jun/2025:22:30:26 +0000] "GET /wp-admin/index.php HTTP/1.1" 301 194 "-" "-"
52.169.143.120 - - [22/Jun/2025:22:30:27 +0000] "GET /wp-admin/index.php HTTP/1.1" 404 738 "-" "-"
52.169.143.120 - - [22/Jun/2025:22:30:27 +0000] "GET /autoload_classmap.php?p= HTTP/1.1" 301 194 "-" "-"
```