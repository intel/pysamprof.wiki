### Example for Ubuntu 18.04

After build, copy `pyext/build/pysamprof.so` and `pyext/build/trace_writer/pysamprof-server` in folder `~/example`  
```
vagrant@ubuntu-bionic:~/example$ tree
.
├── pysamprof-server
├── pysamprof.so
└── scripts
    └── test.py

1 directory, 3 files
```  
Look at the contents of the `test.py` file:

```
vagrant@ubuntu-bionic:~/example$ cat scripts/test.py
```
```python
#!/usr/bin/env python
import pysamprof
import threading
import os

def task():
    import time
    import socket
    stop = time.time() + 1
    while time.time() <= stop:
        pass

if __name__ == '__main__':
    pysamprof.start('%s/result/trace' % (os.getcwd()))
    th = threading.Thread(target=task)
    th.start()
    th.join()
```
Run this script with `PYTHONPATH` variable pointing to the folder containing `pysamprof.so` and `pysamprof-server` to create trace

```
vagrant@ubuntu-bionic:~/example/scripts$ PYTHONPATH=../ python test.py
vagrant@ubuntu-bionic:~/example/scripts$ tree ../
../
├── pysamprof-server
├── pysamprof.so
└── scripts
    ├── result
    │   └── trace
    │       ├── 2751.0.raw
    │       └── 2751.0.symraw
    └── test.py

3 directories, 5 file
```
It's time to convert trace to pprof format(you must create appropriate folders before):

``` 
vagrant@ubuntu-bionic:~/example/scripts$ mkdir result/pprof_out
vagrant@ubuntu-bionic:~/example/scripts$ mkdir result/convert_proto
vagrant@ubuntu-bionic:~/example/scripts$ mkdir result/seaout

PYTHONPATH=../../pysamprof/3rd_party/protobuf/python/ python ../../pysamprof/trace_writer/python/raw2pprof.py \
--raw  ./result/trace/2751.0.raw  --symbols ./result/trace/2751.0.symraw --out ./result/pprof_out/trace.pprof --resolve

vagrant@ubuntu-bionic:~/example/scripts$ go tool pprof -proto -output ./result/convert_proto/trace.pprof \ ./result/pprof_out/trace.pprof
Generating report in ./result/convert_proto/trace.pprof
```

Download **SEAPI** from https://github.com/01org/IntelSEAPI and convert to `json` format
```
vagrant@ubuntu-bionic:~/example$ git clone https://github.com/01org/IntelSEAPI
vagrant@ubuntu-bionic:~/example/scripts$ PYTHONPATH=../../pysamprof/3rd_party/protobuf/python/ \
python ../IntelSEAPI/runtool/sea_runtool.py -i ./result/convert_proto/ -o ./result/seaout/trace -f gt

Parsing: trace.pprof [ . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . ]
Merging traces [ . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . ]
/home/vagrant/example/scripts/result/seaout/trace.trace.pprof.zip 11.8 KB
limits: [2045419578023L, 2046508876142L]
Time Elapsed: 0:00:04
```

Final structure `~/example` folder:
```
vagrant@ubuntu-bionic:~/example/scripts$ tree .. -I IntelSEAPI
..
├── pysamprof-server
├── pysamprof.so
└── scripts
    ├── result
    │   ├── convert_proto
    │   │   └── trace.pprof
    │   ├── pprof_out
    │   │   └── trace.pprof
    │   ├── seaout
    │   │   ├── trace.trace.pprof-0.json
    │   │   └── trace.trace.pprof.zip
    │   └── trace
    │       ├── 2751.0.raw
    │       └── 2751.0.symraw
    └── test.py

6 directories, 9 files
```
Now, you can see result in Chrome:  

In the address bar of chrome write: `chrome://tracing/`  
Click the button `Load` and specify the path to `trace.trace.pprof-0.json` folder

[![Full screen picture](https://raw.githubusercontent.com/wiki/intel-go/pysamprof/trace_example.PNG)](https://raw.githubusercontent.com/wiki/intel-go/pysamprof/trace_example.PNG)