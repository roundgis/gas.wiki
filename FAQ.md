System FAQ
===========

1. General
   1. What is GAS?
      * GAS is a greenhouse automatics engine. It contains numerous functions which are used to manage greenhouse, planting and monitoring. see [System Description](https://github.com/roundgis/gas/wiki/System-Description) for detail.

   2. Why Should I use?
      * [System Advantage](https://github.com/roundgis/gas/wiki/System-Advantage)
  
   3. How long will you maintain the system and How often do you update the system?
      * as long as possible :) Technically We operate a LTS policy to all systems we have. The duration is case by case but usually it is no less than 36 months. We release new version irregularly. You might check [Release Notes](https://github.com/roundgis/gas/wiki/Release-Notes) for more info.

2. Installation
      * Hardware Installation (On Site)
        
        We(roundgis) take care about the on-site installation. On-site installation consists of following steps:
        * survey 
        * determine the number of used sensors
        * start installation
        * network configuration 
        * system configuration
        * final testing

        On-site installation usually take a few hours.

      * Software Installation
        
        GAS  adopts the modern web technology so there is no need to install anything except a modern web browser. Modern web browser herein stands for Internet Explorer (10.0+), Firefox and Google Chrome. UIs have been carefully tested on Google Chrome. We recommend Google Chrome due to its speed and stability.


3. Usage
      * What version of GAS should I use?
         
         GAS has two versions: a7 and a10. a7 is the first version, cloud based and has been used by many Asia clients. a10 is the next generation solution, wireless based and supports offline use.

      * What will happen if network is broken when switch is on?
        
        For a7 there are two cases:
          1. Duration of switch on > 4 minutes. Switch will be off automatically after 4 minutes. 
          2. Duration of switch on <= 4 minutes. Switch will be off when time is up.
          In summary: switches won't be on forever.

        For a10, due to it can run without internet, so there is no effect.

      * Is system functional after network offline?

          a7 requires full functional network, so it won't work. a10 doesn't require internet.
        
        