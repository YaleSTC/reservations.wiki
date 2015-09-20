### This guide will walk you through the process of deploying Reservations using [Capistrano](http://capistranorb.com/). The deployment scripts are intended to be as general as possible but have been written for use with Yale ITS and have *not* been extensively tested. Any feedback or help is always appreciated!

---

# Overview
This script is designed to allow for stable deployment of Reservations onto a **local** server. In other words, it's meant to be called from the application server, *not* from the development machine.