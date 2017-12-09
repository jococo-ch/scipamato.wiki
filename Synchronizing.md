= Synchronizing Data from SciPaMaTo-Core to SciPaMaTo-Public
Urs Joss <urs.joss@gmx.ch>
:toc:
:sectnums:
:imagesdir: ./pics
:icons: font
ifdef::env-github[]
:tip-caption: :bulb:
:note-caption: :information_source:
:important-caption: :heavy_exclamation_mark:
:caution-caption: :fire:
:warning-caption: :warning:
endif::[]

[[Introduction]]
== Introduction

The main users of SciPaMaTo-Core maintain the data in SciPaMaTo-Core, which is only accessible through VPN or in the internal network. A separate application SciPaMaTo-Public exposes parts of papers eligible for public access over the internet. SciPaMaTo-Public maintains its data in a dedicated database. Potentially both the application and the database may be running on a dedicated server, e.g. in a DMZ. SciPaMaTo-Public has know access or knowledge of SciPaMaTo-Core at all, thus limiting potential damage in case of a security breach.

SciPaMaTo-Core on the other hand offers the functionality of pushing (parts of) papers eligible for public access into the public database. The synchronization is implemented as a spring-batch module.

It is planned that Papers maintained in SciPaMaTo-Core go through a workflow with different states. The synchronization will only pick up papers in a particular state and push them into SciPaMaTo-Public. Currently the workflow is not implemented yet, so all papers are eligible for being sent to SciPaMaTo-Public. However, only a selected subset of fields is synchronized into SciPaMaTo-Public.


[[Synchronizing]]
== Synchronizing the data

Click on the menu entry `Synchronization`

image::core_synchronization_menu.png[Menu Synchronization]

SciPaMaTo opens a new page with a single button `Synchronize`. If you click it, the synchronization starts (you'll see a spinner during the synchronization). SciPaMaTo will provide some information about the synchronization steps in the end.