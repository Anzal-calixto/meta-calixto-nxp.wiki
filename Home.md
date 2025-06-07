
# Setting up Eclipse 2025

This Guide assumes that you have already built the BSP.

> ⚠️ Make sure the BSP is built as described in the respective meta-layer repository wiki page.
>
> * [meta-calixto-nxp](https://github.com/eaglelinuxplatform/meta-calixto-nxp)
> * [meta-calixto-rz](https://github.com/eaglelinuxplatform/meta-calixto-rz)
> * [meta-calixto-ti](https://github.com/eaglelinuxplatform/meta-calixto-ti)

## 1.Generation of SDK

1.1. Adding IDE support to BSP

```bash
bitbake meta-ide-support
```

1.2. Generate the SDK.

```bash
bitbake <IMAGE> -c populate_sdk
```
> This Yocto image is a custom Linux root filesystem tailored for embedded development on SOM's.`eg:- core-image-minimal`

1.3. The `populate_sdk` command creates a `.sh` which you can find in the `build_dir/tmp/deploy/sdk` location.

> `fsl-imx-xwayland-glibc-x86_64-calixto-image-full-armv8a-imx-93-calixto-versa-toolchain-6.6-nanbield.host.manifest`

> `fsl-imx-xwayland-glibc-x86_64-calixto-image-full-armv8a-imx-93-calixto-versa-toolchain-6.6-nanbield-host.spdx.tar.zst`

> `fsl-imx-xwayland-glibc-x86_64-calixto-image-full-armv8a-imx-93-calixto-versa-toolchain-6.6-nanbield.sh`

> `fsl-imx-xwayland-glibc-x86_64-calixto-image-full-armv8a-imx-93-calixto-versa-toolchain-6.6-nanbield.target.manifest`

> `fsl-imx-xwayland-glibc-x86_64-calixto-image-full-armv8a-imx-93-calixto-versa-toolchain-6.6-nanbield-target.spdx.tar.zst`

> `fsl-imx-xwayland-glibc-x86_64-calixto-image-full-armv8a-imx-93-calixto-versa-toolchain-6.6-nanbield.testdata.json`


## 2. SDK Installation on Host Machine
> [!NOTE] 
Assuming you are trying to install on a different development machine.

2.1. Archive the SDK directory on the machine that yocto is built to transfer it to a different machine

```
cd build_dir/tmp/deploy/sdk
```
```
tar -cvf sdk.tar ./*
```
2.2. Transfer the `sdk.tar` to your development machine and extract it.

```
# on your development machine
mkdir sdk_dir && cd sdk_dir

```
```
tar -xvf sdk.tar .
```

2.3. Run the script.

```bash
./<sdk_installation_script>.sh
```

> if you are trying to install the sdk on the same machine you can directly execute the `.sh` script from the directory `/build/tmp/deploy/sdk` and continue by following further steps

2.4 After the script starts it will ask for a directory to install the SDK to. Hit enter for the default location.

---

## 3. Install Eclipse on Host machine



### Steps:

3.1. Download and install the Eclipse Installer 2025-03:  
   [https://wiki.eclipse.org/Eclipse_Installer_2025-03](https://www.eclipse.org/downloads/packages/release/2025-03/r)

3.2. Create a directory to extract the files

   ```bash
   mkdir eclipse_directory
   ```

3.3 Unpack the Eclipse Installer:
   ```bash
   tar -xvzf eclipse-inst-jre-linux64.tar.gz -C /eclipse_directory
   ```

4. Run the installer:
   ```bash
   ./eclipse-inst
   ```

5. Choose **Eclipse IDE for C/C++ Developers** and click **Install**.


<br><img src="https://github.com/user-attachments/assets/73844cb3-5714-4dde-99cf-57473d858d73" width="600"/><br>


6.Change the **Installation Folder** to a desired location if needed and then and click **Install**.

<br><img src="https://github.com/user-attachments/assets/471571ce-a9e4-4929-840b-e8af8bfbb39d" width="600"/><br>


7. **Accept** the user agreement


<br><img src="https://github.com/user-attachments/assets/88edca7b-bca9-460d-84b6-30035e702376" width="600"/><br>

> ⚠️ DO NOT launch Eclipse yet. Proceed to the **next** section.

---

## 3. Configure Eclipse for the Yocto setup

1. Source the SDK environment:
   ```bash
   source /opt/<DISTRO>/<SDK_VERSION>/<TOOLCHAIN>
   ```
`Eg- source /opt/poky/3.1.17/environment-setup-aarch64-poky-linux`

2. Launch Eclipse in the same terminal:
   ```bash
   ./eclipse/cpp-25-23/eclipse/eclipse
   ```

3. Go to `Help -> Install New Software`.


<br><img src="https://github.com/user-attachments/assets/36b23ac9-1358-4f6e-ae74-bb9ebfbf9922" width="600"/><br>


4. Add a new repository:


<br><img src="https://github.com/user-attachments/assets/84f075cb-af38-4fb4-a4e5-692936769b35" width="600"/><br>


5. The "Install" window will pop up and you want to click on ADD

<br><img src="https://github.com/user-attachments/assets/9b931e16-c5a9-4bfb-9994-e4c297e9cd45" width="600"/><br>

   - **Name**: yocto_plugin
   - **Location**: http://downloads.yoctoproject.org/releases/eclipse-plugin/2.6.1/oxygen/


<br><img src="https://github.com/user-attachments/assets/59c29127-0b77-4fb6-a6f2-3a499fa4344d" width="600"/><br>


5. Select and install all plugins. Restart Eclipse.


<br><img src="https://github.com/user-attachments/assets/c7916a88-1edc-4729-824f-ecc570832914" width="600"/><br>


---

## 4. Configure Yocto SDK in Eclipse

1. Go to `Window -> Preferences -> Yocto Project SDK`.
    Select the Yocto Project SDK option on the left.

    Under "Cross Compiler Options" select the radial button for "Standalone pre-built toolchain".

    Set the "Toolchain Root Location" to the SDK you just installed: `/opt/<DISTRO>/<VERSION>/`

    The "Target Architecture" field should automatically filled

    Set the "Sysroots Location": `/opt/<DISTRO>/<VERSION>/sysroots`

    Click "Apply and Close" to save settings.


<br><img src="https://github.com/user-attachments/assets/e8ebbe43-4be4-4953-bd9a-d268eb49366b" width="600"/><br>


<br><img src="https://github.com/user-attachments/assets/98b2434e-56c6-4bdb-b471-3b603f44a004" width="600"/><br>



2. Select **Standalone pre-built toolchain**.

3. Set:
   - **User Toolchain Root Location**
   - **User Sysroots Location**

4. Click **Apply and Close**.

---

## 5. Create Sample Project

1. Go to `File → New → Project → C/C++ Project`.


<br><img src="https://github.com/user-attachments/assets/f2eb0b8d-b189-4bb5-8ad1-3fd3334df550" width="600"/><br>


2. select the build system as C Managed Build

<br><img src="https://github.com/user-attachments/assets/e26b1a90-15e9-430d-97ae-ad75313f0e53" width="600"/><br>


2. Name it `test1`.

3. Select:
   - **Project type**: Hello World ANSI C Project
   - **Toolchains**: Linux GCC

4. Click **Finish**.


<br><img src="https://github.com/user-attachments/assets/3ef87d01-d953-49de-b30b-610bcde22ee6" width="600"/><br>


5. Setup the Project details


<br><img src="https://github.com/user-attachments/assets/0313a33b-6bfa-4119-a601-4275c1ccdadf" width="600"/><br>


---

## 6. Configure Project for the target

1. Right-click the project → `Properties`.


<br><img src="https://github.com/user-attachments/assets/c647a189-ab48-4465-842a-e27a7c1f9f7d" width="600"/><br>


2. Under `C/C++ Build → Settings`:
   - **GCC C Compiler → Command**: `${CC}`


<br><img src="https://github.com/user-attachments/assets/8f9b1af2-30c8-4e7a-a9ae-bfa9c1b3b4fc" width="600"/><br>


   - **GCC C Linker → Command**: `${CC}`
   - **Command line pattern**:
     ```
     ${COMMAND} ${LDFLAGS} ${FLAGS} ${OUTPUT_FLAG} ${OUTPUT_PREFIX}${OUTPUT} ${INPUTS}
     ```

<br><img src="https://github.com/user-attachments/assets/400ead0e-9665-497c-8587-248ebd577c69" width="600"/><br>


   - **GCC Assembler → Command**: `${AS}`

<br><img src="https://github.com/user-attachments/assets/3ac0328f-1b9e-48ff-b4ec-18e805905d12" width="600"/><br>

## 7. Push the compiled binary to target

 7.1 Go to `Build Steps → Post-build steps → Command`:


<br><img src="https://github.com/user-attachments/assets/d7c462ea-b8e4-4f9b-a6bd-8fdf65ab9927" width="600"/><br>


 7.2. Make sure to change the ip address of the command to match the address of the target hardware.
   ```bash
   scp ./test root@192.168.xx.xx:/home/root/. ;ssh root@192.168.xx.xx /home/root/test
   ```

 7.3 Click **Apply and Close**.

---

## 8. Build/Compile the project

<br><img src="https://github.com/user-attachments/assets/da395cfb-a9ed-422b-8f23-ca843b337bf3" width="600"/><br>

> 1. click the hammer to build the project
> 2. If build is completed succesfully such an output will appear

## 9. Example Output

```bash
09:40:47 **** Build of configuration Debug for project test1 ****
make all 
Building file: ../src/test1.c
Invoking: GCC C Compiler
arm-poky-linux-gnueabi-gcc  -march=armv7ve -mfpu=neon  -mfloat-abi=hard -mcpu=cortex-a7 --sysroot=/opt/fsl-imx-x11/4.9.11-1.0.0/sysroots/cortexa7hf-neon-poky-linux-gnueabi -O0 -g3 -Wall -c -fmessage-length=0 -MMD -MP -MF"src/test1.d" -MT"src/test1.o" -o "src/test1.o" "../src/test1.c"
Finished building: ../src/test1.c

Building target: test1
Invoking: GCC C Linker
arm-poky-linux-gnueabi-gcc  -march=armv7ve -mfpu=neon  -mfloat-abi=hard -mcpu=cortex-a7 --sysroot=/opt/fsl-imx-x11/4.9.11-1.0.0/sysroots/cortexa7hf-neon-poky-linux-gnueabi -Wl,-O1 -Wl,--hash-style=gnu -Wl,--as-needed  -o "test1"  ./src/test1.o   
Finished building target: test1

make --no-print-directory post-build
scp ./test1 root@192.168.1.11:/home/root/. ;ssh root@192.168.1.11 /home/root/test1
!!!Hello World!!!

09:40:48 Build Finished. 0 errors, 0 warnings. (took 1s.104ms)
```
