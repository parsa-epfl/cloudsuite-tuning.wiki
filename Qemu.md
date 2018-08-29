## Caution
This document is not the ultimate version. Some of the referred links are to commits which were branch heads at the time of writing this document. It is more an internal documentation for the `cloudsuite` team to be informed of what was done to run the benchmarks inside Qemu. 
## Building our Qemu
It would be most like the instructions [here](https://parsa-epfl.github.io/qflex//pages/download/) but it has changed a bit and there are several additional things to be aware of. 

TODO: add the edited version of the download page and add the gotcha about ubuntu 18 and using docker to build the stuff.

## Our Docker compatible ubuntu image
In order to run Docker inside Qemu you have to use the ubuntu image from [here](https://github.com/parsa-epfl/images/tree/b07d67618b49271cde5dcd80f7826bdaeb4a2713/ubuntu-16.04-blank) which is head of the branch `install-docker-update` as of today. You have to do `git checkout` to the specific version in `images` sub-module and then use `git lfs fetch; git lfs pull;` to pull the big image files. 

Remember to use `initrd.img-4.4.0-83-generic-DockerInstalled` as the `initrd` option for Qemu. We will go through how to use the image files to run Qemu instances in next sections.
## Single Qemu instance
You can use the `qemu-system-aarch64` executable and run the instance by passing the image files as arguments. But it is easier to use the preset scripts from our repository. You can follow the instructions [here](https://github.com/parsa-epfl/qflex/tree/master/scripts) to use our preset scripts to run the Qemu instance, using this method you only need to configure a file to point to the image files and then run the instance using a single command.
## Multiple Qemu instances
To run multiple Qemu instances you can use `mrun` which is a `python` script developed by @katetsu. It is highly under development so make sure to be synchronized with the team before using it. First we had problem with the edge version of `mrun` to run multiple instances with `ns3` network simulation enabled. Hoss fixed the issue and we used the mrun version from [here](https://github.com/parsa-epfl/qflex/tree/4d938fa97c6984ab3d5f7c9b52f890ecfec72593/scripts/mrun) for the reset of the work. The version mentioned is the head of the branch `mrun_fix` as of today. 

After you checked out the version mentioned above you have to configure mrun scripts to run multiple instances. `mrun` has a good help which you can find out by doing `./mrun -h`. If this is the very first time you are using `mrun` you have to do several `pip install`s to install its dependencies. To generate the sample configuration files simply do `./mrun -g`. There will be two files generated. One file which is the setup file is pointing to the other as the instance configuration. You can have as many instance configuration files as you want and point to them in the setup configuration file. 

Here there are sample configuration files which I used for the rest of the work. You can see one setup file pointing to two instance files. We configured some port numbers for each of the instances to be different. You can see the serial port number set for the `q1` instance to `5555` for example, which will cause `mrun` to run the instance with a serial console enabled listening on `5555` so you can use `telnet localhost 5555` to connect to the console of the machine. 
```
<!-- qemu-setup-sample-file.xml -->
<setup>
    <instance>
        <file>/home/aasgari/Documents/qflex/scripts/mrun/q1.xml</file>
    </instance>
        <instance>
        <file>/home/aasgari/Documents/qflex/scripts/mrun/q2.xml</file>
    </instance>
</setup>
```
```
<!-- /home/aasgari/Documents/qflex/scripts/mrun/q1.xml -->
<instance>
    <executable>
        <binary>/home/aasgari/Documents/qflex/qemu/aarch64-softmmu/qemu-system-aarch64</binary>
    </executable>
    <parameter>
        <enabled>on</enabled>
        <option>-machine</option>
        <arg>virt</arg>
    </parameter>
    <parameter>
        <enabled>on</enabled>
        <option>-cpu</option>
        <arg>cortex-a57</arg>
    </parameter>
    <parameter>
        <enabled>on</enabled>
        <option>-smp</option>
        <arg>4
        </arg>
    </parameter>
    <parameter>
        <enabled>on</enabled>
        <option>-m</option>
        <arg>2000</arg>
    </parameter>
    <parameter>
        <enabled>on</enabled>
        <option>-kernel</option>
        <arg>/home/aasgari/Documents/qflex/images/ubuntu-16.04-blank/vmlinuz-4.4.0-83-generic
        </arg>
    </parameter>
    <parameter>
        <enabled>on</enabled>
        <option>-initrd</option>
        <arg>/home/aasgari/Documents/qflex/images/ubuntu-16.04-blank/initrd.img-4.4.0-83-generic-DockerInstalled</arg>
    </parameter>
    <parameter>
        <enabled>on</enabled>
        <option>-append</option>
        <arg>'root=/dev/sda2'
        </arg>
    </parameter>
    <parameter>
        <enabled>on</enabled>
        <option>-global</option>
        <arg>virtio-blk-device.scsi=off</arg>
    </parameter>
    <parameter>
        <enabled>on</enabled>
        <option>-device</option>
        <arg>virtio-scsi-device,id=scsi
        </arg>
    </parameter>
    <parameter>
        <enabled>on</enabled>
        <option>-drive</option>
        <arg>
            file=/home/aasgari/Documents/qflex/images/ubuntu-16.04-blank/ubuntu-16.04-lts-blank.qcow2,id=rootimg,cache=unsafe,if=none
        </arg>
    </parameter>
    <parameter>
        <enabled>on</enabled>
        <option>-device</option>
        <arg>scsi-hd,drive=rootimg</arg>
    </parameter>
    <parameter>
        <enabled>on</enabled>
        <option>-rtc</option>
        <arg>driftfix=slew</arg>
    </parameter>
    <parameter>
        <enabled>on</enabled>
        <option>-serial</option>
        <arg>telnet:localhost:5555,server,nowait</arg>
    </parameter>
    <parameter>
        <enabled>on</enabled>
        <option>-name</option>
        <arg>q1</arg>
    </parameter>
    <parameter>
        <enabled>on</enabled>
        <option>-accel</option>
        <arg>tcg,thread=single</arg>
    </parameter>
    <parameter>
        <enabled>on</enabled>
        <option>-nographic</option>
        <arg>
        </arg>
    </parameter>
    <parameter>
        <enabled>on</enabled>
        <option>-netdev</option>
        <arg>user,id=net1,hostfwd=tcp::2222-:22</arg>
    </parameter>
    <parameter>
        <enabled>on</enabled>
        <option>-device</option>
        <arg>virtio-net-device,mac=52:54:00:00:02:12,netdev=net1</arg>
    </parameter>
        <parameter>
        <enabled>on</enabled>
        <option>-exton</option>
        <arg></arg>
    </parameter>
</instance>
```
```
<!-- /home/aasgari/Documents/qflex/scripts/mrun/q2.xml -->
<instance>
    <executable>
        <binary>/home/aasgari/Documents/qflex/qemu/aarch64-softmmu/qemu-system-aarch64</binary>
    </executable>
    <parameter>
        <enabled>on</enabled>
        <option>-machine</option>
        <arg>virt</arg>
    </parameter>
    <parameter>
        <enabled>on</enabled>
        <option>-cpu</option>
        <arg>cortex-a57</arg>
    </parameter>
    <parameter>
        <enabled>on</enabled>
        <option>-smp</option>
        <arg>4
        </arg>
    </parameter>
    <parameter>
        <enabled>on</enabled>
        <option>-m</option>
        <arg>2000</arg>
    </parameter>
    <parameter>
        <enabled>on</enabled>
        <option>-kernel</option>
        <arg>/home/aasgari/Documents/qflex/images/ubuntu-16.04-blank/vmlinuz-4.4.0-83-generic
        </arg>
    </parameter>
    <parameter>
        <enabled>on</enabled>
        <option>-initrd</option>
        <arg>/home/aasgari/Documents/qflex/images/ubuntu-16.04-blank/initrd.img-4.4.0-83-generic-DockerInstalled</arg>
    </parameter>
    <parameter>
        <enabled>on</enabled>
        <option>-append</option>
        <arg>'root=/dev/sda2'
        </arg>
    </parameter>
    <parameter>
        <enabled>on</enabled>
        <option>-global</option>
        <arg>virtio-blk-device.scsi=off</arg>
    </parameter>
    <parameter>
        <enabled>on</enabled>
        <option>-device</option>
        <arg>virtio-scsi-device,id=scsi
        </arg>
    </parameter>
    <parameter>
        <enabled>on</enabled>
        <option>-drive</option>
        <arg>
            file=/home/aasgari/Documents/qflex/images/ubuntu-16.04-blank/ubuntu-16.04-lts-blank.qcow2,id=rootimg,cache=unsafe,if=none
        </arg>
    </parameter>
    <parameter>
        <enabled>on</enabled>
        <option>-device</option>
        <arg>scsi-hd,drive=rootimg</arg>
    </parameter>
    <parameter>
        <enabled>on</enabled>
        <option>-rtc</option>
        <arg>driftfix=slew</arg>
    </parameter>
    <parameter>
        <enabled>on</enabled>
        <option>-serial</option>
        <arg>telnet:localhost:5556,server,nowait</arg>
    </parameter>
    <parameter>
        <enabled>on</enabled>
        <option>-name</option>
        <arg>q2</arg>
    </parameter>
    <parameter>
        <enabled>on</enabled>
        <option>-accel</option>
        <arg>tcg,thread=single</arg>
    </parameter>
    <parameter>
        <enabled>on</enabled>
        <option>-nographic</option>
        <arg>
        </arg>
    </parameter>
    <parameter>
        <enabled>on</enabled>
        <option>-netdev</option>
        <arg>user,id=net1,hostfwd=tcp::2221-:22</arg>
    </parameter>
    <parameter>
        <enabled>on</enabled>
        <option>-device</option>
        <arg>virtio-net-device,mac=52:54:00:00:02:13,netdev=net1</arg>
    </parameter>
    <parameter>
        <enabled>on</enabled>
        <option>-exton</option>
        <arg></arg>
    </parameter>
</instance>
```
Finally you can use the following command to run the multiple Qemu instances using `mrun`:
`./mrun -r qemu-setup-sample-file.xml -qmp`
## Multiple Qemu instances with simulated network
### Building our `ns3`
