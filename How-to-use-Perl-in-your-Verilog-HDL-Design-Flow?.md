<html>
<head>
<style type="text/css">
ul.content {font-size: 11pt; 
	font-family: Arial, sans-serif;
	text-align: left;
	padding-top: 0%;
	border-top: 0%;
	margin-top: 1%;
	color: black}

ol.content {font-size: 10pt; 
	font-family: Arial, sans-serif;
	text-align: left;
	padding-top: 0%;
	border-top: 0%;
	margin-top: 1%;
	color: black}            

li.content {font-size: 10pt; 
	    font-family: Arial, sans-serif;
	    text-align: left;
            padding-bottom: 0%;
            margin-bottom: 0%;
	    padding-top: 0%;
 	    border-top: 0%;
	    margin-top: 1%;
	    color: black}        

.indexTitle{
	padding-left: 24px;
	background-image: url(http://original.jwebb-design.com/templates/sitemaster/arrow.gif);
	background-repeat: no-repeat;
	background-position: 0px 3px;
	font-family: Arial, Helvetica, sans-serif;
	font-size: 16px;
	color: #000000;
	font-weight: bold;
	margin-bottom: 10px;
}
.indexText{
	font-family: Verdana, Geneva, Arial, Helvetica, sans-serif;
	font-size: 12px;
	padding-left: 24px;
	margin-bottom: 20px;
}
</style>
</head>
<body>
<A NAME="top"></A>
<div class=indexText>
Anyone who designs with Verilog HDL has probably grown tired of generating module 
instantiations in a hierarchical design, or creating a new top level or lower level
Verilog HDL module.  I have generated a few Perl Scripts that will automatically 
generate the module instantiations, top level module, and lower level module for you.  
These Perl Scripts can be invoked from within VI/VIM/GVIM, or a DOS Command Window.  
If you invoke them from within VI, the script output will be printed in the current 
file.  If you invoke them from within a DOS Command Window, then you will have to 
either cut and paste into your Verilog HDL file or pipe the output to a new file. 
These files are hosted on GitHub at the link below:
<ul class=content>
    <li class=content><a href="https://github.com/jwwebbopen/VerilogTools">VerilogTools</a></li>
</ul>
Below are the scripts available in the GitHub VerilogTools project:
</div>

<ul class=content>
        <li class=content> <A HREF="#vertools">vertools.pl</a> : Verilog HDL Tools Module Script <a href="https://github.com/jwwebbopen/VerilogTools/blob/master/scripts/vertools.pl">[download]</a>
        <li class=content> <A HREF="#ver_mod_top">ver_mod_top.pl</a> : Verilog HDL Top Level Module Template  Perl Script <a href="https://github.com/jwwebbopen/VerilogTools/blob/master/scripts/ver_mod_top.pl">[download]</a>
        <li class=content> <A HREF="#ver_mod_low">ver_mod_low.pl</a> : Verilog HDL Lower Level Module Template Perl Script <a href="https://github.com/jwwebbopen/VerilogTools/blob/master/scripts/ver_mod_low.pl">[download]</a>
        <li class=content> <A HREF="#ver_inst">ver_inst.pl</a> : Verilog HDL Module Instantiation Perl Script <a href="https://github.com/jwwebbopen/VerilogTools/blob/master/scripts/ver_inst.pl">[download]</a>
        <li class=content> <A HREF="#ver_tb">ver_tb.pl</a> : Verilog HDL Test Bench Module Generation Perl Script <a href="https://github.com/jwwebbopen/VerilogTools/blob/master/scripts/ver_tb.pl">[download]</a> 
        <li class=content> <A HREF="#ver_ucf">ver_ucf.pl</a> : Verilog HDL UCF Extraction Perl Script <a href="https://github.com/jwwebbopen/VerilogTools/blob/master/scripts/ver_ucf.pl">[download]</a> 
        <!--
        <li class=content> <A HREF="#coe_dec2hex">coe_dec2hex.pl</a> : COE to MIF File Extraction Perl Script <a href="/ee/howto/perl/coe_dec2hex.pl">[download]</a>
        <li class=content> <A HREF="#mif_hex2dec">mif_hex2dec.pl</a> : MIF to COE File Extraction Perl Script <a href="/ee/howto/perl/mif_hex2dec.pl">[download]</a>
        -->
</ul>

The scripts above have been modified to use a Perl Module named VerilogTools, which can be downloaded <a href="https://github.com/jwwebbopen/VerilogTools/zipball/master">[here]</a>. 
Simply unzip the file into a temporary directory, change directory to ./jwwebbopen-VerilogTools-*/module/ and execute the following commands:
<ol>
        <li class=content>perl Makefile.PL</li>
        <li class=content>make</li>
        <li class=content>make install</li>
</ol>

<hr>

<A NAME="vertools"></A>
## How to use <a href="https://github.com/jwwebbopen/VerilogTools/blob/master/scripts/vertools.pl">vertools.pl</a>?
<div class=indexText>
        This utility is a combination of ver_mod_top.pl, ver_mod_low.pl, ver_inst.pl, ver_tb.pl, and ver_ucf.pl. This script
        implements the following functions:

<pre>
        Usage: vertools.pl [-h] [-v] [-i|-t|-u|-a|-z] [-f <FILE>]

                -h              Print this help message.
                -v              Verbose: Print Debug Information.
                -i              Generate Verilog HDL Instantiation.
                -t              Generate Verilog HDL Test Bench.
                -u              Generate UCF file from Verilog HDL file.
                -a              Generate new Verilog HDL top-level module file from Template.
                -z              Generate new Verilog HDL low-level module file from Template.
                -f <FILE>       Verilog HDL input file.

                Example of Module Instantiation:
                        vertools.pl -i -f sample.v
</pre>
</div>
 <A HREF="#top">Back to Top</a>
<hr>
<A NAME="ver_mod_top"></A>
## How to use <a href="https://github.com/jwwebbopen/VerilogTools/blob/master/scripts/ver_mod_top.pl">ver_mod_top.pl</a>?
<div class=indexText>
This utility is intended to make creating new Verilog HDL modules easier using
a good editor, such as VI.  As long as you set the top line to correctly point to 
your perl binary, and place this script in a directory in your path, you can 
invoke it from VI. Simply use the !! command and call this script with the 
filename you wish to instantiate.  This script will create a new text file called 
"new_module_name.v" when you type the following command:
</div>
<pre>
        !! ver_mod_top.pl -a -f new_module_name.v
</pre>
<div class=indexText>
The script will generate the empty Verilog HDL template for you in the 
file "new_module_name.v". Note:  "new_module_name.v" is the name of the new Verilog HDL 
file and can be anything you like. The module declaration uses Verilog 2001 ANSI-C style.
You can either use VI or a DOS Command prompt to run this script. If you want to use
a DOS Command prompt, then see the instructions below:
</div>
<ol class=content>
        <li class=content>Change directory to the desired directory
        <ul class=content>
                <li class=content>cd C:\design\new_module
                <li class=content>If the directory "new_module" does not exist type: mkdir C:\design\new_module, before changing directory.
        </ul>
        <li class=content>Type the following:  perl ver_mod_top.pl -a -f new_module_name.v
        <li class=content>When the script is finished you will see the message: "The script has finished successfully! You can now use new_module_name.v."
</ol>
 <A HREF="#top">Back to Top</a>
<hr>
<A NAME="ver_mod_low"></A>
## How to use <a href="https://github.com/jwwebbopen/VerilogTools/blob/master/scripts/ver_mod_low.pl">ver_mod_low.pl</a>?
<div class=indexText>
This utility is intended to make creating new Verilog HDL modules easier using
a good editor, such as VI.  As long as you set the top line to correctly point to 
your perl binary, and place this script in a directory in your path, you can 
invoke it from VI. Simply use the !! command and call this script with the 
filename you wish to instantiate.  This script will create a new text file called 
"new_module_name.v" when you type the following command:
</div>
<pre>
	!! ver_mod_low.pl -z -f new_module_name.v
</pre>
<div class=indexText>
The script will generate the empty Verilog HDL template for you in the 
file "new_module_name.v". Note:  "new_module_name.v" is the name of the new Verilog HDL 
file and can be anything you like. The module declaration uses Verilog 2001 ANSI-C style.
You can either use VI or a DOS Command prompt to run this script. If you want to use
a DOS Command prompt, then see the instructions below:
</div>
<ol class=content>
        <li class=content>Change directory to the desired directory
        <ul class=content>
                <li class=content>cd C:\design\new_module
                <li class=content>If the directory "new_module" does not exist type: mkdir C:\design\new_module, before changing directory.
        </ul>
        <li class=content>Type the following:  perl ver_mod_top.pl -z -f new_module_name.v
        <li class=content>When the script is finished you will see the message: "The script has finished successfully! You can now use new_module_name.v."
</ol>
 <A HREF="#top">Back to Top</a>
<hr>
<A NAME="ver_inst"></A>
## How to use <a href="https://github.com/jwwebbopen/VerilogTools/blob/master/scripts/ver_inst.pl">ver_inst.pl</a>?
<div class=indexText>
This utility is intended to make instantiation in verilog easier using
a good editor, such as VI. As long as you set the top line to correctly 
point to your perl binary, and place this script in a directory in your 
path, you can invoke it from VI.  Simply use the !! command and call 
this script with the filename you wish to instantiate.  
</div>
<pre>
	!! ver_inst.pl -i -f adder.v
</pre>
<div class=indexText>
The script will retrieve the module definition from the file you specify and
provide the instantiation for you in the current file at the cursor position.
</div>
<div class=indexText>
For instance, if adder.v contains the following definition:
</div>
<pre>
        module adder (input wire a, 
                      input wire b, 
                      output reg sum, 
                      output reg carry);
</pre>
<div class=indexText>
Then this is what the script will insert in your editor for you:
</div>
<pre>
	adder adder (
		.a (a),
		.b (b),
		.sum (sum),
		.carry (carry) 
	        );
</pre>
<div class=indexText>
The keyword "module" must be left justified in the verilog file you are 
instantiating to work.
</div>
 <A HREF="#top">Back to Top</a>
<hr>

<A NAME="ver_tb"></A>
## How to use <a href="https://github.com/jwwebbopen/VerilogTools/blob/master/scripts/ver_tb.pl">ver_tb.pl</a>?
<div class=indexText>
This utility is intended to make creating new Verilog HDL Test Bench modules easier using
a good editor, such as VI.  As long as you set the top line to correctly point to 
your perl binary, and place this script in a directory in your path, you can 
invoke it from VI. Simply use the !! command and call this script with the 
filename you wish to instantiate.  This script will create a new text file called 
"tb_module_name.v" when you type the following command:
</div>
<pre>
        !! ver_tb.pl -t -f module_name.v
</pre>
<div class=indexText>
The script will generate the Verilog HDL test bench template for you with the port
contents of "module_name.v". Note:  "module_name.v" is the name 
of the existing Verilog HDL file, and "tb_module_name.v" is the new test bench 
file.
</div>
<div class=indexText>
The script will retrieve the module definition from the "module_name.v"
file you specify and provide the instantiation for you in the new 
"tb_module_name.v" file.
</div>
<div class=indexText>
The keyword "module" must be left justified in the verilog file you are 
instantiating to work.
</div>
<div class=indexText>
You can either use VI or a DOS Command prompt to run this script. If you want to 
use a DOS Command prompt, then see the instructions below:
</div>
<ol class=content>
        <li class=content>Change directory to the desired directory
        <ul class=content>
                <li class=content>cd C:\design\module
        </ul>
        <li class=content>Type the following:  perl ver_tb.pl -t -f module_name.v
        <li class=content>When the script is finished you will see the message: "The script has finished successfully! You can now use tb_new_module_name.v."
</ol>
 <A HREF="#top">Back to Top</a>
<hr>
<A NAME="ver_ucf"></A>
## How to use <a href="https://github.com/jwwebbopen/VerilogTools/blob/master/scripts/ver_ucf.pl">ver_ucf.pl</a>?
<div class=indexText>
This utility is intended to make the creation of UCF files for Xilinx
designs easier. 
</div>
<div class=indexText>
As long as you set the top line to correctly point to your perl binary,
and place this script in a directory in your path, you can invoke it from VI.
Simply use the !! command and call this script with the filename you wish
to generate a UCF from.
</div>
<pre>
	!! ver_ucf -u -f adder.v
</pre>
<div class=indexText>
The script will retrieve the input/inout/output definitions from the file 
you specify and reformat it into the UCF format. It will then write a 
new file called "adder.ucf", which contains the pin assignments. Below
is an example of the UCF file contents:
</div>                                                                              
<pre>                                                                              
#*****************************************************************
#
# adder.ucf module
#
#*****************************************************************
#
# UC Davis Confidential Copyright © 2009 ECE Department
#
#*****************************************************************
#
# created on:	05/02/2009
# created by:	Jeremy W. Webb
# last edit on:	05/02/2009
# last edit by:	Jeremy W. Webb
# revision:	001
# comments:	Generated.
#
# board name:		My Board
# board number:		xxx
# board revision:	A
# device mpn:		XC3Sxxx-4VQ100C
# 
#******************************************************************
#
#--------------------------------------
# T I M I N G   C O N S T R A I N T S
#--------------------------------------
# N/A

#--------------------------------------
# P I N   A S S I G N M E N T S 
#--------------------------------------
NET "FPGA_10MHz" LOC = "" | IOSTANDARD = LVCMOS33;
NET "FPGA_INT_SWP" LOC = "" | IOSTANDARD = LVCMOS33;
NET "FPGA_ID"  LOC = "" | IOSTANDARD = LVCMOS33;                          
</pre>

<div class=indexText>
The pin numbers are left blank for you to fill in with the correct values.
</div>
<div class=indexText>
You can either use VI or a DOS Command prompt to run this script. If you want to 
use a DOS Command prompt, then see the instructions below:
</div>
<ol class=content>
        <li class=content>Change directory to the desired directory
        <ul class=content>
                <li class=content>cd C:\design\
        </ul>
        <li class=content>Type the following:  perl ver_ucf.pl -u -f module_name.v
        <li class=content>When the script is finished you will see the message: "The script has finished successfully! You can now use module_name.ucf."
</ol>
 <A HREF="#top">Back to Top</a>
<hr>

<!--
<A NAME="coe_dec2hex"></A>
## How to use <a href="/ee/howto/perl/coe_dec2hex.pl">coe_dec2hex.pl</a>?
<div class=indexText>
This utility is intended to convert a Xilinx Coefficient File (.COE) 
to a Xilinx Memory Initialization File (.MIF) file. This script 
basically converts base 10 integers to hexadecimal values. This script
defaults to 18-bit resolution for the dec2hex conversion. This script 
will create a new text file called "file.mif" when you type the 
following command at a shell prompt:
</div>
<pre>
        coe_dec2hex.pl FILENAME RESOLUTION
</pre>
<div class=indexText>
The options are described below: <br>
<br>
FILENAME:      Where FILE is the Xilinx Coefficient File (*.coe) containing base-10 numbers.<br>
RESOLUTION:    Hexadecimal Resolution in bits. For example, 18. DEFAULT: 18<br>
</div>
<div class=indexText>
This Perl script requires the Perl package: Toolbox::Simple.</a>.
</div>
<A HREF="#top">Back to Top</a>
<hr>
<A NAME="mif_hex2dec"></A>
## How to use <a href="/ee/howto/perl/mif_hex2dec.pl">mif_hex2dec.pl</a>?
<div class=indexText>
This utility is intended to convert a Xilinx Memory Initialization 
File (.MIF) to a Xilinx Coefficient File (.COE) file. This script 
basically converts base 2 hexadecimal values to base 10 integers. 
This script defaults to 18-bit resolution for the hexadecimal-to-decimal 
conversion. This script is invoked by typing the following command:
</div>
<pre>
	mif_hex2dec.pl FILENAME RESOLUTION
</pre>
<div class=indexText>
The options are described below: <br>
<br>
FILENAME:      Where FILE is the Xilinx Memory Initialization File (*.mif) containing base-2 numbers.<br>
RESOLUTION:    Hexadecimal Resolution in bits. For example, 18. DEFAULT: 18<br>
</div>
<div class=indexText>
This Perl script requires the Perl package: Toolbox::Simple.</a>.
</div>
<A HREF="#top">Back to Top</a>
<hr>
-->
</body>
</html>