### What is first

### Let's get to it

Following the instructions at [Installing Prizms](https://github.com/timrdf/prizms/wiki/Installing-Prizms), we run:

```
sudo apt-get update; sudo apt-get install curl

cd; bash < <(curl -sL http://purl.org/twc/install/prizms | grep -v "^#..bin/bash$")

opt/prizms/bin/install.sh --me http://tw.rpi.edu/instances/TimLebo --my-email timrdf@gmail.com --proj-user prizms --repos git@github.com:tetherless-world/opendap.git --upstream-ckan --our-base-uri http://opendap.tw.rpi.edu --our-source-id us --our-datahub-id twc-opendap
```

Any other developer would use the same install arguments, but changing their URI and email address (`--me` and `--my-email`).

#### On datahub.io

Every week, Prizms submits http://opendap.tw.rpi.edu's metadata to datahub.io, at http://datahub.io/dataset/twc-opendap. Although the site doesn't link to it, we can observe the edit history at http://datahub.io/dataset/history/twc-opendap.