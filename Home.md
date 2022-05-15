Iteration 1 worked well enough that there doesn't seem to be any reason to continue.

Previously I was basing static site containers on [stut/http-base](https://github.com/stut/http-base) which is a docker image running [thttpd](https://acme.com/software/thttpd/). Each instance used a consistent 160MB of memory.

The new image, based on this container, uses around 1MB of memory when handling occasional requests, and appears to scale linearly with the level of traffic. Note that these are anecdotal observations, benchmarking is yet to be performed.