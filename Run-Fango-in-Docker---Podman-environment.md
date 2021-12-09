**Method of running inside podman container (podman is open source docker).**
by Morpheus  

First make staging build of binaries using the following Dockerfile.
Build it using `podman build -t fangostage -f ~/oci/Dockerfile.fangostage`:
```
FROM docker.io/library/debian:buster-slim

RUN apt update && apt install git gcc-8 g++-8 make cmake libboost-all-dev -y && apt clean all \
&& cd \
&& git clone -b master --single-branch --depth 1 https://github.com/FandomGold/fango.git \
&& cd fango && mkdir build && cd build \
&& CC=gcc-8 CXX=g++-8 cmake -DCMAKE_BUILD_TYPE=Release .. && make -j8
```
Daemon could be run from here but to go a step further by taking the binaries only into a minimal environment -
Build it using `podman build -t fangoprod -f ~/oci/Dockerfile.fangoprod`:
```
FROM busybox:glibc

COPY --from=fangostage /usr/lib/x86_64-linux-gnu/librt.so /lib/librt.so.1
COPY --from=fangostage /usr/lib/x86_64-linux-gnu/libdl.so /lib/libdl.so.2
COPY --from=fangostage /usr/lib/x86_64-linux-gnu/libstdc++.so.6 /lib/libstdc++.so.6
COPY --from=fangostage /lib/x86_64-linux-gnu/libgcc_s.so.1 /lib/libgcc_s.so.1
COPY --from=fangostage /fango/build/src/fangod /usr/bin/fangod
COPY --from=fangostage /fango/build/src/simplewallet /usr/bin/simplewallet
COPY --from=fangostage /fango/build/src/miner /usr/bin/miner
EXPOSE 18180 10808
CMD ["fangod","--version"]
```
Then run the daemon from a script with the following command:
```
podman run --rm -it --name=fangod --net=host \
-v /storageb/fango-data:/root/fango-data:z \
fangoprod fangod \
--data-dir /root/fango-data
```
The -v switch maps our data-dir from the local filesystem to /root/fango-data in the container.