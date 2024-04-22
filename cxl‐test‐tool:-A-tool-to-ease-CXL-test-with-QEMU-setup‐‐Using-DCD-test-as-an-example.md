To make cxl software testing with QEMU simple even for someone that is not familiar with QEMU, we developed a tool named [cxl-test-tool ](https://github.com/moking/cxl-test-tool)to automate all the steps involved in the process. In the blog, we will use CXL dynamic capacity device (DCD) test as an example to explain how to use the tool to do the test.

## CXL Dynamic Capacity Device
Dynamic Capacity Device, or DCD, is a concept introduced in CXL specification 3.0. DCD is a memory device that implements the DCD command set. It allows memory capacity provided by the device to change dynamically without reprogramming the HDM decoders. When a DCD is presented to a host, it will expose its maximum capacity, and the HDM decoders are programmed to cover the entire DPA range. The DCD command set defined in the CXL specification can be used for the host to retrieve the actual memory ranges (presented as dynamic capacity extents) that have been allocated and accessible to the host. A dynamic capacity extent is a continuous range of memory blocks on the device. For DCD, the host can only access an address range in the device when the range (represented as DC extents) has been offered and accepted by the host. A dynamic capacity extent can be returned to the device either because the host does not need it any more or the management component (like a Fabric manager) asks to reclaim it. Once the extent is reclaimed from the host, the host cannot access it anymore. CXL DCD provides a flexible way to hot add or remove capacity to/from the host.

With QEMU setup, to support DCD test, we need both QEMU and kernel side support. The latest code can be found here:

1. QEMU DCD branch (v6): https://github.com/moking/qemu/tree/dcd-v6
1. Kernel DCD branch: https://github.com/weiny2/linux-kernel/tree/dcd-2024-03-24

Below, we will explain how to use the cxl-test-tool to setup DCD test.

## DCD test with cxl-test-tool on Debian testing
### Download cxl-test-tool
<pre>
git clone https://github.com/moking/cxl-test-tool.git
</pre>

The tool is mainly bash and python scripts, so no compilation is required before using. The main command is provided in cxl-test.sh. Below, we use "cxl-tool" to represent "bash $dir_where_cxl_test_tool_is_downloaded/cxl-tool.sh".

### Create a configuration file
cxl-tool relies on a configuration file to define where to find the source code for kernel/qemu/ndctl setup or tools needed.

when you run cxl-tool for the first time, it will direct use to create a configuration file:
<pre>
$ bash cxl-tool.sh
Warning: default ./.vars.config not found!
Error: both default and optional vars file not found, try
        1) create ./.vars.config from run_vars.example, or
        2) pass optional vars file with -F/vars-file option
</pre>

The simplest way to define a configuration file is to copy from an existing one and make the changes needed. We can start with copying the example configuration file under the repo directory and rename it as **.vars.config**.
<pre>
cp run_vars.example .vars.config
</pre>
An example .vars.config file for DCD test looks like below,
<pre>
fan@sjbm-smc013:~/cxl/cxl-test-tool$ cat .vars.config
#! /bin/bash
QEMU_ROOT=$HOME/cxl/qemu
KERNEL_ROOT=$HOME/cxl/linux-dcd/
run_opts_file=/tmp/run_opts
QEMU_IMG=$HOME/cxl/images/qemu-image.img
dbg_opt="cxl_acpi.dyndbg=+fplm cxl_pci.dyndbg=+fplm cxl_core.dyndbg=+fplm cxl_mem.dyndbg=+fplm cxl_pmem.dyndbg=+fplm cxl_port.dyndbg=+fplm cxl_region.dyndbg=+fplm cxl_test.dyndbg=+fplm cxl_mock.dyndbg=+fplm cxl_mock_mem.dyndbg=+fplm dax.dyndbg=+fplm dax_cxl.dyndbg=+fplm device_dax.dyndbg=+fplm"
KERNEL_CMD="root=/dev/sda rw console=ttyS0,115200 ignore_loglevel nokaslr $dbg_opt"
SHARED_CFG=""
net_config="-netdev user,id=network0,hostfwd=tcp::$ssh_port-:22 -device e1000,netdev=network0"
 
#section: needed if need to git pull for setup
 
ndctl_url="https://github.com/pmem/ndctl"
ndctl_branch="main"
kernel_url="https://github.com/weiny2/linux-kernel.git"
kernel_branch="dcd-2024-03-24"
qemu_url="https://github.com/moking/qemu.git"
qemu_branch="dcd-v6"
 
accel_mode="tcg"
cxl_test_tool_dir="$HOME/cxl/cxl-test-tool/"
</pre>

Once we have the configuration file configured, we are ready to go. We can now start to use the tool for setting up the CXL test environment. Basically, we need to have the following actions before we can bring up the VM.

* A QEMU image to act as a rootfs for QEMU VM.
* A customized kernel image we want to run in the VM;
* QEMU emulator.

Next, we will show how to have them ready with cxl-test tool. Note, all cxl-tool command is performed on the host.

### Create QEMU image
<pre>
cxl-tool --create-image --image $QEMU_IMG
</pre>
This command will create a raw qemu image and saved as $QEMU_IMG. A qcow2 format image will also be created under the same directory as the raw image.

### Setup Kernel
<pre>
cxl-tool --setup-kernel
</pre>

The above command will do the following:

1. git clone branch  "kernel_branch" from "kernel_url";
1. configure kernel and generate the .config file; For configuring the kernel, an example kernel configure file (.[config](https://github.com/moking/cxl-test-tool/blob/main/kconfig.example)) has been provided under the tool directory and can be copied to KERNEL_ROOT when prompted. Or it can pop up the "make menuconfig" window for configuration. 
1. build kernel and install kernel modules under /lib/modules.

Once the kernel is setup, if some changes have been mode to the kernel code, or some patches have been applied, you can always compile the kernel and install the update-to-date modules with following command:
<pre>
cxl-tool -BK
</pre>

### Setup Qemu
<pre>
cxl-tool --setup-qemu
</pre>

The above command will try to git clone branch  "qemu_branch" from "qemu_url" , configure, and compile qemu emulator.

If you make some changes to qemu source code or apply some patches to qemu source code and want to compile, just run the following command:
<pre>
cxl-tool -BQ
</pre>
Now it's time to start QEMU VM.

## Start QEMU VM
One complexity of CXL setup with QEMU is to generate the CXL topology string for QEMU command line. Fortunately, we have a tool to do it. The only thing we need to do is providing a xml file to describe the topology. An example XML file for DCD topology looks like the following:
```xml
<cxl>
    <host_bridge>
            <!--pmem/vmem/mixed/mixed-dcd/dcd-->
    <rp size="1024M">dcd</rp>
    </host_bridge>
    <!--fmw definition must after all host bridge-->
    <!--one fmw includes all cxl HB-->
    <fmw size="4G" ig="8K"> </fmw>
</cxl>
```

we store the file as .cxl-topology.xml by default.

Command to start the VM with kvm enabled and using CXL topology defined in .cxl-topology.xml:

* cxl-tool --run -A kvm --create-topo.

Now, we can login to the VM and play with it:

* cxl-tool --login

for poweroff the VM, we can use

* cxl-tool --poweroff
or
* cxl-tool --shutdown

From the host, for the command we want to run in the VM, we can run it as 
* cxl-tool --cmd "$cmd"

### Install NDCTL tool in QEMU VM

ndctl provides tools to manage and show CXL memory devices.  To install it on the VM:

* cxl-tool --install-ndctl

### Exercise with DCD device

* bash test-workflows/dcd-test.sh

The command above will perform the following operations:

1. Loading CXL modules (or cxl-tool --load-drv)
1. create DC regions for the device ( or cxl-tool --create-dcR)
1. add/release/dispaly DC extents interactively.

### Convert DCD memory to system RAM

To use the DCD device, we can convert it to system ram as below. Note: following two steps are run in VM.

1. **create dax device**: daxctl create-device region0

1. **convert the dax device to system ram**:  daxctl reconfigure-device dax0.1

Now, we can use numa_alloc to allocate memory from CXL DCD node.

## References:
* https://github.com/moking/cxl-test-tool/tree/main
* [Basic: CXL Test with CXL emulation in QEMU](https://confluence.samsungds.net/display/GOP/Basic%3A+CXL+Test+with+CXL+emulation+in+QEMU): https://github.com/moking/moking.github.io/wiki/Basic:-CXL-Test-with-CXL-emulation-in-QEMU
