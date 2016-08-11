### generate network
    python net.py 5 100 100

### benchmark
    /opt/caffe/build/tools/caffe time -model train.prototxt -iterations 10 -gpu 0

### gpu query
    /opt/caffe/build/tools/caffe device_query
