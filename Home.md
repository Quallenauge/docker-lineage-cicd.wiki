Welcome to the docker-lineage-cicd wiki!
My example script:
`cat startAndroidBuild.sh`
```
#!/bin/bash

# LineageBuilder

docker run \
    -t -i \
    --rm \
    --memory=8G \
    --name "LineageOSBuilder" \
    -e "USE_CCACHE=1" \
    -e "CCACHE_COMPRESS=true" \
    -e "DEBUG=true" \
    -e "USER_NAME=John Doe" \
    -e "USER_MAIL=john.doe@awesome.email" \
    -e "BRANCH_NAME=lineage-15.1" \
    -e "DEVICE_LIST=YTX703L" \
    -e "OTA_URL=http://cool.domain/api" \
    -v "/androiddev/ccache:/srv/ccache" \
    -v "/androiddev/android:/srv/src" \
    -v "/androiddev/zips:/srv/zips" \
    -v "/androiddev/local_manifests:/srv/local_manifests" \
    -v "/androiddev/buildbot_home:/home/buildbot" \
    private/docker-lineage-cicd "$@"

ID=`docker ps --no-trunc -q --filter "name=LineageOSBuilder"`
echo $ID
cgset --copy-from "" "docker/$ID"
```