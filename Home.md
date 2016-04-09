# Welcome to the ESA Summer of Code in Space 2016 - Idea List
[Department of Radiation Dosimetry of the Nuclear Physics Institute of the Czech Academy of Sciences](http://www.odz.ujf.cas.cz/)
![SOCIS 2015](https://github.com/ODZ-UJF-AV-CR/SOCIS_2015/blob/master/socisLOGO.png)

***

## EDNA
_**E**uropean **D**osimetry **N**etwork aboard **A**ircraft_

![The Space](http://cesky.odz.ujf.cas.cz/home/zachranci-ztraceneho-detektoru/f001380.jpg?attredirects=0)

## Introduction

Cosmic rays (CR) continuously impinging on the Earth atmosphere. By their detection, we can study the outer Space as well as we can contribute to the protection of aircraft and spacecraft crews. Unlimited exposure of aircrew to cosmic radiation can cause them serious health problems and for astronauts, radiation doses during Solar particle events can be even lethal. Routinely, the radiation doses of aircraft crew are estimated using computer codes because the galactic cosmic rays – the main source of their exposure – come to the atmosphere with predictable variations. However, unpredictable radiation events like rare extreme solar events and atmospheric thunderstorm discharges (some lightning are also radiation sources) can rapidly increase the radiation doses.

Cosmic radiation is continuously monitored by on-ground system of neutron monitors spread around the world. However, the intensity, composition and energies of secondary particles produced by nuclear interactions of primary radiation (mostly protons) with atoms of air change with altitude. Increasing number of aircraft gives us a great chance to develop network of radiation measurements by installing radiation detectors aboard. 
Our group at NPI performs almost continuous measurements of CR with one type of detector Liulin (semiconductor spectrometer of energy depositions) installed aboard the Czech Airlines aircraft since 2001. These data have been analysed, merged with the flight-track data (altitude, geographic location) and visualized together with the data measured on ground at Lomicky Stit Neutron monitor. There are data up to end of year 2014 displayed for public with support of ESA SOCIS program.

![CR10 database](https://github.com/ODZ-UJF-AV-CR/SOCIS_2016/blob/master/CR10.png)

Continues measurements using many dosimeters placed aboard aircraft have also been recently performed by the French group from IRSN, and also other groups measure aboard sometimes. 

EURADOS working group 11 therefore came to decision to collect all data into one database and analyze them in the same way.

## Task for a student in SOCIS program

To prepare a software basement for the network of radiation measurements using various types of dosemeters, ready for inter-comparison especially for the case of extreme solar event or atmospheric discharge event.

### Extension of the Current Database

Current database CR10 available online at http://bobr.ujf.cas.cz/~aircraft/CR10/ was prepared by a PhD student by means of SOCIS project. The database is limited to one type of device (Liulin). Our aim is to extend the database also for other types of dosemeters, including passive TLDs. Tasks for the student are therefore following:

- Web based form for upload the measured and flight-track data to the system
- Tools for merging dosimetry and flight-track data from all types of used devices
- Tools for visualisation of data measured aboard aircraft and at Lomnicky stit Neutron monitor
- Tool for measured data corrections and filtering
- Web access for public to measured data

### Requirements
- Scripting languages
- Data parsing
- HTML plus web programming
- Serial data Protocols
- Measurement evaluation methods
- Analytical thinking

## Expected result

A public database will be developed and filled with measurements of cosmic rays from all contributed institutes.

![Flights data](https://github.com/ODZ-UJF-AV-CR/SOCIS_2016/blob/master/all_flights.png)

### References

Spectrometry of linear energy transfer and dosimetry measurements on board space- and aircrafts, F. Spurný, O. Ploc, I. Jadrníčková, Phys. Part. Nuclei Letters 6(1) (2009) 70-77.

Routine individual monitoring of aircraft crew exposure; Czech experience and results 1998-2008, A. Malušek, O. Ploc, I. Kovář, K. Brabcová, F. Spurný, Rad. Prot. Dos. 144(1-4) (2011) 519-522.

Measurement of dose equivalent distribution on-board commercial jet aircraft, J. Kubančák, I. Ambrožová, O. Ploc, K. Pachnerová Brabcová, V. Štěpán, Y. Uchihori, Rad. Prot. Dos. (2013).

Publicly available database of measurements with the silicon spectrometer Liulin on board aircraft, O. Ploc, I. Ambrožová, J. Kubančák, I. Kovář, T.P. Dachev, Rad. Meas. 58 (2013) 107-112.


***


For further information please do not hesitate and contact the project coordinator Ondřej Ploc (ploc@ujf.cas.cz).