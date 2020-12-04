I use [WLED](https://github.com/Aircoookie/WLED) for a number of projects around my home to provide me with fun and interactive lighting. Unlike Hue lights where the colour is fixed, WLED works with addressable LED lights and allows you to control each LED individually. The light effects are really great fun especially for holidays.  

Don't forget to take a look at any [issues related to WLED](https://github.com/jcallaghan/home-assistant-config/issues?q=wled+label%3A%22integration%3A+wled%22+sort%3Aupdated-desc).

# Devices
| Device | Firmware | MQTT Group | Board  | LED | PSU | 
|--------|----------|------------|--------|-----|-----|
| Wine Barrel (WLED_Wine_Barrel) | 0.11.0 | wled/Dining_Room | [ESP32 Dev Wroom](https://www.amazon.co.uk/gp/product/B07DQFG46V) | [WS2812B, Black, Unprotected, 16.4FT 300 LEDs](https://www.amazon.co.uk/gp/product/B0744C1ZMG) | [5V 50W 10A](https://www.amazon.co.uk/gp/product/B07P7FGKN6/) | 
| Wine Bottle (WLED_Wine_Bottle)| 0.11.0 | wled/Dining_Room | [ESP32 Dev Wroom](https://www.amazon.co.uk/gp/product/B07DQFG46V) | [WS2812B, Black, Unprotected, 16.4FT off-cut 144 LEDs](https://www.amazon.co.uk/gp/product/B0744C1ZMG) | [5V 400W 80A](https://www.amazon.co.uk/gp/product/B01JLYWC3I/) |
| Corks | | | | |
| Florence Drift Wood | 0.11.0 | wled/Florence_Drift_Wood | [ESP32 Dev Wroom](https://www.amazon.co.uk/gp/product/B07DQFG46V) | [WS2812B, Black, Unprotected, 16.4FT 230 LEDs](https://www.amazon.co.uk/gp/product/B0744C1ZMG) | [5V 50W 10A](https://www.amazon.co.uk/gp/product/B07P7FGKN6/) |
| Florence Underbed Lights | 0.11.0 | wled/Florence_Underbed | [ESP32 Dev Wroom](https://www.amazon.co.uk/gp/product/B07DQFG46V) | [WS2812B, Black, Unprotected, 16.4FT 215 LEDs](https://www.amazon.co.uk/gp/product/B0744C1ZMG) | Shared with Driftwood |
| Florence Rewards Star | 0.11.0 | wled/Florence_Rewards_Star | [ESP32 Dev Wroom](https://www.amazon.co.uk/gp/product/B07DQFG46V) | [.](.) | 5V wall plug |
| Christmas Tree | | | | |

^ add segments and MQTT group/topic to above table.
I'm using [0.11.0](https://github.com/Aircoookie/WLED/releases/tag/v0.11.0) on all my devices.
Pin D2 on ESP32 and D4 on ESP2866

# Projects
* [Wine barrel](https://github.com/jcallaghan/home-assistant-config/issues/186)
* [Florence's Driftwood](https://github.com/jcallaghan/home-assistant-config/issues/185)
* [Wine bottle with notifications](https://github.com/jcallaghan/home-assistant-config/issues/150)
* [WLED Remote](https://github.com/jcallaghan/home-assistant-config/issues/187)
* [Reward star](https://github.com/jcallaghan/home-assistant-config/issues/0)
* Bar (TBC)
* Office desk (TBC)

# FAQ
* If you want to start the preset cycle on boot, go to LED settings and tick "Save current preset cycle configuration as boot default" OR change the preset that is used when WLED boots.

# Other information
* [Dr Zzs - WLED Master](https://www.youtube.com/channel/UC7G4tLa4Kt6A9e3hJ-HO8ng/search?query=wled)
* [Dr Zzs WLED examples on GitHub](https://github.com/Snipercaine/WLED-HomeAssistant)
* [WLED YouTube](https://www.youtube.com/channel/UCHS8O5XQiLAxC_1XX4o4dDQ)
* [Which firmware should I use?](https://github.com/Aircoookie/WLED/wiki/Install-WLED-binary#what-binary-should-i-use)
* [Pre-Assembled/Pre-Made boards from QuinLED](https://quinled.info/2020/02/11/quinled-dig-uno-pre-assembled-available/)