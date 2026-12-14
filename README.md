These are just the config files for my ESPHome devices within Home Assistant.

My philosophy with Home Automation is: 
1. anything you automate should still be able to work when the hub (if any) is down (i.e. a lightswitch should still be a lightswitch even if the hub is offline), and
2. everything that can be should be completely isolated from the internet for security (you're not worth the trouble of getting to if you're air-gapped)

While these early prototypes tend to need wifi to do things like bluetooth proxy room presence, the vast majority of my projects rely on Z-Wave and Zigbee protocols to ensure they're satisfying principle 2. As such the SeeedStudio Xiao C6 has quickly become my new favorite board to work with as it supports Zigbee in addition to wifi (and bluetooth).
