# 2026-summer-school-oai-handson
Collection of material for the 2026 summer school OAI hands on tutorial

## Prerequisites

For this tutorial you have the possibility to use Eurecom Jupyterhub cluster, which is part of the SLICES Research Infrastructure ([SLICES-RI](https://www.slices-ri.eu/)). This gives you access to some state of the art GPU accelerated compute infrastructure. It can be accessed from [here](https://jupyterhub.slices.cs.eurecom.fr/).

The jupyterhub is available all academic researchers and students in Europe. You can use your institution’s SSO to login and create a Slices account [here](https://portal.slices-ri.eu/signup). If you are an industrial researcher - or when your institution doesn’t participate in EduGAIN - you can create a local account by filling in the form. At the step "Create or Join Project", please select "eurecom-jupyterhub". More information [here](https://doc.slices-ri.eu/SupportingServices/getanaccount.html).

Once your SLICES account is created, you can sign in the jupyterhub by selecting "Sign in with Keycloak" and then slicesri. Please double check that this is working and let me know if not. 

Some documentation of the jupyterhub cluster is [here](https://jupyterhub.eurecom.io/). 

If you prefer to use your own computer (laptop or server you have access to) you can do that as well. In this case just double check that your computer fulfills the [system requirements](https://github.com/duranta-project/openairinterface5g/blob/develop/doc/system_requirements.md). 

## General Resources

There is a lot of training material, tutorials and documentation available. A good starting point are the dedicated training [repository](https://gitlab.eurecom.fr/oai/trainings/oai-workshops) containing

1. [Core Network Hands-on Tutorial](https://gitlab.eurecom.fr/oai/trainings/oai-workshops/-/blob/main/cn/README.md)
2. [RAN Hands-on Tutorial](https://gitlab.eurecom.fr/oai/trainings/oai-workshops/-/blob/main/ran/README.md)
3. [OAM Hands-on Tutorial](https://gitlab.eurecom.fr/oai/trainings/oai-workshops/-/blob/main/oam/README.md)

## Summer school tutorial (own deployment)
In this summer school we are going to follow the tutorial [UE positioning in a Digital Twin using Ray-Tracing Channel Emulator with OAI 5G Stack](https://github.com/duranta-project/openairinterface5g/blob/develop/doc/UE_Positioning_in_DigitalTwin_Tutorial.md). 

The tutorial explains the whole end-to-end setup. If you are running the tutorial on the EURECOM jupyterhub cluster you need to make some modifications.

## Summer school tutorial (jupyterhub deployment)

First of all log into the Eurecom jupyterhub. 

Click on "Start My Server".

Select "OAI GPU Dev" from the section  "GPU Small (1g.18gb)" and click on "Start" (all the way at the bottom). 

### Compiling

There is no need to run `./build_oai -I` on jupyterhub - all the dependencies are already installed.

Compiling the code in your home directory might be slow, since your storage is a persitant S3 storage on the SLICES infrastructure. You should checkout and compile your code on `/tmp` instead. However, this storage is ephermal and will be erased when you stop your server. 

Also, you should use `cmake` and `ninja` to build code instead of the `./build_oai` script for more fine grain control.

On jupyterhub you may add `-DENABLE_CHANNEL_SIM_CUDA=ON` to the build options to accelerate the channel simulation using GPUs. You also have to set some CUDA compile options. 

In summary

```bash
cd /tmp
git clone https://github.com/duranta-project/openairinterface5g.git
cd openairinterface5g
mkdir build
cd build
cmake .. -GNinja -DOAI_VRTSIM_TAPS_CLIENT=ON -DENABLE_CHANNEL_SIM_CUDA=ON  -DCMAKE_CUDA_ARCHITECTURES=native  -DCMAKE_CUDA_COMPILER=/usr/local/cuda/bin/nvcc
ninja -j8
```

Afterwards you can copy the executables (without objec files) back to your home folder so that they will be there even if you restart your server. You might want to also checkout another copy of the repository to easier keep track of the config files (see next step).

```bash
cd
git clone https://github.com/duranta-project/openairinterface5g.git
cd openairinterface5g
mkdir build
cd build
cp /tmp/openairinterface5g/build/* .
```

### Configuration

When running on the Eurecom jupyterhub, we do not need to deploy the core network as we will be using the core network already deployed on the Eurecom openshift cluster. So you can skip parts 5.3 and 6.1 of the tutorial. 

For PLMN `00101` the AMF IP address of the core network is `172.21.6.13`. 

Since we are all using the same core network, it would be good to use different `gNB_name` and `nr_cellid`. Please coordinate this with others in the group.

Also you will need to figure out the IP address of your own container, which will be different from others. To do so type

```bash
ip a show dev oai0
```

Put all this information in the config file. Here is an example diff based on `targets/PROJECTS/GENERIC-NR-5GC/CONF/gnb.sa.band78.fr1.106PRB.positioning.conf`. 

```diff
diff --git a/targets/PROJECTS/GENERIC-NR-5GC/CONF/gnb.sa.band78.fr1.106PRB.positioning.conf b/targets/PROJECTS/GENERIC-NR-5GC/CONF/gnb.sa.band78.fr1.106PRB.positioning.conf
index b7cbcddd7d..807a7d13ba 100644
--- a/targets/PROJECTS/GENERIC-NR-5GC/CONF/gnb.sa.band78.fr1.106PRB.positioning.conf
+++ b/targets/PROJECTS/GENERIC-NR-5GC/CONF/gnb.sa.band78.fr1.106PRB.positioning.conf
@@ -1,4 +1,4 @@
-Active_gNBs = ( "gNB-OAI-DT");
+Active_gNBs = ( "gNB-OAI-name");
 # Asn1_verbosity, choice in: none, info, annoying
 Asn1_verbosity = "none";
 gNBs =
@@ -6,11 +6,11 @@ gNBs =
  {
     ////////// Identification parameters:
     gNB_ID    =  0xe00;
-    gNB_name  =  "gNB-OAI-DT";
+    gNB_name  =  "gNB-OAI-name";
     // Tracking area code, 0x0000 and 0xfffe are reserved values
     tracking_area_code  =  1;
     plmn_list = ({ mcc = 001; mnc = 01; mnc_length = 2; snssaiList = ({ sst = 1; }) });
-    nr_cellid = 0xe0001;
+    nr_cellid = 0xe0002;
     ////////// Physical parameters:
     pdsch_AntennaPorts_XP = 2;
     pdsch_AntennaPorts_N1 = 2;
@@ -137,12 +137,12 @@ gNBs =
         SCTP_OUTSTREAMS = 2;
     };
     ////////// AMF parameters:
-    #amf_ip_address = ({ ipv4 = "172.21.6.4"; });
-    amf_ip_address = ({ ipv4 = "192.168.70.132"; });
+    amf_ip_address = ({ ipv4 = "172.21.6.13"; });
+    #amf_ip_address = ({ ipv4 = "192.168.70.132"; });
     NETWORK_INTERFACES :
     {
-        GNB_IPV4_ADDRESS_FOR_NG_AMF              = "192.168.70.129/24";
-        GNB_IPV4_ADDRESS_FOR_NGU                 = "192.168.70.129/24";
+        GNB_IPV4_ADDRESS_FOR_NG_AMF              = "172.21.21.50/24";
+        GNB_IPV4_ADDRESS_FOR_NGU                 = "172.21.21.50//24";
         GNB_PORT_FOR_S1U                         = 2152; # Spec 2152
     };
   }
```

Since we are all using the same core network, it is also necessary that every user uses a different IMSI for the UE. For our lab we have assigned the IMSI range `001010000000102` - `001010000000200`. Coordinate with others so that we don't use the same. 

Edit the file `~/openairinterface5g/targets/PROJECTS/GENERIC-NR-5GC/CONF/ue.conf` with the following info.

```file
uicc0 = {
imsi = "001010000000102";
key = "fec86ba6eb707ed08905757b1bb44b8f";
opc= "C42449363BBAD02B66D16BC975D77CC1";
pdu_sessions = ({ dnn = "internet"; nssai_sst = 1; type="ipv4"});
}
```

## Running positioning tutorial 

You can now run the gNB, the UE, and the channel emulator as described in the [tutorial](https://github.com/duranta-project/openairinterface5g/blob/develop/doc/UE_Positioning_in_DigitalTwin_Tutorial.md). 

### with vrtsim and Eurecom digital twin

*gNB*

```
cd ~/openairinterface5g/build

sudo ./nr-softmodem \
  -O ../targets/PROJECTS/GENERIC-NR-5GC/CONF/gnb.sa.band78.fr1.106PRB.positioning.conf \
  --gNBs.[0].min_rxtxtime 6 \
  --device.name vrtsim \
  --vrtsim.role server \
  --vrtsim.taps-socket ipc:///tmp/ru_socket_0 \
  --vrtsim.timescale 0.5
```

Note that I changed the `--vrtsim.timescale` parameter to `0.5` due to the GPU acceleration. 

*UE*

```
cd ~/openairinterface5g/build

sudo ./nr-uesoftmodem \
  -C 3619200000 \
  -r 106 \
  --band 78 \
  --numerology 1 \
  --ssb 516 \
  --device.name vrtsim \
  --vrtsim.taps-socket ipc:///tmp/ue_socket_0 \
  -O ../targets/PROJECTS/GENERIC-NR-5GC/CONF/ue.conf 
```

*Channel Emulator*

```
git clone https://gitlab.eurecom.fr/oai/raytracing-channel-emulator.git
cd raytracing-channel-emulator
git checkout origin/eurecom_simulation_godot_integration
```

```
python3 -m venv ~/myvenv
source ~/myvenv/bin/activate
cd ~/raytracing-channel-emulator/server
pip install -r requirements.txt
flatc --python api/Phy/taps.fbs
```

```
source ~/myvenv/bin/activate
cd ~/raytracing-channel-emulator/server
python main.py scenes/EURECOM/example_config.yaml
```

### Running (with rfsim)
You may also run the whole system with rfsim. In that case however, the positioning estimation is meaningless since there is no correspondance of the channel model with the real world. 

*gNB*

```
cd ~/openairinterface5g/build

sudo ./nr-softmodem \
  -O ../targets/PROJECTS/GENERIC-NR-5GC/CONF/gnb.sa.band78.fr1.106PRB.positioning.conf \
  --gNBs.[0].min_rxtxtime 6 \
  --rfsim 
```

*UE*

```
cd ~/openairinterface5g/build

sudo ./nr-uesoftmodem \
  -C 3619200000 \
  -r 106 \
  --band 78 \
  --numerology 1 \
  --ssb 516 \
  --rfsim \
  -O ../targets/PROJECTS/GENERIC-NR-5GC/CONF/ue.conf 
```

### Positioning request

Last but not least to start the positioning request you will need to use the IP address of the LMF running on the openshift cluster instead of the local one. Also you will need to adapt the IMSI in the `InputData.json` to match the one you configured the UE with. 

```
cd ~/openairinterface5g/doc/tutorial_resources/positioning
curl --http2-prior-knowledge \
  -H "Content-Type: application/json" \
  -d "@InputData.json" \
  -X POST http://172.21.4.117:30091/nlmf-loc/v1/determine-location
```

## Running the NTN tutorial

You will need to edit the corresponding config files in the same way as described above. For the UE config file you additionally need to add 

```
position0 = {
    x = 0.0;
    y = 0.0;
    z = 6377900.0;
}

@include "channelmod_rfsimu_LEO_satellite.conf"
```

### NTN GEO Tutorial

sudo ./nr-softmodem -O ../ci-scripts/conf_files/gnb.sa.band254.u0.25prb.rfsim.ntn.conf --rfsim

sudo ./nr-uesoftmodem -O ../targets/PROJECTS/GENERIC-NR-5GC/CONF/ue.conf  --band 254 -C 2488400000 --CO -873500000 -r 25 --numerology 0 --ssb 60 --rfsim --rfsimulator.[0].prop_delay 238.74

### NTN LEO Tutorial

sudo ./nr-softmodem -O ../ci-scripts/conf_files/gnb.sa.band254.u0.25prb.rfsim.ntn-leo.conf --rfsim

sudo ./nr-uesoftmodem -O ../targets/PROJECTS/GENERIC-NR-5GC/CONF/ue.conf  --band 254 -C 2488400000 --CO -873500000 -r 25 --numerology 0 --ssb 60 --rfsim --rfsimulator.[0].prop_delay 20 --rfsimulator.[0].options chanmod --time-sync-I 0.1 --ntn-initial-time-drift -46 --initial-fo 57340 --cont-fo-comp 2

In both case you should be able to do a simple ping test to the traffic server running in our cluster. 

```
ping 172.21.6.15 -I oaitun_ue1
```

You might observe shorter round trip times than expexted. This is due to the non-real-time behavior of rfsim. You can slow it down by applying this [patch](ntn_rfsim.patch)

```
cd openairinterface5g
patch -p1 < rfsim-ntn.patch
cd build
ninja rfsimulator
```