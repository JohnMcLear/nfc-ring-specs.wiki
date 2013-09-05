# Overview
On 1000 rings 10 random rings should be tested.  We should be able to open a box of 1000 rings and pick out 10 random ones, we should not let the factory select which rings we test.  Each ring should have a tag or label so we know the order number, size, required inlay cover color and ring type.

# Rings should be tested for:
* Ability to be read on different devices
* Tested against a Spectrum Analyzer (to detect 13.56Mhz)
* Tested 3 times according to our Database
* Visual inspection
* Water resistance

# What equipment does the tester need?
* Spectrum Analyzer - IE http://www.sdr-kits.net/Webshop/products.php?72&cPath=5
* A ring size gauge - IE http://www.ebay.co.uk/itm/Silver-Metal-Ring-Sizer-Stick-Gauge-Sizing-Mandrel-Finger-Measure-Standard-Tool-/281136544976?pt=UK_Jewellery_Watches_JewelleryBoxes_Supplies_CA&hash=item41750b3cd0
* Water pressure creator machine - IE http://www.ebay.co.uk/itm/High-Quality-Watch-Waterproof-Tester-Meter-Tool-6ATM-Water-Resistance-of-Case-/281123542111?pt=UK_Jewellery_Watches_WatchAccessories_SpareParts_SM&hash=item417444d45f
* Digital calipers - IE http://www.ebay.co.uk/itm/DIGITAL-CALIPER-GAUGE-VERNIER-CARBON-FIBER-COMPOSITES-LCD-CALIPER-MEASURING-TOOL-/360693071858?pt=UK_Measuring_Tools_Levels&hash=item53fafb7ff2
* The NFC Ring Sweet Spot Testing Machine - http://www.youtube.com/watch?v=WYHmERbewWA

# Instructions for how to do each test (In order)
## Visual inspection
* Check for Scratches and / or unexpected blemishes.
* Check the inlay cover fills the entire inlay cover space.
* Check the ring type matches the order requirements by comparing the ring against the order sheet
* Check the ring metal matches the order requirements by comparing the ring against the order sheet
* Check the ring inlay covers match the order requirements by comparing the ring against the order sheet
* Check the ring size matches the order requirements by comparing the ring against the order sheet and using the ring size gauge to ensure the ring center is positioned in the correct place.
* Using the digital calipers Check the ring matches the specifications at https://github.com/JohnMcLear/nfc-ring-specs

## Tested 3 times according to our Database
* Write the URL testUID.nfcring.com to a tag or ring then load the app and read the tag.  This will tell you if the ring has been tested 3 times during production.

## Ability to be read on different devices
* Hold Ring up to a Samsung S4, if the ring works successfully it has passed
* Place The Ring on Readability testing machine with phone and review count, it should be 10+.  This test will take several minutes to complete.

## Tested against a Spectrum Analyzer (to detect ~13.56Mhz)
* Turn on the spectrum Analyzer, place the ring on the testing probe.  check that the ring resonates at about 13.56Mhz.  Deviation of +-0.4 should be okay.

## Water resistance
* Test the ring on a phone to ensure you can read it, place the ring in the pressure testing machine and load up to 2 Bars.  Remove the ring from the testing machine and attempt to read the ring using the S4.   If you can read ring, it has passed.