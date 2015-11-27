{Small} use **bundles.json** file to configure **UI routes**.

Example:
```json
{
  "version": "1.0.0",
  "bundles": [
    {
      "uri": "home",
      "pkg": ".bundle.home",
      "rules": {
        "page1": "MyPage1",
        "page2": "MyPage2"
      }
    }
  ]
}
```

### Main route

The **pkg** is the package id of the bundle.
The **uri** and the **pkg** compose of the main route.

From | To
-----|----
home<br/>home/index.html<br/>home.html | Bundle entrance

#### entrance

The default page or the principal class of the bundle.

Bundle type | Default page | Example
------------|--------------|--------
Android     | Launcher activity
iOS         | Same name controller with the bundle id's last component | id: net.wequicl.smallios.bundle.home<br/>entrance: HomeController
Web         | index.html

---

### Sub routes

The **rules** specify sub routes.

### Bundle configuration

Key | Description | Example | Note
----|-------------|---------|------
 uri|             | home
 pkg| the bundle package id | .bundle.home<br/>[host id].bundle.home | If start with "\.", take the host package id as prefix
rules| uri routes | [from]:[to] |