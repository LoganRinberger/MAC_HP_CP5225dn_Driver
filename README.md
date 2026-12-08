# MAC_HP_CP5225dn_Driver
Mac compatible .ppd file for Tahoe OS and up for the HP CP5225 printer. Allows for color printing and proper A17 format printing for newspaper.
[HP_CP5225dn_macOS_Tahoe_Setup.md](https://github.com/user-attachments/files/36056784/HP_CP5225dn_macOS_Tahoe_Setup.md)
# HP Color LaserJet CP5225dn on macOS Tahoe 26.6.2

This document records the full process used to get an **HP Color LaserJet Professional CP5225dn** working on an Apple Silicon Mac running **macOS Tahoe 26.6.2** with:

- Color printing
- 11×17 / Tabloid paper
- Duplex printing
- HP Jetdirect / Socket networking
- No installation of the old Intel-only HP driver package

## Background

The printer was reachable at:

```text
10.11.11.157
```

The built-in macOS drivers did not provide everything needed:

- **Generic PostScript Printer** printed in color, but 11×17 / Tabloid sizing was incorrect.
- **Generic PCL Laser Printer** handled 11×17 correctly, but printed only in black and white.

The solution was to use the original HP CP5220-series PPD from Apple's legacy HP printer package, then remove the old Intel-only HP software dependencies from the PPD.

---

# 1. Download Apple's Legacy HP Printer Driver Package

Download the legacy HP printer driver package from Apple:

https://support.apple.com/en-euro/106385

The package used was:

```text
HP Printer Drivers v5.1.1 for OS X
```

Do **not** run the old installer on macOS Tahoe.

Instead, mount/open the downloaded package so the installer volume appears in Finder.

In this case, the mounted package was located at:

```text
/Volumes/HP_PrinterSupportManual/HewlettPackardPrinterDrivers.pkg
```

---

# 2. Extract the Legacy Driver Package

Remove any previous extraction folder:

```bash
rm -rf ~/Desktop/HPDriverExtract
```

Expand the Apple installer package:

```bash
pkgutil --expand-full \
"/Volumes/HP_PrinterSupportManual/HewlettPackardPrinterDrivers.pkg" \
~/Desktop/HPDriverExtract
```

---

# 3. Find the CP5220 / CP5225 Driver Files

Search the extracted package for CP5220-series files:

```bash
find ~/Desktop/HPDriverExtract -iname "*CP522*" 2>/dev/null
```

The important files found were:

```text
HP Color LaserJet CP5220d Series.gz
HP Color LaserJet CP5220 Series.gz
```

The duplex-capable PPD was located at:

```text
~/Desktop/HPDriverExtract/HewlettPackardPrinterDrivers.pkg/Payload/Library/Printers/PPDs/Contents/Resources/HP Color LaserJet CP5220d Series.gz
```

The package also contained the printer icon and older HP support components.

---

# 4. Copy and Decompress the CP5220d PPD

Copy the compressed PPD to the Desktop:

```bash
cp \
"/Users/logan.rinberger/Desktop/HPDriverExtract/HewlettPackardPrinterDrivers.pkg/Payload/Library/Printers/PPDs/Contents/Resources/HP Color LaserJet CP5220d Series.gz" \
~/Desktop/
```

Decompress it while keeping the original `.gz` file:

```bash
gunzip -k ~/Desktop/"HP Color LaserJet CP5220d Series.gz"
```

Rename the decompressed file so it has a `.ppd` extension:

```bash
mv \
~/Desktop/"HP Color LaserJet CP5220d Series" \
~/Desktop/"HP Color LaserJet CP5220d Series.ppd"
```

---

# 5. Test the Original PPD

Run:

```bash
cupstestppd ~/Desktop/"HP Color LaserJet CP5220d Series.ppd"
```

The PPD failed validation because it referenced older HP support files such as:

```text
hpPostProcessing.bundle
hpPostScriptPDE.plugin
sRGB_A.icc
CMYK_A.icc
Gray_A.icc
HP Color LaserJet CP5220d Series.icns
```

This showed that the original PPD expected the full legacy HP driver package to be installed.

---

# 6. Check the Mac's CPU Architecture

Run:

```bash
uname -m
```

The result was:

```text
arm64
```

This confirmed the Mac was using Apple Silicon.

---

# 7. Check the Old HP Filter Architecture

Run:

```bash
file \
"/Users/logan.rinberger/Desktop/HPDriverExtract/HewlettPackardPrinterDrivers.pkg/Payload/Library/Printers/hp/filter/hpPostProcessing.bundle/Contents/MacOS/hpPostProcessing"
```

The result was:

```text
Mach-O 64-bit executable x86_64
```

Because the HP filter was Intel-only and the Mac was Apple Silicon, the old HP executable components were **not installed**.

---

# 8. Verify the PPD Really Supports the CP5225dn

Check the model, color, and color space:

```bash
grep -iE '^\*(ModelName|NickName|Product|ColorDevice|DefaultColorSpace)' \
~/Desktop/"HP Color LaserJet CP5220d Series.ppd"
```

Important results included:

```text
*Product: "(HP Color LaserJet CP5225dn)"
*ModelName: "HP Color LaserJet CP5220 Series"
*NickName: "HP Color LaserJet CP5220 Series with Duplexer"
*ColorDevice: True
*DefaultColorSpace: CMYK
```

This confirmed that the CP5220d-series PPD explicitly supports the **HP Color LaserJet CP5225dn**.

---

# 9. Verify 11×17 / Tabloid Support

Run:

```bash
grep -iE '^\*(PageSize|PageRegion|PaperDimension|ImageableArea).*Tabloid' \
~/Desktop/"HP Color LaserJet CP5220d Series.ppd"
```

The important output was:

```text
*PageSize Tabloid/11x17:
*PageRegion Tabloid/11x17:
*ImageableArea Tabloid/11x17: "12.00 12.00 779.76 1211.76"
*PaperDimension Tabloid/11x17: "792 1224"
```

`792 × 1224` PostScript points equals exactly **11 × 17 inches**.

---

# 10. Verify Duplex Support

Run:

```bash
grep -iE 'Duplex|DuplexUnit' \
~/Desktop/"HP Color LaserJet CP5220d Series.ppd" | head -30
```

The PPD identified itself as:

```text
HP Color LaserJet CP5220 Series with Duplexer
```

and contained duplex configuration options.

---

# 11. Find the Old HP Dependencies Inside the PPD

Run:

```bash
grep -nE 'cupsFilter|APDialogExtension|APPrinterIconPath|cupsICCProfile|APPrinterUtilityPath' \
~/Desktop/"HP Color LaserJet CP5220d Series.ppd"
```

The important lines were:

```text
*APDialogExtension: "/Library/Printers/hp/PDEs/hpPostScriptPDE.plugin"
*cupsFilter: "application/vnd.cups-postscript 0 /Library/Printers/hp/filter/hpPostProcessing.bundle/Contents/MacOS/hpPostProcessing"
*cupsICCProfile RGB../sRGB Matching Profile: "/Library/Printers/hp/Profiles/sRGB_A.icc"
*cupsICCProfile CMYK../CMYK Matching Profile: "/Library/Printers/hp/Profiles/CMYK_A.icc"
*cupsICCProfile Gray../Gray Matching Profile: "/Library/Printers/hp/Profiles/Gray_A.icc"
*APPrinterIconPath: "/Library/Printers/hp/Icons/HP Color LaserJet CP5220d Series.icns"
```

These were the dependencies that needed to be disabled for the Apple Silicon setup.

---

# 12. Create a Cleaned Apple Silicon PPD

Create a new copy of the PPD while commenting out the old HP executable/plugin/profile/icon references:

```bash
awk '
/^\*APDialogExtension:/ {
    print "*% Disabled for Apple Silicon Tahoe: " substr($0,2)
    next
}
/^\*cupsFilter:/ {
    print "*% Disabled for Apple Silicon Tahoe: " substr($0,2)
    next
}
/^\*cupsICCProfile/ {
    print "*% Disabled for Apple Silicon Tahoe: " substr($0,2)
    next
}
/^\*APPrinterIconPath:/ {
    print "*% Disabled for Apple Silicon Tahoe: " substr($0,2)
    next
}
{
    print
}
' ~/Desktop/"HP Color LaserJet CP5220d Series.ppd" \
> ~/Desktop/"HP CP5225dn Tahoe.ppd"
```

This created:

```text
~/Desktop/HP CP5225dn Tahoe.ppd
```

The original PPD remained unchanged.

---

# 13. Verify the Old Dependencies Were Disabled

Run:

```bash
grep -nE 'APDialogExtension|cupsFilter|cupsICCProfile|APPrinterIconPath' \
~/Desktop/"HP CP5225dn Tahoe.ppd"
```

The affected lines should now begin with:

```text
*% Disabled for Apple Silicon Tahoe:
```

---

# 14. Verify the Important Printer Settings Were Preserved

Check model and color support:

```bash
grep -iE '^\*(Product|ModelName|NickName|ColorDevice|DefaultColorSpace)' \
~/Desktop/"HP CP5225dn Tahoe.ppd"
```

Check Tabloid support:

```bash
grep -iE '^\*(PageSize|PageRegion|PaperDimension|ImageableArea).*Tabloid' \
~/Desktop/"HP CP5225dn Tahoe.ppd"
```

The CP5225dn, CMYK color support, and 11×17 / Tabloid definitions should still be present.

---

# 15. Test the Cleaned PPD

Run:

```bash
cupstestppd ~/Desktop/"HP CP5225dn Tahoe.ppd"
```

The old missing HP component errors disappeared.

The remaining errors were only translation-string validation errors such as:

```text
Missing "da" translation string for option ParamCustomHPwmTextMessage
Missing "de" translation string for option ParamCustomHPwmTextMessage
...
```

There were also harmless paper-name warnings such as:

```text
WARN Size "305x430mm" should be the Adobe standard name "RA3".
WARN Size "320x450mm" should be the Adobe standard name "SRA3".
```

These did not affect the printer's color, Tabloid, or duplex definitions.

---

# 16. Add the Printer Through CUPS

An attempt to use `sudo lpadmin` failed because the user account was not in the sudoers file.

The printer was therefore added without `sudo`.

Run:

```bash
lpadmin -p HP_CP5225dn_Tahoe \
-E \
-v socket://10.11.11.157 \
-P ~/Desktop/"HP CP5225dn Tahoe.ppd"
```

CUPS returned:

```text
Printer drivers are deprecated and will stop working in a future version of CUPS.
```

This is a warning, not a failure.

---

# 17. Verify the Printer Queue

Check that the printer exists:

```bash
lpstat -p HP_CP5225dn_Tahoe
```

Expected result:

```text
printer HP_CP5225dn_Tahoe is idle.
```

Check the connection:

```bash
lpstat -v HP_CP5225dn_Tahoe
```

Result:

```text
device for HP_CP5225dn_Tahoe: socket://10.11.11.157
```

This confirmed that the printer queue was using HP Jetdirect / Socket to communicate with the CP5225dn.

---

# 18. Verify 11×17, Duplex, and Color Options

Run:

```bash
lpoptions -p HP_CP5225dn_Tahoe -l | \
grep -Ei 'PageSize|Tabloid|11x17|Duplex|Color'
```

The important results included:

```text
PageSize/Page Size: Letter Legal Executive FanFoldGermanLegal *Tabloid ...
Duplex/Two-Sided: *None DuplexNoTumble DuplexTumble
HPTextRGB/RGB Color: *sRGB ImageOptimization Adobe VividSRGB None
HPGraphicsRGB/RGB Color: *sRGB ImageOptimization Adobe VividSRGB None
HPPhotoRGB/RGB Color: *sRGB ImageOptimization Adobe VividSRGB None
CMAndResolution/Print Color as Gray: *CMYKImageRET3600 Gray600x600dpi
```

This confirmed that CUPS recognized:

- Tabloid / 11×17
- Automatic duplex
- RGB color controls
- CMYK color printing

---

# 19. Test Printing

Open an 11×17 document or PDF in Preview.

Select:

```text
Printer: HP_CP5225dn_Tahoe
Paper Size: Tabloid / 11×17
Scale: 100% / Actual Size
Color: Enabled / CMYK
Two-Sided: Off for the first test
Paper Source: Auto Select
```

Print one test page.

Once confirmed, duplex printing can also be tested.

---

# Final Configuration

```text
Printer: HP Color LaserJet Professional CP5225dn
Printer IP: 10.11.11.157
Queue Name: HP_CP5225dn_Tahoe
Protocol: HP Jetdirect / Socket
Connection: socket://10.11.11.157
Driver: Modified HP Color LaserJet CP5220d Series PPD
Mac Architecture: Apple Silicon / arm64
macOS: Tahoe 26.6.2
```

## What This Accomplished

The setup restored the CP5225dn's original printer capabilities on modern macOS without installing the obsolete Intel HP driver package.

The resulting queue exposes:

- Color printing
- Correct 11×17 / Tabloid geometry
- Duplex printing
- A3 and other supported paper sizes
- HP media types and PostScript options

The legacy HP Intel executable components were left uninstalled.
