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
  "\\.php\\" for",
  "\\.pl\\" for",
  "\\.aspx\\" for",
  "\\.cgi\\" for",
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