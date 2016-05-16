# Robot

Welcome to the wiki!

## Overview

This is my long running hobby. Goals:

* practice computer vision
* learn about SLAM
* remember how to do inertial navigation
* play with some machine learning

## Goals

Robot:

* has a simple personality
* can sense world around it
   * recognize certain people
   * nearby objects
   * floor (so it doesn't fall down stairs)
* can sense itself
   * hunger (power)
   * orientation 
* can navigate from one location to another
   * determine how far it has traveled 
   * builds a map of where it has been
* can interact with a person
   * listen/talk
   * lights/LCD colors mean different things

## Quick Start

This software is composed of individual programs (processes) that perform specific functions. They are tied together through a series of publish and subscribe messaging queues which use ZeroMQ (a serverless message system).

The robot software is broken up into individual processes (python scripts) and they can be run from the command line. The script `robot.py` (**needs updating**) is a script to launch all processes and get the robot going in one fell swoop.
