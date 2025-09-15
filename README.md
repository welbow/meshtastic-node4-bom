# Welbow's Meshtastic Node4 BOM

Links below. Pictures, maybe someday later.

## Design notes

* This node is not optimized beyond the selection of the RAK node. I selected the antenna based on recommendations on Meshtastic's website. A better antenna may be available.
* The battery chosen had a 2.54mm pitch connector. I had to crimp on a 2.0mm pitch connector for the RAK battery connection.
* This node does not have GPS or wi-fi capabilities. I may investigate adding wi-fi later.
* The box is way big for this project. I didn't mind since it gave me more room to work in. The manufacturer has various size boxes.
* I did not use the included LoRA antenna with the RAK node. I did use the BLE antenna included with the RAK.

## Parts

* [Namunanee Outdoor Electrical Junction Box, ABS Water Resistant Enclosure with Internal Mounting Panel & Hinged Cover (13" H* 9.2" L* 5.6" W)](https://www.amazon.com/dp/B0BVW2DMHY)
* [5W Solar Panels for Security Camera, Solar Panel with Micro USB & USB-C Port for DC 5V Outdoor Rechargeable Battery Camera, IP65 Waterproof, 360° Adjustable Security Mount, 9.8ft Cable（1PC)](https://www.amazon.com/dp/B0CN5NDQ3F)
* [RAKwireless WisBlock Meshtastic Starter Kit US915 Base RAK19007 + Core RAK4631](https://www.amazon.com/dp/B0CHKZJK9C)
* [MakerHawk 3.7V 8000mAh LiPo Battery Rechargeable 1S 3C 126090 Lithium Polymer Batteries with Dual Protection Board, Micro JST 2.54 Connector Plug for GPS Drone Multiple Device (1 Pack)](https://www.amazon.com/dp/B0D94813LY?ref=ppx_yo2ov_dt_b_fed_asin_title) - **NOTE: This battery had the wrong JST connector on it. I had to cut it and crimp on another connector**
* [wlaniot N Type Female Pigtail Cable (6" RG178 for PCI WiFi Card Wireless Router Gateway External Antenna etc.](https://www.amazon.com/dp/B08ZYK5SL9)
* [ALFA Network AOA-915-5ACM 5 dbi Omni Outdoor 915MHz 802.11ah Mini Antenna for LoRa HaLow Application](https://www.amazon.com/dp/B08H8J6ZV6)

## Tools

* Dremel rotary tool with a cutting wheel - I used this to cut the panel inside the enclosure into a 1/4 size so I could center-mount it in the box making it easier to get to the screws.
* [SOMELINE Crimp Tool Connector Kit, JST-PH 2.0mm/JST-XH 2.5mm/Du Pont 2.54mm Connector Set, 30 Types of Connectors, 32-20 AWG Ratcheting Crimper for Du pont,JST Series,KF2510,Molex,TE Series](https://www.amazon.com/dp/B0CKSJPVZF) - included new connector for the battery. Make sure that you do not allow the bare ends on the battery wires to touch.
* [IRONANT Step Drill Bits, 5PCS HSS Titanium Step Drill Bit Set, 50 Sizes High Speed Steel Step Bits for Metal with Aluminum Case](https://www.amazon.com/dp/B09GXP5WSH) - I used this to cut the antenna hole. I used a 7/8" hole, which was a tad wiggly. I'd reccommend 5/8" first, and going slowly from there.
* [GE Advanced Silicone Caulk for Window & Door, Clear, 2.8 fl oz Tube, 1 Pack - 100% Waterproof Silicone Sealant, 5X Stronger Adhesion, Freeze & Sun Proof](https://www.amazon.com/dp/B0C9VT9KD2) - I used caulk around the antenna connector for additional weatherproofing beyond the small gasket on the antenna connector.
