This page is dedicated to developers who wish to host their own instance of the migas service.

# Container
Everything needed to run the migas service is bundled and usable with `docker compose`. To start a local instance:

1) `git clone https://github.com/nipreps/migas-server.git`
2) `cd migas-server`
3) `make compose-up`

Note: You may need to have `hatch` for proper versioning.

# Local
If you want to install and run the server locally, you can install this package with pip:

```
# current master
pip install https://github.com/nipreps/migas-server/archive/refs/heads/master.zip

# or a tagged release
pip install hhttps://github.com/nipreps/migas-server/archive/refs/tags/0.3.2.zip
```

* Note that you will need to the non-Python packages separately (See [Dependencies](https://github.com/nipreps/migas-server/wiki/Dependencies) page)
