[IoTivity]: https://wiki.iotivity.org/
[Build]: https://wiki.iotivity.org/build_for_your_system
[IoTivity-node]: https://github.com/intel/iotivity-node
[NetDisco]: https://github.com/home-assistant/netdisco
[Simulator]: https://wiki.iotivity.org/iotivity_tool_guide#iotivity_simulator
**Note** This is work in progress.

This is an outline of useful material to review with a new team member.

## Project Overview
**Client Organization**: TBD
Description:

The mission statement for Open Peer Power:

> As power pro-sumers and concerned citizens, we wish to contribute our knowledge and talents in software systems development and the power industry to advancing the transformation of energy management and power grids to a more sustainable, resilient, environmentally friendly and equitable basis.

**Client representative**: TBD
	
## System Overview
  * TBD
  * User roles
    * TBD

## System Architecture
  * TBD.
  * Significant gems / services
   TBD
## Environments
  * Github
    * project repo ( https://github.com/AgileVentures/OPP_tracker )
    * home gateway code repo ( https://github.com/AgileVentures/OPP_gateway )
    * Tracker repo (issues, plus ERD) ( https://github.com/AgileVentures/OPP_tracker )
      * Usually viewed via Waffle ( https://waffle.io/AgileVentures/OPP_tracker )

## Status
  * MVP features:  TBD

## Demos
  * TBD

## Standing up the dev environment
  * [Build] the IoTivity framework.
  * Install the [IoTivity-node] Javascript API.
  * Install the [NetDisco] library.
  * Install the IoTivity [Simulator].  This enables systems development without the physical IoT devices.

**Note** Requires a Linux machine with internet access. 

## Team process
  * Scrum meeting - TBD
  * Slack channels
    * #open_peer_power
    * #general - scrum/standup notifications
    * #standup_notifications - scrum/standup notifications
  * PP as needed (someone is stuck, needs more orientation, etc.)

## Recommended steps to get oriented
1. Review [Agile Ventures project](https://www.agileventures.org/projects/open-peer-power) pages, especially
  * 'About' description
  * Documents > Project overview
  * Documents > System Behavior and Design see the project wiki (Github)
2. Review the [IoTivity][IoTivity] website.
3. Stand up the application on your machine
  * Review the code directories to get a feel for where everything is.
  * Scan some code - app code, javascript, cucumber, rspec
  * Review DB schema (to get a feel - no need to absorb detail)
4. Attend standups - see "Team process" above for times and notification channels (Slack)
5. On Slack, private message your github user name (not password) to responsible person - you will be added as a "collaborator" to our Github repo
6. Review stories on [Waffle](https://waffle.io/AgileVentures/OPP_tracker) to find stories of interest, and discuss with the team