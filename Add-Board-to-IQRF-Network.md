* [IQRFBB-10 Data Sheet](https://github.com/logimic/iqrfboard/blob/master/files/datasheet/IQRFBB10-Datasheet.pdf)
* [IQRFBB-10 Board Schema](https://github.com/logimic/iqrfboard/blob/master/files/datasheet/IQRFBB10-Connectors.pdf)
* [IQRFBB-10 Hardware Drawing](https://github.com/logimic/iqrfboard/blob/master/files/datasheet/IQRFBB10_doc_sch.pdf)

## Assemble Board

<img src="https://github.com/logimic/iqrfboard/blob/master/files/datasheet/layout.png"  width="370" align="right">

<img src="https://github.com/logimic/iqrfboard/blob/master/files/images/assemble1.png"  width="300" align="left">

<img src="https://github.com/logimic/iqrfboard/blob/master/files/images/assemble2.png"  width="300" align="left">

<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

* JP1: OFF
* JP6: OFF
* Insert IQRF TR into board

## Connect Programmer

![](https://github.com/logimic/iqrfboard/blob/master/files/images/connectProgrammer.png)

* Unplug USB cable from CK-USB-04A
* Make wiring
* Plug micro-USB to IQRFBB-10 to power-on. Indication LD1=ON (charging battery), LD4=ON
* Plug micro-USB to CK-USB-04A

## Program Board

We will setup IQRF transciever TR-76D of IQRFBB-10 as a node of IQRF network.

* Make sure you made a proper wiring and both USB power sources (programmer + board) are on.
* Now you can upload node configuration as described in [preparation of your IQRF network chapter](https://github.com/logimic/iqrfboard/wiki/How-to-setup-IQRF-network#configure-nodes)
* **!Note: you do not put any IQRF module into CK-USB-04A programmer SIM**
* **!Note2: IQRF module TR-76D of IQRFBB-10 does not have diods in transciever cover. Diods are on IQRFBB-10 board (LD2, LD3). 

