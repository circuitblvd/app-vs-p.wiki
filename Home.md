# Video streaming application on SPDK OCSSD
## Running applications on SPDK OCSSD
We describe how applications run on SPDK OCSSD by typically partitioning the single physical SSD device. Video streaming is a fitting application since it requires relatively high bandwidth and low latencies for each stream. As the capacity of modern SSDs is increasing rapidly, it makes a lot of sense to partition the SSDs by OCSSD framework to guarantee QoS for the individual I/O streams.

## Video streaming server off OCSSD ftl_bdev
We run our video streaming server app on top of the system we built as described in the previous tech notes. We chose to run video servers on top of NVMe-oF TCP connections where each OCSSD ftl_bdev is exposed as a kernel block device. Video servers run inside Docker containers on the same physical machine as OCSSD qemu-nvme VM runs. Each video server exposes IP address/port pairs for RTMP compatible video players or HTML5 web browsers to stream videos.

![Fig 1. System Overview](https://github.com/circuitblvd/wiki-images/blob/master/app1.PNG "Fig 1. System Overview")
![alt text](https://github.com/adam-p/markdown-here/raw/master/src/common/images/icon48.png "Logo Title Text 1")

## Installing and launching video servers
First, clone the app-vs-p Docker source files and build the container image.

```bash
cbuser@pm111:~/github$ git clone https://github.com/circuitblvd/app-vs-p.git
cbuser@pm111:~/github/app-vs-p$ docker build -t app-vs-p .
```
![Fig 2. Four web video players streaming from ftl_bdevs](https://github.com/circuitblvd/wiki-images/blob/master/app2.PNG  "Fig 2. Four web video players streaming from ftl_bdevs")