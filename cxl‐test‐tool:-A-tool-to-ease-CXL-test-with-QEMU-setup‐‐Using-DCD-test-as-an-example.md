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
