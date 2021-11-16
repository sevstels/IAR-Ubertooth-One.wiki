
<table style="position: relative; background-repeat: no-repeat;" width="1280" cellspacing="0" cellpadding="0" border="0" align="center"><tbody><tr><td> 
 


<table class="content" cellspacing="0" cellpadding="0" border="0">
<tbody><tr><td id="content" class="content_container">

<div class="content_div">
<b class="pghead">"Ubertooth-one" IAR &amp; Visual Studio port for Windows.</b><br>
<br>
<b>Destination.</b><br><br>
Port of <a href="https://github.com/greatscottgadgets/ubertooth" target="_blank" title="Ubertooth Linux project">original code</a> 
for the Bluetooth communication protocol debugging to Windows OS. Porting and many bugs were fixed here.
Using "Ubertooth-one" RF debugger made coding of applications faster and simpler. Bluetooth Low Energy 
(BLE) solution can be used for GPIO, UART, I2C, SPI interface 'cable replacement' emulation for the 
remote control of the laboratory equipment over 2.4GHz RF link.
<br>
<br>


<table width="100%" border="0">
  <tbody><tr>
    <td width="65%" valign="top" align="left"><br>
    <a href="http://cqt/page/ubertooth/pic/ubertooth-one.png" target="_blank">
    <img src="1_files/ubertooth-one.png" alt="" title="RF transceiver hardware. Click for enlarge." width="432" height="151" border="0"></a></td>
    <td valign="top">

<table width="100%" border="0">
<tbody><tr><td class="descr">
<b>Documentation:</b>
<hr style="border-top-color: rgb(153, 153, 153); border-top-style: dotted; border-top-width: 1px; border-right-color: rgb(153, 153, 153); border-right-style: dotted; border-right-width: 1px; border-bottom-color: rgb(153, 153, 153); border-bottom-style: dotted; border-bottom-width: 1px; border-left-color: rgb(153, 153, 153); border-left-style: dotted; border-left-width: 1px;">


<table width="100%" height="92" cellspacing="0" cellpadding="0" border="0">
<tbody><tr><td valign="top" align="left">
• Ubertooth One:<br>
• RF Front End:<br>
• RF Transceiver:<br>
• Main ARM MCU:<br>
• Device hardware:<br>
• JTAG connection:<br>
• J-LINK V8 <a href="" data-help="hlp4">adapter</a>:
</td><td valign="top" align="left">
<a href="https://github.com/greatscottgadgets/ubertooth/wiki/Ubertooth-One" target="_blank" data-fade="#" title="Original Linux project" id="fd2" style="color: rgb(0, 0, 255);">Project page</a><br>      
<a href="http://www.ti.com/lit/ds/symlink/cc2591.pdf" target="_blank" data-fade="#" title="158mW, 2.4Ghz" id="fd1" style="color: rgb(0, 0, 255);">TI CC2591</a><br>
<a href="http://electronics.quantumlah.org/page/ubertooth/pdf/CC2400.pdf" target="_blank" data-fade="#" title="datasheet" id="fd0" style="color: rgb(0, 0, 255);">TI CC2400</a><br>
<a href="http://electronics.quantumlah.org/page/ubertooth/pdf/LPC1756-PG.pdf" target="_blank" data-fade="#" title="datasheet" id="fd3" style="color: rgb(165, 0, 89);">NXP LPC1756</a><br>
<a href="http://electronics.quantumlah.org/page/ubertooth/pdf/Ubertooth-sch.pdf" target="_blank" data-fade="#" title="datasheet" id="fd4" style="color: rgb(0, 0, 255);">Schematic</a><br>
<a href="http://electronics.quantumlah.org/page/ubertooth/pdf/Ubertooth-jtag.pdf" target="_blank" data-fade="#" title="datasheet" id="fd5" style="color: rgb(0, 0, 255);">Schematic</a><br>
<a href="http://electronics.quantumlah.org/page/ubertooth/pic/j-link_jtag_adapter_sch.jpg" target="_blank" data-fade="#" title="Pin map" id="fd6" style="color: rgb(0, 0, 255);">Schematic</a>
</td></tr></tbody></table>


</td>
  </tr>
</tbody></table>

</td></tr>
</tbody></table>


<br>

<div class="section"><b>Development kit</b></div><br>
1. 
<a href="https://www.sparkfun.com/products/10573" target="_blank" title="RF development board">
Ubertooth-one</a> RF transceiver board.<br>
2. 
<a href="http://www.ebay.com/sch/i.html?_from=R40&amp;_sacat=0&amp;_nkw=j-link+v8&amp;_sop=12" target="_blank" title="Debugger">
J-Link v8</a> ARM debugger with adapter or similar.<br>
<br>



<div class="section"><b>Software development</b></div>
<br>
1. Download and install MS Visual Studio.<br>
2. For PC application, open the main 'uberwin' folder, select MSVS solution file *.sln and compile all.<br>
3. Connect ARM debugger and download firmware to the RF transceiver board.<br>
4. <a href="http://zadig.akeo.ie/" target="_blank" title="Libusb driver installer">Download</a> 
Libusb device driver installer. Install WinUSB, then launch PC application.<br>
<br>



<div class="section"><b>Firmware development</b></div>
<br>
<b>Attention</b>: Currently possible load firmware only by JTAG debugger.<br>
Because project is not completely ported. Suppoted only RAM-run mode in linker file.<br>
<br>  
1. Download and install IAR Embedded Workbench for ARM.<br>
2. Open the IAR project file *.eww and compile it.<br>
3. Prepare debugger <a href="" data-help="hlp1">flat cable</a> (2) with two headers: 
for J-link adapter side (1) &amp; PCB side (3).<br> 
4. Soldering JTAG connector (4) to device PCB.<br>
5. Assemble the kit and <a href="" data-help="hlp2">attach Ubertooth</a> to PC.<br>
6. Try launch <a href="" data-help="hlp3">debugging sesson</a> from IAR IDE.<br>
<br>
If it impossible and debug failed:<br> 
a) check flat cable wires correct connection to target pins<br>
b) if J-Link don`t runnable, install old SEGGER J-Link debugger driver v5.12f, for example from 
<a href="https://www.nordicsemi.com/chi/node_176/2.4GHz-RF/nRFgo-Studio" target="_blank" title="Nordic page">Nordic nRFgo-Studio v1.21</a><br>
<br>



<div class="section"><b>Files download:</b></div>
<br>
Last update: 18 April 2017<br>
<br>
<img src="1_files/vec_blk.gif" alt="" width="4" height="7" border="0"> 
<a href="http://cqt/page/ubertooth/files/IAR-Ubertooth.zip" title="Device firmware source files">IAR Ubertooth-one</a> 
<br> 
<img src="1_files/vec_blk.gif" alt="" width="4" height="7" border="0"> 
<a href="http://cqt/page/ubertooth/files/UberWin.zip" title="Host appl source files, VS2010">Win applications</a>  
<img src="1_files/vec_blk.gif" alt="" width="4" height="7" border="0"> 
<a href="http://cqt/page/ubertooth/files/Releases.zip" title="Windows x86/x64">Release</a><br>
<br>
ps: Please contact '<a href="https://github.com/sevstels/Ubertooth-Win">sevstels</a>' for bug reports and patches. 
<br>
<br>




<div class="cnt"><img src="1_files/counter.htm" alt="counter" height="14px" border="0"></div>


<div class="helpwind" id="hlp1" style="top: 20%; left: 16%; visibility: hidden;">
<img src="1_files/debug-1.jpg" width="100%" height="100%"></div>

<div class="helpwind" id="hlp2" style="top: 20%; left: 16%; visibility: hidden;">
<img src="1_files/debug-2.jpg" width="100%" height="100%"></div>

<div class="helpwind" id="hlp3" style="top: 7%; left: 6%; visibility: hidden;">
<img src="1_files/debug-3.png" width="100%" height="100%"></div>

<div class="helpwind" id="hlp4" style="top: 16%; left: 10%;">
<img src="1_files/j-link_jtag_adapter.png" width="100%" height="100%"></div>


</div>


</td></tr>
<tr><td id="gap" height="6"></td></tr>
<tr><td id="bottom" class="basement">
<table class="info" width="948" cellspacing="0" cellpadding="0" border="0"><tbody><tr><td width="600" align="right"> | <span class="basemnt" style="cursor: pointer;" onclick="openMain()"><b>Main menu</b></span>   | <span class="basemnt" style="cursor: pointer; margin-right: 1px;" onclick="openURL(&quot;http://support.quantumlah.org/index.php/Electronics_design_job_list&quot;)">Electronics design job list</span> | © 2018 <span class="basemnt" style="cursor: pointer;" onclick="openURL(&quot;http://www.quantumlah.org&quot;)">CQT</span>, NUS, Singapore. All rights reserved.</td></tr></tbody></table></td></tr></tbody></table>
</td></tr></tbody></table>



