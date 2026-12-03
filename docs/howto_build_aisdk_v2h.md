---
layout: default
title: How to build RZ/V2H AI SDK Source Code
---
<div class="container" id="top">
    <div class="row">
        <div class="top col-12">
          How to build RZ/V2H AI SDK Source Code
        </div>
    </div>
</div>
<br>
<br>
<h5>This page explains how to build Linux with <b>RZ/V2H AI SDK Source Code.</b></h5>

<h5>Supported version: <b>RZ/V2H AI SDK v8.00</b></h5>

<h3 id="intro" >Introduction</h3>
<div class="container">
  <div class="row">
    <div class="col-12">
      AI SDK is a quick and easy AI Application development environment.<br>
      It is specifically made for RZ/V2H Evaluation Board Kit with fixed Linux components.<br>
      (For more information, please refer to <a href="{{ site.url }}{{ site.baseurl }}{% link getting_started.md %}" target="_blank" rel="noopener noreferrer">Getting Started</a> and <a href="{{ site.url }}{{ site.baseurl }}{% link ai-sdk.md %}" target="_blank" rel="noopener noreferrer">AI SDK</a>.)<br>
      <br>
      To modify Linux component, you need to build AI SDK from source code.<br>
      AI SDK Source Code can generate the same Linux environment as AI SDK.<br>
      <br>
    </div>
  </div>
</div>
<div class="col-12  col-md-6 text-center">
  <a href="img/aisdk_sc_v2h.svg" data-lightbox="group"><img src="img/aisdk_sc_v2h.svg" alt="AI Application and AI SDK software"></a><br>
</div>
<div class="container">
  <div class="row">
    <div class="col-12">
      <br>
      This page explains how to build AI SDK Source Code.<br>
      After you have completed this page, you would be able to change the source code and customize Linux environment (i.e., memory map, additional OSS etc...).<br>
      To customize the Linux environment, please refer to <a href="https://www.renesas.com/document/swo/rzg2l-rzv2l-rzv2n-rzv2h-rzg3e-rzg3s-and-rzfive-bsp-manual-set-rtk0ef0045z9006azj-v405">RZ/V2H BSP Manual Set</a>.<br>
      When building a customer system, stability issues may arise depending on the combination of AI models and system configuration (e.g., noise on HDMI output).<br>
      If such issues occur, please refer to the <a href="https://github.com/renesas-rz/rzv_drp-ai_tvm/blob/main/how-to/tips/system_stabilization_method/README.md" target="_blank" rel="noopener noreferrer">System Stabilization Guide</a>.<br>
      <br>
      <div class="note">
        <span class="note-title">Requirement</span>
        <ol>
          <li>Users have launched RZ/V2H Evaluation Board Kit according to <a href="{{ site.url }}{{ site.baseurl }}{% link getting_started.md %}" target="_blank" rel="noopener noreferrer">Getting Started</a>, which means they can run <a href="{{ site.url }}{{ site.baseurl }}{% link applications.md %}" target="_blank" rel="noopener noreferrer">AI Application</a> on the board.<br>
          </li>
          <li>To build Yocto Linux, the below equipment should be prepared.<br>
            <table class="gstable">
              <tr>
                <th>Equipment</th>
                <th colspan="2">Details</th>
              </tr>
              <tr>
                <td rowspan="2">Linux PC</td>
                <td colspan="2">Approximately <b>200GB free space</b> is necessary.</td>
              </tr>
              <tr>
                <td>OS</td>
                <td><b>Ubuntu 22.04 LTS</b><br>
                    64bit OS must be used.</td>      
              </tr>
            </table>
          </li>
          <li>The patch file for e-CAM22_CURZH camera driver (MIPI) is <b>not included</b> in RZ/V2H AI SDK Source Code.<br>
            To obtain the patch file, please contact <a href="https://www.e-consystems.com/renesas/sony-starvis-imx462-ultra-low-light-camera-for-renesas-rz-v2h.asp" target="_blank" rel="noopener noreferrer"><i>e-con Systems</i></a>.
          </li>
        </ol>
      </div>
      <div class="note">
        <span class="note-title">Note</span>
        Instructions for the packages listed below are not included in this page.<br>
        To add them to AI SDK, please refer to each document provided in the following URL.
        <ul>
          <li>
            <a href="https://www.renesas.com/us/software-tool/rzv2h-ros2-package" target="_blank" rel="noopener noreferrer">RZ/V2H ROS2 Package</a>
          </li>
          <li>
            <a href="https://www.renesas.com/software-tool/rzv-group-multi-os-package" target="_blank" rel="noopener noreferrer">RZ/V Multi-OS Package</a>
          </li>
          <li>
            <a href="https://www.renesas.com/software-tool/rz-mpu-security-package" target="_blank" rel="noopener noreferrer">RZ MPU Security Package</a>
          </li>
          <li>
            <a href="https://www.renesas.com/software-tool/rzv2h-isp-support-package" target="_blank" rel="noopener noreferrer">RZ/V2H ISP Support Package</a>
          </li>
        </ul>
      </div>
      <br>
      Now you are ready to build your Linux development environment.<br>
      <h5><b><i>Let's get started!!</i></b></h5><br>
    </div>
  </div>
</div>
<br>

<h3 id="step1" >Step 1: Obtain RZ/V2H AI SDK Source Code</h3>
<div class="container">
  <div class="row">
    <div class="col-12">
      Download the RZ/V2H AI SDK Source Code from the link below.<br><br>
      <a class="btn btn-primary download-button" href="https://www.renesas.com/document/sws/rzv2h-ai-sdk-v800-source-code" role="button" target="_blank" rel="noopener noreferrer">Download Link</a>
      <br><br>
 	    AI SDK Source Code (<b><code>RTK0EF0180F*_linux-src.zip</code></b>) contains following files:<br>
      <table class="mytable">
        <tr>
          <th>File name</th>
          <th>Description</th>
        </tr>
        <tr>
          <td>README.txt</td>
          <td>README file.</td>
        </tr>
        <tr>
          <td>rzv2h_ai-sdk_yocto_recipe_v*.tar.gz</td>
          <td>Yocto recipe.<br>
          Yocto recipes are text files that contains necessary information to build Yocto Linux.</td>
        </tr>
        <tr>
          <td>oss_pkg_rzv_v*.7z</td>
          <td>OSS package.<br>
            OSS package is a set of Open Source Software source code used when building the Yocto Linux.<br>
            AI SDK Source Code provides this file to reproduce the same Linux environment provided in RZ/V2H AI SDK.
          </td>
        </tr>
      </table>
      <div class="note">
        <span class="note-title">Note</span>
        The patch file for e-CAM22_CURZH camera driver (MIPI) is <b>not included</b> in RZ/V2H AI SDK Source Code.<br>
        If you would like to use e-CAM22_CURZH camera (MIPI), please contact <a href="https://www.e-consystems.com/renesas/sony-starvis-imx462-ultra-low-light-camera-for-renesas-rz-v2h.asp" target="_blank" rel="noopener noreferrer"><i>e-con Systems</i></a> to get the patch file, <code>e-CAM22_CURZ*.patch</code>.
      </div>
    </div>
  </div>
</div>
<br>

<h3 id="step2" >Step 2: Extract RZ/V2H AI SDK Source Code</h3>
<br>
This step explains how to extract RZ/V2H AI SDK Source Code zip file.
<br>
<ol>
  <li>On your Linux PC, check you have already registered the environment variable <b><code>WORK</code></b> with the below command.
{% highlight shell %}
printenv WORK
{% endhighlight %}
    <ul>
      <li>
      If the above command prints followings, proceed next step. <br>
{% highlight plaintext %}
<path to the working directory>/ai_sdk_work
{% endhighlight %}
      If not, please register the working directory path to an environment variable according to <a href="{{ site.url }}{{ site.baseurl }}{% link getting_started.md %}#step4" target="_blank" rel="noopener noreferrer">Step4: Extract RZ/V AI SDK package in Getting Started</a>.
      </li>
    </ul>
  </li>
  <br>
  <li>Make the working directory on your Linux PC.
{% highlight shell %}
mkdir -p ${WORK}/src_setup
{% endhighlight %}
  </li>
  <li>Move to the working directory.
{% highlight shell %}
cd ${WORK}/src_setup
{% endhighlight %}
  </li>
  <li>Extract RZ/V2H AI SDK Sorce Code zip file.
{% highlight shell %}
unzip <Path to the file>/RTK0EF0180F*_linux-src.zip -d ${WORK}/src_setup
{% endhighlight %}
  </li>
  <li>Check the working directory to confirm the package contents.
{% highlight shell %}
ls -1 ${WORK}/src_setup
{% endhighlight %}
    <ul>
      <li>If the above command prints followings, the package is extracted correctly.
{% highlight shell %}
README.txt
oss_pkg_rzv_v*.7z 
rzv2h_ai-sdk_yocto_recipe_v*.tar.gz
{% endhighlight %}
      </li>
    </ul>
  </li>
</ol>
<br>

<h3 id="step3" >Step 3: Build RZ/V2H AI SDK Source Code</h3>
This step explains how to build Linux environment with RZ/V2H AI SDK Source Code
<ol>
  <li id="step3-1"> To install necessary sofware, run the following commands on your Linux PC.
{% highlight shell%}
sudo apt-get update
sudo apt install build-essential chrpath cpio debianutils diffstat file \
gawk gcc git iputils-ping libacl1 liblz4-tool locales python3 python3-git \
python3-jinja2 python3-pexpect python3-pip python3-subunit socat texinfo \
unzip wget xz-utils zstd bmap-tools
{% endhighlight %}
  </li>
  <li id="step3-2">Run the following commands and set the user name and email address before starting the build procedure.<br>
    It is needed to avoid errors when using git command to apply patches.
{% highlight shell%}
git config --global user.email "you@example.com"
git config --global user.name "Your Name"
{% endhighlight %}
  </li>
  <li id="step3-3">Register the working directory path to an environment variable.
{% highlight shell%}
export YOCTO_WORK=${WORK}/src_setup/yocto
mkdir -p ${YOCTO_WORK}
{% endhighlight %}
  </li>
  <li id="step3-4">Extract Yocto recipe package.
{% highlight shell%}
cd ${YOCTO_WORK}
tar zxvf ${WORK}/src_setup/rzv2h_ai-sdk_yocto_recipe_v*.tar.gz
{% endhighlight %}
  </li>
  <li id="step3-5">Run the following procedures to apply the patch file.<br>
    <ol>
  <!-- MEMO:: Uncomment when patch file is necessary. -->
  <!-- 
      <li>Apply patch files to fix link error.<br>
        <ol type="A">
          <li>
            Obtain the patch file from the link below.
            <table class="mytable">
              <tr>
                <th>Patch file link</th>
                <th>Description</th>
              </tr>
              <tr>
                <td>
                  <a href="https://github.com/renesas-rz/rzv_ai_sdk/releases/download/v4.00/PATCH_FILENAME.patch">
                    PATCH_FILENAME.patch
                  </a>
                </td>
                <td>
                  Write description of patch file.<br>
                  e.g., patch file for fixing glibc link error
                </td>
              </tr>
            </table>
          </li>
          <li>
            Copy and apply the patch file.
{% highlight shell%}
cp <Path to the file>/PATCH_FILENAME.patch ${YOCTO_WORK}
cd ${YOCTO_WORK}/meta-renesas
patch -p1 < ${YOCTO_WORK}/PATCH_FILENAME.patch
{% endhighlight %}
          </li>
        </ol>
      </li>
  -->
  <!-- MEMO:: Bus setting patch file is non -support. -->
      <li id="bus_patch">
        <details>
          <summary>
            <b>Optional</b>: Switch from AI-Centric Mode (the default mode for RZ/V2H) to Balanced System Mode.
            &nbsp;&nbsp; 
            <b><i>Click to Open</i></b>
          </summary>
          <div class="border pt-2 px-3">
          If the system does not work properly, such as streaming interruptions, when using RUHMI runtime library in combination with a camera connected via MIPI, USB or Ethernet, apply the bus setting patch to switch the operating mode to Balanced System Mode.<br>
          Balanced System Mode sets the number of bytes per access to minimize the impact on the operation of other units when each RZ/V2H unit accesses DDR memory.<br>
          For more detailed information, including the technical background, refer to the <a href="https://github.com/renesas-rz/rzv_drp-ai_tvm/blob/main/how-to/tips/system_stabilization_method/README.md" target="_blank" rel="noopener noreferrer">System Stabilization Guide</a>.
          <div class="note">
            <span class="note-title">Note</span>
            Switching to Balanced System Mode improves system stability, but may reduce the performance of individual functions such as DRP-AI and Codec.<br>
            Please switch to Balanced System Mode with caution after thorough verification.<br>
          </div>
          <ol type="A">
            <li>
              Obtain the patch file from the link below.
              <table class="mytable">
                <tr>
                  <th>Patch file link</th>
                  <th>Description</th>
                </tr>
                <tr>
                  <td>
                    <a href="https://github.com/renesas-rz/rzv_ai_sdk/releases/download/v8.10/0001-system-setting-for-RZV2H-AI_SDK-v8.00.patch">
                      0001-system-setting-for-RZV2H-AI_SDK-v8.00.patch
                    </a>
                  </td>
                  <td>
                    patch file for switching to Balanced System Mode
                  </td>
                </tr>
              </table>
            </li>
            <li>
              Copy the patch file.
{% highlight shell%}
cp <Path to the file>/0001-system-setting-for-RZV2H-AI_SDK-v8.00.patch ${YOCTO_WORK}
{% endhighlight %}
            </li>
            <li>
              Verify the current operating mode. 
{% highlight shell%}
cd ${YOCTO_WORK}
patch --dry-run -p1 < 0001-system-setting-for-RZV2H-AI_SDK-v8.00.patch
{% endhighlight %}
              <p>
              The current operating mode can be determined from the output of this command.<br>
              succeeded: AI-Centric Mode<br>
              failed: Balanced System Mode<br>
              </p>
            </li>
            <li>
              If the current operating mode is AI-Centric Mode, apply the patch to switch to Balanced System Mode.
{% highlight shell%}
patch -p1 < 0001-system-setting-for-RZV2H-AI_SDK-v8.00.patch
{% endhighlight %}
            </li>
            <div class="note">
            <span class="note-title">Note</span>
              If the current operating mode is Balanced System Mode and you want to switch to AI-Centric Mode, run the following command instead of the command above.
{% highlight shell%}
patch -p1 -R < 0001-system-setting-for-RZV2H-AI_SDK-v8.00.patch
{% endhighlight %}
            </div>
          </ol>
          </div>
        </details>
      </li>
      <li>Get e-CAM22_CURZH camera driver (MIPI) from <i>e-con Systems</i>.<br>
        The e-CAM22_CURZH camera driver (MIPI) used in AI SDK is not included in the RZ/V2H AI SDK Source Code. The required driver needs to be obtained through the following procedure.<br>
        <ol type="A">
          <li>To build the e-CAM22_CURZH camera driver (MIPI) for RZ/V2H Evaluation Board Kit, contact <i>e-con Systems</i> at <a href="https://www.e-consystems.com/renesas/sony-starvis-imx462-ultra-low-light-camera-for-renesas-rz-v2h.asp" target="_blank" rel="noopener noreferrer">this link</a> to obtain the patch file below.
            <table class="mytable">
              <tr>
                <th>File name</th>
                <th>Description</th>
              </tr>
              <tr>
                <td>e-CAM22_CURZ*.patch</td>
                <td>e-CAM22_CURZH camera driver (MIPI) Yocto patch file for RZ/V2H</td>
              </tr>
            </table>
          </li>
          <li>Copy and apply the patch file.
{% highlight shell%}
cp <Path to the file>/e-CAM22_CURZ*.patch ${YOCTO_WORK}
cd ${YOCTO_WORK}
patch -p1 -i e-CAM22_CURZ*.patch
{% endhighlight %}
          </li>
        </ol>
        <div class="note">
          <span class="note-title">Note</span>
          You can also use Arducam Technology's MIPI camera by installing its driver. Please refer to <a href="https://docs.arducam.com/Renesas-Camera/Renesas-RZ-V2H/Quick-Start-Guide/#supported-products" target="_blank" rel="noopener noreferrer">this link</a> for the driver download and instructions. <br>
          For support and inquiries regarding this driver and Arducam Technology's MIPI camera, please contact Arducam Technology.
          <br>
        </div>
      </li>
      <!-- Patch file to fix CRU issue. -->
      <li>Apply patch file to fix CRU issue.<br>
        <ol type="A">
          <li>
            Obtain the patch file from the link below.
            <table class="mytable">
              <tr>
                <th>Patch file link</th>
                <th>Description</th>
              </tr>
              <tr>
                <td>
                  <a href="https://github.com/renesas-rz/rzv_ai_sdk/releases/download/v8.10/0002-add-support-bpp_div-for-RZV2H-AI_SDK-v8.00.patch">
                    0002-add-support-bpp_div-for-RZV2H-AI_SDK-v8.00.patch
                  </a>
                </td>
                <td>
                  patch file for fixing CRU issue
                </td>
              </tr>
            </table>
          </li>
          <li>
            Copy and apply the patch file.
{% highlight shell%}
cp <Path to the file>/0002-add-support-bpp_div-for-RZV2H-AI_SDK-v8.00.patch ${YOCTO_WORK}
cd ${YOCTO_WORK}
patch -p1 < 0002-add-support-bpp_div-for-RZV2H-AI_SDK-v8.00.patch
{% endhighlight %}
          </li>
        </ol>
      </li>
      <!-- Start of Patch file to fix VCLK issue. -->
      <li>Apply patch file to fix VCLK issue.<br>
        <ol type="A">
          <li>
            Obtain the patch file from the link below.
            <table class="mytable">
              <tr>
                <th>Patch file link</th>
                <th>Description</th>
              </tr>
              <tr>
                <td>
                  <a href="https://github.com/renesas-rz/rzv_ai_sdk/releases/download/v8.10/0003-add-support-VCLK-for-RZV2H-AI_SDK-v8.00.patch">
                    0003-add-support-VCLK-for-RZV2H-AI_SDK-v8.00.patch
                  </a>
                </td>
                <td>
                  patch file for fixing VCLK issue
                </td>
              </tr>
            </table>
          </li>
          <li>
            Copy and apply the patch file.
{% highlight shell%}
cp <Path to the file>/0003-add-support-VCLK-for-RZV2H-AI_SDK-v8.00.patch ${YOCTO_WORK}
cd ${YOCTO_WORK}
patch -p1 < 0003-add-support-VCLK-for-RZV2H-AI_SDK-v8.00.patch
{% endhighlight %}
          </li>
        </ol>
      </li>
      <!-- End of Patch file to fix VCLK issue. -->
      <!-- Start of Patch file to fix DRP-AI/DRP Driver issue. -->
      <li>Apply patch files to fix DRP-AI/DRP Driver issue.<br>
        <ol type="A">
          <li>
            Obtain the three patch files from the links below.
            <table class="mytable">
              <tr>
                <th>Patch file link</th>
                <th>Description</th>
              </tr>
              <tr>
                <td>
                  <a href="https://github.com/renesas-rz/rzv_ai_sdk/releases/download/v8.10/0004-fix-drpai-s2idle-for-RZV2HN-AI_SDK-v8.00.patch">
                    0004-fix-drpai-s2idle-for-RZV2HN-AI_SDK-v8.00.patch
                  </a>
                </td>
                <td rowspan="3">
                  patch files for fixing DRP-AI/DRP Driver issue
                </td>
              </tr>
              <tr>
                <td>
                  <a href="https://github.com/renesas-rz/rzv_ai_sdk/releases/download/v8.10/0005-fix-opencva-s2idle-for-RZV2HN-AI_SDK-v8.00.patch">
                    0005-fix-opencva-s2idle-for-RZV2HN-AI_SDK-v8.00.patch
                  </a>
                </td>
              </tr>
              <tr>
                <td>
                  <a href="https://github.com/renesas-rz/rzv_ai_sdk/releases/download/v8.10/0006-fix-codec-s2idle-for-RZV2HN-AI_SDK-v8.00.patch">
                    0006-fix-codec-s2idle-for-RZV2HN-AI_SDK-v8.00.patch
                  </a>
                </td>
              </tr>
            </table>
          </li>
          <li>
            Copy and apply the patch file.
{% highlight shell%}
cp <Path to the file>/0004-fix-drpai-s2idle-for-RZV2HN-AI_SDK-v8.00.patch ${YOCTO_WORK}
cp <Path to the file>/0005-fix-opencva-s2idle-for-RZV2HN-AI_SDK-v8.00.patch ${YOCTO_WORK}
cp <Path to the file>/0006-fix-codec-s2idle-for-RZV2HN-AI_SDK-v8.00.patch ${YOCTO_WORK}
cd ${YOCTO_WORK}
patch -p1 < 0004-fix-drpai-s2idle-for-RZV2HN-AI_SDK-v8.00.patch
patch -p1 < 0005-fix-opencva-s2idle-for-RZV2HN-AI_SDK-v8.00.patch
patch -p1 < 0006-fix-codec-s2idle-for-RZV2HN-AI_SDK-v8.00.patch
{% endhighlight %}
          </li>
        </ol>
      </li>
      <!-- End of Patch file to fix DRP-AI/DRP Driver issue. -->
      <!-- Start of Patch file to fix I2C issue. -->
      <li>Apply patch file to fix I2C issue.<br>
        <ol type="A">
          <li>
            Obtain the patch file from the link below.
            <table class="mytable">
              <tr>
                <th>Patch file link</th>
                <th>Description</th>
              </tr>
              <tr>
                <td>
                  <a href="https://github.com/renesas-rz/rzv_ai_sdk/releases/download/v8.10/0010-add-settings-to-initialize-both-the-SCL-rising-time-tr-and-falling-time-tf-parameters-to-0-ns-for-RZV2H-AI_SDK-v8.00.patch">
                    0010-add-settings-to-initialize-both-the-SCL-rising-time-tr-and-falling-time-tf-parameters-to-0-ns-for-RZV2H-AI_SDK-v8.00.patch
                  </a>
                </td>
                <td>
                  patch file for fixing I2C issue
                </td>
              </tr>
            </table>
          </li>
          <li>
            Copy and apply the patch file.
{% highlight shell%}
cp <Path to the file>/0010-add-settings-to-initialize-both-the-SCL-rising-time-tr-and-falling-time-tf-parameters-to-0-ns-for-RZV2H-AI_SDK-v8.00.patch ${YOCTO_WORK}
cd ${YOCTO_WORK}
patch -p1 < 0010-add-settings-to-initialize-both-the-SCL-rising-time-tr-and-falling-time-tf-parameters-to-0-ns-for-RZV2H-AI_SDK-v8.00.patch
{% endhighlight %}
          </li>
        </ol>
      </li>
      <!-- End of Patch file to fix I2C issue. -->
      <!-- Start of Patch file to fix DCDC issue. -->
      <li>Apply patch file to fix DCDC issue.<br>
        <ol type="A">
          <li>
            Obtain the patch file from the link below.
            <table class="mytable">
              <tr>
                <th>Patch file link</th>
                <th>Description</th>
              </tr>
              <tr>
                <td>
                  <a href="https://github.com/renesas-rz/rzv_ai_sdk/releases/download/v8.10/0011-remove-unused-PMIC-I2C-initialization-and-fix-Ethern-for-RZV2H-AI_SDK-v8.00.patch">
                    0011-remove-unused-PMIC-I2C-initialization-and-fix-Ethern-for-RZV2H-AI_SDK-v8.00.patch
                  </a>
                </td>
                <td>
                  patch file for fixing DCDC issue
                </td>
              </tr>
            </table>
          </li>
          <li>
            Copy and apply the patch file.
{% highlight shell%}
cp <Path to the file>/0011-remove-unused-PMIC-I2C-initialization-and-fix-Ethern-for-RZV2H-AI_SDK-v8.00.patch ${YOCTO_WORK}
cd ${YOCTO_WORK}
patch -p1 < 0011-remove-unused-PMIC-I2C-initialization-and-fix-Ethern-for-RZV2H-AI_SDK-v8.00.patch
{% endhighlight %}
          </li>
        </ol>
      </li>
      <!-- End of Patch file to fix DCDC issue. -->
    </ol>
  </li>
  <li id="step3-6">Check the working directory to confirm Yocto recipes content.
{% highlight shell%}
ls -1 ${YOCTO_WORK}
{% endhighlight %}
    <ul>
      <li>If the above command prints followings, Yocto recipes are extracted correctly.
<!-- MEMO:: Add the patch file if necessary. -->
{% highlight shell%}
0001-system-setting-for-RZV2H-AI_SDK-v8.00.patch    # Optional
0002-add-support-bpp_div-for-RZV2H-AI_SDK-v8.00.patch
0003-add-support-VCLK-for-RZV2H-AI_SDK-v8.00.patch
0004-fix-drpai-s2idle-for-RZV2HN-AI_SDK-v8.00.patch
0005-fix-opencva-s2idle-for-RZV2HN-AI_SDK-v8.00.patch
0006-fix-codec-s2idle-for-RZV2HN-AI_SDK-v8.00.patch
0010-add-settings-to-initialize-both-the-SCL-rising-time-tr-and-falling-time-tf-parameters-to-0-ns-for-RZV2H-AI_SDK-v8.00.patch
0011-remove-unused-PMIC-I2C-initialization-and-fix-Ethern-for-RZV2H-AI_SDK-v8.00.patch
e-CAM22_CURZ*.patch
meta-arm
meta-econsys
meta-openembedded
meta-renesas
meta-rz-features
patch
poky
{% endhighlight %}
      </li>
    </ul>
  </li>
  <li id="step3-7">Initialize a build using the <b><code>oe-init-build-env</code></b> script in Poky and set environment variable <b><code>TEMPLATECONF</code></b> to the below path.
{% highlight shell%}
cd ${YOCTO_WORK}
TEMPLATECONF=$PWD/meta-renesas/meta-rz-distro/conf/templates/rz-conf/ source poky/oe-init-build-env build
{% endhighlight %}
  </li>
  <li id="step3-8">Run the following commands to add necessary layers for AI application to <b><code>${YOCTO_WORK}/build/conf/bblayers.conf</code></b> (configration file for layers).
{% highlight shell%}
bitbake-layers add-layer ../meta-rz-features/meta-rz-graphics
bitbake-layers add-layer ../meta-rz-features/meta-rz-drpai
bitbake-layers add-layer ../meta-rz-features/meta-rz-opencva
bitbake-layers add-layer ../meta-rz-features/meta-rz-codecs
bitbake-layers add-layer ../meta-econsys
{% endhighlight %}
  </li>
  <li id="step3-9">Run the following procedures to apply the patch files.<br>
    <ol>
      <!-- Settings for AI SDK (offline build settings, 16GB SD card, settings for eSD boot, Cross Compiler settings, startup screen settings) -->
      <li>Apply a patch file for AI SDK settings.<br>
        This patch file applies offline build setting, SD card image size setting, eSD boot setting, Cross Compiler setting, and startup screen setting.
{% highlight shell%}
patch -p1 < ../patch/0000-AI_SDK-settings.patch
{% endhighlight %}
        <div class="note">
          <span class="note-title">Note</span>
          The default size of the microSD card image created in this guide is approximately 16 GB.<br>
          If you would like to change the microSD card image size, please refer to <a href="{{ site.url }}{{ site.baseurl }}{% link dev_guide.md %}#D1" target="_blank" rel="noopener noreferrer">D1: Change the size of the microSD card image in WIC format</a>.<br>
        </div>
      </li>
      <!-- Add Tesseract -->
      <li>Apply a patch file to add Tesseract Open Source OCR Engine for AI applications.
{% highlight shell%}
patch -p1 < ../patch/0001-tesseract.patch
{% endhighlight %}
      </li>
      <!-- Add OpenMP -->
      <li>Apply a patch file to add OpenMP for AI applications.
{% highlight shell%}
patch -p1 < ../patch/0002-openmp.patch
{% endhighlight %}
      </li>
    </ol>
  </li>
  <li id="step3-10">Run the following procedures to extract the OSS package.
    <ol>
      <li>Run the following commands to extract the OSS package to the <b><code>${YOCTO_WORK}/build</code></b> directory. 
{% highlight shell%}
cp ${WORK}/src_setup/oss_pkg_rzv_*.7z ${YOCTO_WORK}
7z x ${YOCTO_WORK}/oss_pkg_rzv_*.7z -o${YOCTO_WORK}/build
{% endhighlight %}
      </li>
      <li>Check the working directory to confirm the package contents.
{% highlight shell%}
ls -1 ${YOCTO_WORK}/build
{% endhighlight %} 
        <ul>
          <li>If the above command prints followings, the package is extracted correctly.
{% highlight shell%}
conf
downloads
{% endhighlight %}
          </li>
        </ul>
      </li><br>
    </ol>
  </li>
  <li id="step3-11">Run the following command to build the <b>Linux kernel files.</b><br>
    (It takes a few hours to finish building depending on the user's host PC performance)
{% highlight shell%}
MACHINE=rzv2h-evk bitbake core-image-weston
{% endhighlight %}
    All necessary files listed below will be generated by the build command and 
	  they will be located in <b><code>${YOCTO_WORK}/build/tmp/deploy/images/rzv2h-evk</code></b> directory.<br>
    <table class="mytable">
      <tr>
        <th>Boot mode</th>
        <th>File name</th>
        <th>Description</th>
      </tr>
      <tr>
        <td>eSD</td>
        <td>
          core-image-weston-rzv2h-evk.rootfs.wic.bmap<br>
          core-image-weston-rzv2h-evk.rootfs.wic.gz
        </td>
        <td>WIC format SD card image</td>
      </tr>
      <tr>
        <td>xSPI</td>
        <td>
          core-image-weston-rzv2h-evk.rootfs.wic.bmap<br>
          core-image-weston-rzv2h-evk.rootfs.wic.gz<br>
          Flash_Writer_SCIF_RZV2H_DEV_INTERNAL_MEMORY.mot<br>
          bl2_bp_spi-rzv2h-evk.srec<br>
          fip-rzv2h-evk.srec
        </td>
        <td>Boot loader and WIC format SD card image</td>
      </tr>
    </table>
  </li>
  <li>Run the following command to build <b>cross compiler installer</b>.<br>
{% highlight shell%}
MACHINE=rzv2h-evk bitbake core-image-weston -c populate_sdk
{% endhighlight %}
    A necessary file listed below will be generated by the build command and the cross compiler installer will be located in <b><code>${YOCTO_WORK}/build/tmp/deploy/sdk/rz-vlp-glibc-x86_64-core-image-weston-cortexa55-rzv2h-evk-toolchain-*.sh</code></b>.<br>
    <table class="mytable">
      <tr>
        <th>File name</th>
        <th>Description</th>
      </tr>
      <tr>
        <td>rz-vlp-glibc-x86_64-core-image-weston-cortexa55-rzv2h-evk-toolchain-*.sh</td>
        <td>Cross compiler installer</td>
      </tr>
    </table>
    <div class="note">
      <span class="note-title">Note</span>
      If any errors occur during the build process, please refer to <a href="https://renesas-rz.github.io/rz_solution/knowledge_base/building_resolve-yocto-bitbake-build-errors/#build-process-killed-due-to-out-of-memory-conditions" target="_blank" rel="noopener noreferrer">How to resolve Yocto Bitbake build errors</a>.<br>
      Please clean the directory and rebuild it according to the below commands.<br>
{% highlight shell%}
cd ${YOCTO_WORK}/build
MACHINE=rzv2h-evk bitbake core-image-weston -c cleanall
{% endhighlight %}
      And run the build command again.
      <ul>
        <li>For Linux kernel files
{% highlight shell%}
MACHINE=rzv2h-evk bitbake core-image-weston
{% endhighlight %}  
        </li>
        <li>For cross compiler installer
{% highlight shell%}
MACHINE=rzv2h-evk bitbake core-image-weston -c populate_sdk
{% endhighlight %}
        </li>
      </ul>
    </div>
  </li>
</ol>
<br>
 
<h4>
This is the end of how to build AI SDK Source Code.
</h4>
You have prepared following files, which is same as the one provided in <a href="{{ site.url }}{{ site.baseurl }}{% link getting_started.md %}#step3" target="_blank" rel="noopener noreferrer">Step 3: Obtain RZ/V2H AI SDK in Getting Started</a>, and you can run <a href="{{ site.url }}{{ site.baseurl }}{% link applications.md %}" target="_blank" rel="noopener noreferrer">AI Applications</a> according to <a href="{{ site.url }}{{ site.baseurl }}{% link getting_started.md %}" target="_blank" rel="noopener noreferrer">Getting Started</a>.<br>
For more information on how to use each files, see the link in the How to use column.
<br>
<table class="mytable">
  <tr>
    <th>Path</th>
    <th>File name</th>
    <th>Description</th>
    <th>How to use</th>
  </tr>
  <tr>
    <td rowspan="2">${YOCTO_WORK}/build/tmp/deploy/images/rzv2h-evk</td>
    <td>
      core-image-weston-rzv2h-evk.rootfs.wic.bmap<br>
      core-image-weston-rzv2h-evk.rootfs.wic.gz
    </td>
    <td>WIC format SD card image</td>
    <td>
      <a href="{{ site.url }}{{ site.baseurl }}{% link getting_started.md %}#step7-1" target="_blank" rel="noopener noreferrer">Step 7-1: Setup the Board in Getting Started</a>
    </td>
  </tr>
  <tr>
    <td>
      Flash_Writer_SCIF_RZV2H_DEV_INTERNAL_MEMORY.mot<br>
      bl2_bp_spi-rzv2h-evk.srec<br>
      fip-rzv2h-evk.srec
    </td>
    <td>Boot loader used when booting from xSPI</td>
    <td>
      <a href="{{ site.url }}{{ site.baseurl }}{% link dev_guide.md %}#D3" target="_blank" rel="noopener noreferrer">D3.How to boot from xSPI in Developer's Guide</a>
    </td>
  </tr>
  <tr>
    <td>${YOCTO_WORK}/build/tmp/deploy/sdk</td>
    <td>rz-vlp-glibc-x86_64-core-image-weston-cortexa55-rzv2h-evk-toolchain-*.sh</td>
    <td>Cross compiler installer</td>
    <td>
      After replacing the file in <b><code>${WORK}/ai_sdk_setup</code></b> directory with this file, follow the steps below to setup RZ/V AI SDK.<br>
      <a href="{{ site.url }}{{ site.baseurl }}{% link getting_started.md %}#step5" target="_blank" rel="noopener noreferrer">Step 5: Setup RZ/V AI SDK in Getting Started</a>
    </td>
  </tr>
</table>
<div class="note">
  <span class="note-title">Note 1</span>
  For more Yocto Project information, please refer the link below:<br>
  <a href="https://docs.yoctoproject.org/5.0.11/brief-yoctoprojectqs/index.html" target="_blank" rel="noopener noreferrer">https://docs.yoctoproject.org/5.0.11/brief-yoctoprojectqs/index.html</a>
</div>
<div class="note">
  <span class="note-title">Note 2</span>
  When customizing Linux development environment, following information may help.<br>
  <ul>
    <li>
      <a href="https://docs.yoctoproject.org/" target="_blank" rel="noopener noreferrer">https://docs.yoctoproject.org/</a>
    </li>
    <li>
      <a href="https://www.renesas.com/document/swo/rzg2l-rzv2l-rzv2n-rzv2h-rzg3e-rzg3s-and-rzfive-bsp-manual-set-rtk0ef0045z9006azj-v405">RZ/V2H BSP Manual Set</a>
    </li>
  </ul>
</div>
<!-- <div class="note">
  <span class="note-title">Note 3</span>
  To add more functionality to AI SDK, please refer to following URL.
  <ul>
    <li>
      <a href="https://www.renesas.com/us/software-tool/rzv2h-ros2-package" target="_blank" rel="noopener noreferrer">RZ/V2H ROS2 Package</a>
    </li>
    <li>
      <a href="https://www.renesas.com/software-tool/rzv-group-multi-os-package" target="_blank" rel="noopener noreferrer">RZ/V Multi-OS Package</a>
    </li>
    <li>
      <a href="https://www.renesas.com/software-tool/rz-mpu-security-package" target="_blank" rel="noopener noreferrer">RZ MPU Security Package</a>
    </li>
    <li>
      <a href="https://www.renesas.com/software-tool/rzv2h-isp-support-package" target="_blank" rel="noopener noreferrer">RZ/V2H ISP Support Package</a>
    </li>
  </ul>
</div>
<div class="note">
  <span class="note-title">Note 4</span> -->
<div class="note">
  <span class="note-title">Note 3</span>
    Regarding the eSD (Embedded SD) booting, please note the following:
    <ul class="mb-1">
      <li>The eSD boot procedure using microSD card described in this guide is for evaluation purposes only.</li>
      <li>If you use the eSD boot, please implement the eSD on your board according to the standard "SD Specification Part 1 eSD Addendum (version 2.10)".</li>
      <li>The reboot command cannot be used when using the eSD boot procedure using microSD card described in this guide.</li>
    </ul>
</div>
<br>
If you have any questions about AI SDK Source Code,<br>
please add new issues to AI SDK GitHub issues.<br>
<br>
<a class="btn btn-primary download-button" href="https://github.com/renesas-rz/rzv_ai_sdk/issues" role="button" target="_blank" rel="noopener noreferrer">Go to GitHub issues</a>

<div class="row">
  <div class="col-12 mb-3" align="right">
    <a class="btn btn-secondary square-button" href="#top" role="button">
      Back to Top >
    </a>
  </div>
  <div class="col-12" align="right">
    <a class="btn btn-secondary square-button" href="{{ site.url }}{{ site.baseurl }}{% link index.md %}" role="button">
      Back to Home >
    </a>
  </div>
</div>
<br><br>
