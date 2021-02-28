# WLNPlayer Design

## Overview

WLNPlayer (Wireless Live Nativity Player) is the software and hardware system which runs the soundtracks played at each scene of FCC's live nativity.

At a high level, the system provides the following features:
* *modularity*: Each scene has a module (roughly the size of a briefcase) which runs that scene and contains all the hardware needed to be triggered to start playing by an actor, play the soundtrack, and amplify the sound sufficiently. The modules are identical in functionality (except for scene-specific settings which can be modified as needed, e.g. volume level, which sound file to play) and have standardized external connectors. This means in the case of a module failure, a spare module can be quickly put in place.
* *centralized control*: The modules communicate via a wireless mesh network with a central server. The central server provides a central point at which all the modules status can be viewed and they can be controlled.
* *distributed control*: In addition, each module can be controlled individually by a person standing at or near that module (via Bluetooth from a cell phone).
* *theft deterrence*: Modules are in secure cases attached to scenes in order to lessen the risk of theft.
* *minimal wiring*: At each scene, the only wiring needed are wires to the speakers (also located at the same scene), and a power connection. This reduces the amount of trenching that has to be done each year.

## Components

Broadly speaking, WLNPlayer consists of the following components:

* *central server*: The central server is a web app (backend and frontend) running on a commodity computer (no special hardware design is needed here). There is only a single central server in WLNPlayer.
* *modules*: The modules are the pieces that go at each scene. Each module consists of an enclosure, the hardware (an Arduino board plus accessories to support playing sound and wireless communications), and the software running on the Arduino.
* *smartphone app*: When performing local control of a module via Bluetooth, a smartphone app is used to communicate directly with the module. As with the central server, there is no special hardware design we have to do here.

## Design Detail: Central Server

The central server consists of:
* the backend: a webapp which exposes an API for use by user interfaces (e.g. the frontend, but also perhaps a smartphone app) combined with a server process that handles communications with the modules via a Zigbee mesh network.
* the frontend: a user interface written using the TBD (Angular?) framework

### Backend

The backend consists of:
* a webapp written in Python, using the Flask framework, which exposes a REST interface. The REST interface is the API by which user interfaces, such as the frontend, can control the modules.
* a communication server (likely written in Python, but TBD) which facilitates communication between the webapp and the modules
* a Redis database and command queue which is the means of transferring data and commands between the webapp and communication server

** TODO STOPPED HERE**

## TODO/unorganized after here

### rough outline of this doc
* overview
* components high-level
* component details
  * central server
    * backend
      * comms w/ modules, message structures, etc
    * frontend
  * modules
    * hardware
    * software
  * smartphone app
* repo structure

### misc ideas
* bluetooth local control
* module settings backed up on central server; when replacing a module, can push down config from central server
* better to do something like a simple .wav file on the modules instead of MP3 (maybe reduce hardware cost?)
* do we want some sort of onboard controls in the modules so that a person can control them locally without even a cellphone?
* battery option?