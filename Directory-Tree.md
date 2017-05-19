```
/repo

  /apt
    ... APT Files ...

  /yum
    /perfsonar-repo-production-1.0-1.noarch.rpm
    /perfsonar-repo-staging-1.0-1.noarch.rpm
    /perfsonar-repo-nightly-1.0-1.noarch.rpm

/production

  /debian
    /jessie
    /wheezy
    ... Standard Debian repo structure ...

  /el

    /6
      /i386
      /x86_64

    /7
      /x86_64
      /arm64

    /sources

/staging
  ... Same structure as production ...

/nightly
  ... Same structure as production ...

/vault
  /3.3
  /3.4
  /3.5
  /... etc. ...
```