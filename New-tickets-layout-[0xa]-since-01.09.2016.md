I don't know how to insert
## New metro tickets
<!--
Title:
Date: 2016-09-08 11:51:27
Category:
Tags:
Keywords:
 -->

<!--
<link rel="stylesheet" type="text/css" href="css/Dev-.css">
-->

<style>
a.tkt_uuid{ background-color: lightgreen; color: black; }
a.tkt_otp{ background-color: deepskyblue; color: black; }
a.tkt_number{ background-color: yellow; color: black; }
a.tkt_appandtype{ background-color: aqua; color: black; }
a.tkt_layout{ background-color: lightgrey; color: black; }
a.tkt_passesleft{ background-color: orange; color: black; } 
a.tkt_hash{ background-color: red; color: black; }
a.tkt_issuedate{ background-color: lightorange; color: black; }
a.tkt_validdays{ background-color: skyblue; color: black; }
a.tkt_issued{ background-color: lime; color: black; }
a.tkt_passtime{ background-color: burlywood; color: black; }
a.tkt_stationid{ background-color: yellowgreen; color: black; } 
a.mem_ro{ background-color: pink; color: black; } 
a.mem_otp{ background-color: gold; color: black; }
</style>


### ticket 2581754014-01-01
<code>
00. <a class="tkt_uuid">34398306</a> </br>
01. <a class="tkt_uuid">09b7b086</a> </br>
<a class="mem_otp">02</a>. <a class="tkt_uuid">88</a>e07008 </br>
<a class="mem_otp">03</a>. <a class="tkt_otp">fffffffc</a> </br>
<a class="mem_ro">04</a>. <a class="tkt_appandtype">45d9b</a><a class="tkt_number">99e</a> </br>
<a class="mem_ro">05</a>. <a class="tkt_number">2709e</a><a class="tkt_layout">a</a>00 </br>
<a class="mem_ro">06</a>. <a class="tkt_issued">0fc</a><a class="tkt_validdays">03840</a> </br>
07. <a class="tkt_passtime">0051c</a>001 </br>
08. <a class="tkt_passesleft">00</a><a class="tkt_stationid">08e9</a>40 </br>
09. 00000000 </br>
0a. <a class="tkt_hash">53dcdf57</a> </br>
<a class="mem_ro">0b</a>. <a class="tkt_issued">0fc</a><a class="tkt_validdays">03840</a> </br>
0c. <a class="tkt_passtime">0051c</a>001 </br>
0d. <a class="tkt_passesleft">00</a><a class="tkt_stationid">08e9</a>40 </br>
0e. 00000000 </br>
0f. <a class="tkt_hash">53dcdf57</a> </br>
10. 00000000 </br>
11. 00000000 </br>
. . .
</code>

<a class="tkt_uuid">xx</a> Chip UUID </br>
<a class="tkt_otp">xx</a> OTP counter</br>
<a class="tkt_appandtype">xx</a> Application and type </br>
<a class="tkt_number">xx</a> Ticket number </br>
<a class="tkt_layout">xx</a> Layout </br>
<a class="tkt_issued">xx</a> Issued (in days from 01.01.2016) </br>
<a class="tkt_validdays">xx</a> Valid time (in minutes * 2 + 1)</br>
<a class="tkt_passtime">xx</a> Last pass time (in minutes * 2 from issued day) </br>
<a class="tkt_passesleft">xx</a> Passes left or pass number </br>
<a class="tkt_stationid">xx</a> Last pass station entrance ID </br>
<a class="tkt_hash">xx</a> Hash </br>


#### Access rights
<a class="mem_otp">xx</a>. OTP </br>
<a class="mem_ro">xx</a>. read only </br>


![Layout 0xa](images/layout_0xa.png)