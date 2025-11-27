# Paperless-ngx Community Wiki (Consolidated)

This file consolidates the community-maintained GitHub Wiki pages into a single markdown document for convenience. For the latest updates, visit https://github.com/paperless-ngx/paperless-ngx/wiki or the official docs at https://docs.paperless-ngx.com.

---

## Table of contents
- Home
- Lists
  - Related Projects
  - Hardware & Software Scanner
- Setup Help
  - Reverse Proxies
  - Security Tools
  - Email OAuth Apps
- Examples
  - Pre-Consume Scripts
  - Post-Consume Scripts
- Platform-Specific Troubleshooting
- Using and Generating ASN Barcodes
- v3 Ideas List

---

## Home

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github.com/paperless-ngx/paperless-ngx/blob/main/resources/logo/web/png/White%20logo%20-%20no%20background.png" width="50%">
  <source media="(prefers-color-scheme: light)" srcset="https://github.com/paperless-ngx/paperless-ngx/raw/main/resources/logo/web/png/Black%20logo%20-%20no%20background.png" width="50%">
  <img src="https://github.com/paperless-ngx/paperless-ngx/raw/main/resources/logo/web/png/Black%20logo%20-%20no%20background.png" width="50%">
</picture>
</p>

Welcome to the **Paperless-ngx Wiki**!<br>
These pages serve as a repository for user-generated & community-maintained information about using Paperless-ngx with other software, scanner options, related tools, etc.

The official documentation for Paperless-ngx is available at https://docs.paperless-ngx.com.
---

## Lists

### Related Projects

[Mobile & Desktop Apps](#mobile--desktop-apps) | [API Clients](#api-clients) | [Monitoring](#monitoring) | [Add-Ons](#add-ons) | [Scripts](#scripts) | [Hosting Providers](#hosting-providers)

# Mobile & Desktop Apps

Paperless has been around for a while now, and people have built tools that interact with it.

_Please note that the current Paperless-ngx team does not explicitly endorse, support or contribute to any of the projects / tools listed here._

If you're one of them, please reach out and we can add your project to the list or you can update this wiki yourself. Current projects include:

- **Mobile**
  - [Paperless Mobile](https://github.com/astubenbord/paperless-mobile): <kbd>Android</kbd> by [Anton Stubenbord](https://github.com/astubenbord)<br>
    A modern, feature rich app for Paperless-ngx.
  - [Paperless Share](https://github.com/qcasey/paperless_share): <kbd>Android</kbd> by [Quinn Casey](https://github.com/qcasey)<br>
    Share any files from your application with Paperless-ngx. Very simple, but works with all mobile scanning apps that allow you to share scanned documents.
  - [QuickScan](https://www.quickscanapp.com): <kbd>iOS</kbd> by [iSolid apps](https://isolid.be/)<br>
    Free, feature-rich app, that supports scanning directly into Paperless.
  - [Scan4Paperless](https://apps.apple.com/us/app/scan4paperless/id1629964055): <kbd>iOS</kbd> by Christian Hofmann<br>
    Scanning & feeding your Paperless instance made easy.

  See also the Wiki page about recommended [mobile scanner apps](https://github.com/paperless-ngx/paperless-ngx/wiki/Scanner-&-Software-Recommendations#mobile-phone-software).

- **Desktop**
  - [Scan to Paperless](https://github.com/sbrunner/scan-to-paperless): <kbd>Python</kbd> by [Stéphane Brunner](https://github.com/sbrunner)<br>
    Scan and prepare (crop, deskew, OCR, ...) your documents for use in Paperless-ngx.
  - [PaperlessUploader](https://github.com/Walfrosch92/PaperlessUploader_by_Walfrosch92): <kbd>Python</kbd> by [Walfrosch92](https://github.com/Walfrosch92)<br>
   Upload documents to your self-hosted [Paperless-ngx](https://github.com/paperless-ngx/paperless-ngx) via right-click (Windows) or by dropping files onto the Dock (macOS)
  - [Paperless-Scannner](https://github.com/nfons/Paperless-Scanner): <kbd>Python</kbd> by: [nfons](https://github.com/nfons)<br> Scan client that can scan from your scanner and upload directly to paperless instance.
- **Cross-Device**
  - [Paperparrot](https://github.com/LeoKlaus/Paperparrot): <kbd>macOS/iOS/iPadOS</kbd> by [Leo Wehrfritz](https://github.com/LeoKlaus)<br>
    A native Swift/SwiftUI client. Works offline and supports network scanners.
  - [Swift Paperless](https://github.com/paulgessinger/swift-paperless): <kbd>iOS/iPadOS</kbd> by [Paul Gessinger](https://github.com/paulgessinger)<br>
    Native app for interacting with a Paperless-ngx installation to manage documents.
  - [Less Paper](https://apps.apple.com/app/apple-store/id6464425056): <kbd>macOS/iOS/iPadOS</kbd> by [AptumTek](https://aptumtek.com/)<br>
    Yet another native iOS app for paperless-ngx (supporting forward-auth like Authelia or Authentik).

<details>
<summary>Former Projects</summary><br>

- **Mobile**
  - [~~Paperless App~~](https://github.com/bauerj/paperless_app): <kbd>Android</kbd> by [Johann Bauer](https://github.com/bauerj)<br>
    A mobile application for Paperless-ngx.
- **Desktop**
  - [~~Paperless Desktop~~](https://github.com/thomasbrueggemann/paperless-desktop): <kbd>macOS</kbd> by [Thomas Brüggemann](https://github.com/thomasbrueggemann)<br>
    macOS app that uses the paperless API to manage your document scans.
</details>

# API Clients

- [Paperless Mobile](https://github.com/astubenbord/paperless-mobile/): <kbd>Dart</kbd> by [Anton Stubenbord](https://github.com/astubenbord)<br>
    Uses its own API client.
- [Paperhooks](https://github.com/hansmi/paperhooks/): <kbd>Go</kbd> by [Michael Hanselmann](https://github.com/hansmi)<br>
    Toolkit for writing consumption hooks, includes a REST API client.
- [PyPaperless](https://github.com/tb1337/paperless-api): <kbd>Python</kbd> by [Tobias Schulz](https://github.com/tb1337)<br>
    Asynchronous wrapper for the REST API.
- [Paperless-ngx CLI](https://github.com/marcelbrueckner/paperless-ngx-cli): <kbd>Python</kbd> by [Marcel Brückner](https://github.com/marcelbrueckner)<br>
    A command-line interface for Paperless-ngx.
- [paperless-rs](https://github.com/boul2gom/paperless-rs): <kbd>Rust</kbd> by [boul2gom](https://github.com/boul2gom)<br>
    An asynchronous library for the Paperless-ngx document manager.
- [Paperless-ngx Document Data Exporter (dde)](https://github.com/dast5022/paperless-dde): <kbd>VBA</kbd> by [dast5022](https://github.com/dast5022/)<br>
    A template for Microsoft Excel to export document data to Excel via REST API.
- [Paperless Export API](https://github.com/McTristan/ExportPaperless): <kbd>C#</kbd> by [Sandro Lange](https://github.com/McTristan/)<br>
    A .NET 8 based Web API to access the Paperless-ngx API and export documents and metadata into a .zip-file containing an Excel file with all the metadata and the corresponding .pdf files.

# Monitoring

- [prometheus-paperless-exporter](https://github.com/hansmi/prometheus-paperless-exporter): <kbd>Go</kbd> by [Michael Hanselmann](https://github.com/hansmi)<br>
    A [Prometheus](https://prometheus.io/) metrics exporter. Uses the REST API.

# Add-Ons

- [Paperless Mailservice](https://github.com/carlosz1986/paperless-mailservice): <kbd>Go</kbd> by [carlosz1986](https://github.com/carlosz1986)<br>
    Sends custom tagged documents to one or more defined email addresses (different rulesets possible).
- [paperless-gpt](https://github.com/icereed/paperless-gpt): <kbd>Go</kbd> by [icereed](https://github.com/icereed)<br>
    A tool designed to generate accurate and meaningful document titles and tags for Paperless-ngx using Large Language Models (LLMs).
- [paperless-ai](https://github.com/clusterzx/paperless-ai): <kbd>JavaScript/NodeJS</kbd> by [Clusterzx](https://github.com/clusterzx)<br>
    An automated document analyzer for Paperless-ngx using OpenAI API to automatically analyze and tag your documents and add correspondents.
- [paperless-mcp](https://github.com/nloui/paperless-mcp): <kbd>JavaScript/NodeJS</kbd> by [Nick Loui](https://github.com/nloui)<br>
   Allows for interacting with Paperless-ngx using AI clients, such as Claude Desktop, through MCP (Model Context Protocol).
- [paperless-mcp (TypeScript fork)](https://github.com/baruchiro/paperless-mcp): <kbd>TypeScript/NodeJS</kbd> by [Baruch Odem](https://github.com/baruchiro)<br>
   A community-driven fork of nloui’s MCP server, fully open source and migrated to TypeScript. Enables AI clients (like Claude Desktop) to manage Paperless-ngx via MCP, with a focus on extensibility and community contributions.
- [paperless-nextcloud-sync](https://github.com/Flo-R1der/paperless-nextcloud-sync): <kbd>bash</kbd> by [Florian Frei](https://github.com/Flo-R1der)<br>
   Real-time synchronization from Paperless-ngx to Nextcloud (or any other WebDAV location, like ownCloud or OpenCloud).

# Scripts

- [Paperless Scripts Collection](https://github.com/marcelbrueckner/paperless.sh): <kbd>Shell</kbd> <kbd>Python</kbd> by [Marcel Brückner](https://github.com/marcelbrueckner) & Others<br>
    A community-sourced collection of (not only) Shell scripts around Paperless-ngx.
- [paperless-ngx-postprocessor](https://github.com/jgillula/paperless-ngx-postprocessor): <kbd>Python</kbd> by [Jeremy Gillula](https://github.com/jgillula)<br>
    A powerful and customizable postprocessing script to automatically set titles, ASNs, and created dates based on data extracted from the contents of your documents.
- [Paperless ASN List Exporter](https://github.com/jimmy-ck/paperless-asn-list): <kbd>Python</kbd> by [Christopher](https://github.com/jimmy-ck)<br>
    Python script that fetches documents within a specified ASN range via API from Paperless-ngx, optionally group them by custom fields (e.g., "StorageBox"), and export the results to tab-separated CSV files.
- [paperless-tsa](https://github.com/Butanal/paperless-tsa): <kbd>Shell</kbd> by [Butanal](https://github.com/Butanal)<br>
    Post-consume script for paperless-ngx, allowing to automatically timestamp uploaded documents against an RFC 3161 timestamping authority (TSA).

# Hosting Providers

_As noted above, the Paperless-ngx team does not explicitly verify or endorse any of the products listed here.  
List in alphabetical order_

- [Cloudron](https://www.cloudron.io/store/com.paperlessng.cloudronapp.html)
- [DigitizerSpace](https://www.digitizerspace.com/solutions/paperless)
- [Elestio](https://elest.io/open-source/paperless-ngx)
- [Paperless-home](https://paperless-home.com)
- [Paperless-Hosting.de](https://paperless-hosting.de)
### Hardware & Software Scanner

[Hardware Scanner](#physical-scanners) | [Scan Apps](#mobile-phone-software) | [Scan to API](#api-scanning-setup)

# Scanner recommendations

Paperless operates by watching a folder for new files so doesn’t care what scanner you use, but sometimes finding a scanner that will write to an FTP, NFS, or SMB server can be difficult. This page is here to help you find one that works right for you based on recommendations from other Paperless users.

## Physical scanners

Brand | Model | FTP | SFTP | NFS | SMB | SMTP | API<sub><sup>[[1]](#fnote1)</sup></sub> | Recommended By |
--- | --- | --- | --- | --- | --- | --- | --- | --- |
Brother | [ADS-1000W](https://www.brother-usa.com/products/ads1000w) | yes  |   |   |   |   |  | [CitizenStile](https://github.com/CitizenStile) [ytzelf](https://github.com/ytzelf) 
Brother | [ADS-1200](https://www.brother-usa.com/products/ads1200) |  yes |  yes | yes  |  yes | yes  |  yes  | [christf](https://github.com/christf) linux, push-to-scan, FTP/SFTP/NFS/SMB/SMTP/api-upload via brscan-skey & script, see https://github.com/paperless-ngx/paperless-ngx/discussions/3946
Brother | [ADS-1500W](https://www.brother-usa.com/products/ads1500w) | yes |   |   | yes | yes |   | [danielquinn](https://github.com/danielquinn)
Brother | [ADS-1600W](https://www.brother-usa.com/products/ads1600w) | yes |   |   | yes | yes |   | [holzhannes](https://github.com/holzhannes)
Brother | [ADS-1700W](https://www.brother-usa.com/products/ads1700w) | yes | yes |   | yes | yes |   | [holzhannes](https://github.com/holzhannes)
Brother | [ADS-1800W](https://www.brother-usa.com/products/ads1800w) | yes | yes |   | yes | yes |   | [ghmax](https://github.com/ghmax)
Brother | [ADS-2400N](https://www.brother-usa.com/products/ads2400n) | yes | yes |   | yes | yes |   | [oliboehm](https://github.com/oliboehm)
Brother | [ADS-2600We](https://support.brother.com/g/b/producttop.aspx?c=gb&lang=en&prod=ads2600we_eu_as_cn) | yes | yes |   | yes | yes |   | [nodecentral](https://github.com/nodecentral)
Brother | [ADS-2700W](https://www.brother-usa.com/products/ads2700w) | yes | yes |   | yes | yes |   | [ajfriesen](https://github.com/ajfriesen)
Brother | [ADS-2800W](https://www.brother-usa.com/products/ads2800w) | yes | yes |   | yes | yes |   | [philpagel](https://github.com/philpagel)
Brother | [ADS-3300W](https://www.brother-usa.com/products/ads3300w) | yes | yes |   | yes | yes |   | [bcthebc](https://github.com/bcthebc)
Brother | [ADS-4300N](https://www.brother-usa.com/products/ads4300n) | yes | yes |   | yes | yes |   | [derlucas](https://github.com/derlucas)
Brother | [ADS-4700W](https://www.brother-usa.com/products/ads4700w) | yes | yes |   | yes | yes |   | [ocelotsloth](https://github.com/ocelotsloth)
Brother | [MFC-J5330DW](https://www.brother-usa.com/products/mfcj5330dw) | yes | yes |   | yes | yes  |   | [fanuch](https://github.com/fanuch)
Brother | [MFC-J5740DW](https://www.brother.de/drucker/tintenstrahldrucker/mfc-j5740dw) | yes | yes | | yes | yes | | foosinn |
Brother | [MFC-J5910DW](https://www.brother.co.uk/printers/inkjet-printers/mfcj5910dw) | yes |   |   |   |   |   | [bmsleight](https://github.com/bmsleight)
Brother | [MFC-J6920DW](https://www.brother.ca/en/p/MFCJ6920DW) | yes |   |   | yes |   |   | sayael
Brother | [MFC-J6930DW](https://www.brother.ca/en/p/MFCJ6930DW) | yes |   |   |   |   |   | [ayounggun](https://github.com/ayounggun)
Brother | [MFC-L2750DW](https://www.brother.de/drucker/laserdrucker/mfc-l2750dw) | yes |   |   | yes | yes |   | [muued](https://github.com/muued)
Brother | [MFC-L2860DW](https://store.brother.co.uk/catalogs/brotheruk/devices/laser/mfc/mfcl3740cdwe) | yes |   |   |  | yes |   | [m-ober](https://github.com/m-ober)
Brother | [MFC-L3740CDW](https://www.brother-usa.com/products/mfcl3740cdw) | yes |   |   | yes | yes |   | [essys](https://github.com/essys)
Brother | [MFC-L5850DW](https://www.brother-usa.com/products/mfcl5850dw) | yes |   |   |   | yes |   | [holzhannes](https://github.com/holzhannes)
Brother | [MFC-L8690CDW](https://www.brother.de/support/mfc-l8690cdw)| yes |   |   | yes |   |   | [toertsche](https://github.com/toertsche)
Brother | [MFC-5890CN](https://www.brother-usa.com/products/mfc5890cn) | yes |   |   |   | yes |   | [huettenwirt](https://github.com/huettenwirt)
Brother | [MFC-8950DW](https://www.brother-usa.com/products/mfc8950dw) | yes |   |   | yes | yes |   | [philpagel](https://github.com/philpagel)
Brother | [MFC-9140CDN](https://www.brother.co.uk/printers/laser-printers/mfc9140cdn) | yes |   |   | yes |   |   | [Obidose](https://github.com/obidose)
Brother | [MFC-9142CDN](https://www.brother.co.uk/printers/laser-printers/mfc9140cdn) | yes |   |   | yes |   |   | [REOLDEV](https://github.com/REOLDEV)
Brother | [DCP-L3510CDW](https://www.brother.co.uk/printers/laser-printers/dcp-l3510cdw) | yes |   |   | yes | yes |   | [puralpha](https://github.com/puralpha)
Brother | [DCP-9020CDW](https://store.brother.de/catalogs/brothergermany/geraete/laser/dcp/dcp9020cdw) | yes |   |   | yes | yes |   | [silaskreuze2008](https://github.com/silaskreuze2008)
Canon | [Maxify MB 5350](https://www.canon.de/printers/inkjet/maxify/maxify_mb5350/specification.html) |   |   |   | yes<sub>[[2]](#fnote2)</sub> | yes |   | [eingemaischt](https://github.com/eingemaischt)
Canon | [Maxify MB 5150](https://www.canon.co.uk/printers/inkjet/maxify/maxify_mb5150_series/) |   |   |   | yes<sub>[[2]](#fnote2) [[3]](#fnote3)</sub> | yes |   | [mhelff](https://github.com/mhelff)
Canon | [MF633C/635C](https://www.canon.de/business-printers-and-faxes/i-sensys-mf630-series/specifications/) | yes |   |   | yes | yes |   | [Skram-de](https://github.com/Skram-de)
Canon | [MF645Cx](https://store.canon.de/canon-i-sensys-mf645cx-4-in-1-farblaser-multifunktionssystem/3102C026/) | yes |   |   | yes | yes |   | [gruessung](https://github.com/gruessung)
Canon | [MF754CDW](https://store.canon.de/canon-i-sensys-mf754cdw-farblaser-multifunktionssystem/5455C020/) |  |   |   | yes | |   | [lordleicester](https://github.com/lordleicester)
Doxie | [Q2](https://www.getdoxie.com/product/doxie-q/) |   |   |   |   |   | yes<sup>[[4]](#fnote4)</sup> | [Unkn0wnCat](https://github.com/Unkn0wnCat)
Epson | [ES-580W](https://epson.com/Support/Scanners/ES-Series/Epson-WorkForce-ES-580W/s/SPT_B11B258201) | yes  |   |   | yes | yes |   | [fignew](https://github.com/fignew)
Epson | [ES-C380W](https://epson.com/Support/Scanners/ES-Series/Epson-ES-C380W/s/SPT_B11B269201) | yes |   |   | yes | yes |   | [viktor-c](https://github.com/viktor-c)
Epson | [WF-7710DWF](https://www.epson.de/en/products/printers/inkjet-printers/for-home/workforce-wf-7710dwf) | yes |   |   | yes |   |   | [Skylinar](https://github.com/Skylinar)
Epson | [WF-3640](https://epson.com/Support/Printers/All-In-Ones/WorkForce-Series/Epson-WorkForce-WF-3640/s/SPT_C11CD16201) | yes |   |   | yes | yes |   | [xbmcnut](https://github.com/xbmcnut)
Epson | [WF-4830](https://www.epson.co.uk/en_GB/support/sc/epson-workforce-pro-wf-4830dtwf/s/s1831) | yes |   |   | yes |   |   | [Tomlawesome](https://github.com/tomlawesome)
Epson | [WF-4833](https://epson.com/For-Work/Printers/Inkjet/WorkForce-Pro-WF-4833-All-in-One-Printer/p/C11CJ05202) | yes |   | yes | yes |   |   | [Silycr](https://github.com/silycr)
Epson | [WP-4595](https://www.epson.co.uk/en_GB/support/sc/epson-wp-4595dnf/s/s1064) | yes |   |   | yes | yes |   | [RunnerLexico](https://github.com/RunnerLexico)
Epson | [WF-7840](https://epson.com/For-Work/Printers/Inkjet/WorkForce-Pro-WF-7840-Wireless-Wide-format-All-in-One-Printer/p/C11CH67201) | yes |   | yes | yes |   |   | [Silycr](https://github.com/silycr)
Fujitsu | [ix500](http://www.fujitsu.com/us/products/computing/peripheral/scanners/scansnap/ix500/) | yes |   |   |   |   |   | [eonist](https://github.com/eonist)
Fujitsu | [N1800](https://www.fujitsu.com/global/products/computing/peripheral/scanners/fi/discontinued/n1800/) | yes |   |   | yes | yes |   | [thiemo](https://github.com/thiemo)
Fujitsu | [S1300i](https://www.fujitsu.com/global/products/computing/peripheral/scanners/soho/s1300i/) | yes |   |   | yes |   |   | [jonaswinkler](https://github.com/jonaswinkler)
HP | [MFP M277 dw](https://support.hp.com/us-en/drivers/selfservice/hp-color-laserjet-mfp-m277-series/7089945/model/7089949) | |   |   | yes | yes |  | [glassbox_sco](https://github.com/glassbox_sco)
Lexmark | [MB2442adwe](https://www.lexmark.com/en_us/printer/11844/Lexmark-MB2442adwe) | yes |   |   | yes | yes  |   | [tooomm](https://github.com/tooomm)
| Kyocera | [ECOSYS m6526cdn](https://www.kyoceradocumentsolutions.de/de/support/downloads.name-L2RlL2RlL21mcC9FQ09TWVNNNjUyNkNETg==.html) | yes | | | yes | yes | | [randrej](https://github.com/randrej) |
| PFU Limited /Fujitsu/Ricoh | [ScanSnap iX1600](https://www.pfu-us.ricoh.com/scanners/scansnap/iX1600) | no  | no   | no  | yes <sup>[[5]](#fnote5)</sup> | sort of <sup>[[6]](#fnote6)</sup>  | no                | [jerodg](https://github.com/jerodg) |

[<a name="fnote1">1</a>]: _Scanners with API Integration allow to push scanned documents directly to Paperless API, sometimes referred to as Webhook or Document POST, see [API Scanning Setup](https://github.com/paperless-ngx/paperless-ngx/wiki/Scanner-&-Software-Recommendations#api-scanning-setup)._

[<a name="fnote2">2</a>]: _Canon Multi Function Printers show strange behavior over SMB. They close and reopen the file after every page. It’s recommended to tune the polling and inotify configuration values for your scanner. The scanner timeout is 3 minutes, so 180 is a good starting point._

[<a name="fnote3">3</a>]: _Older Canon MFPs like the MB5150 can only scan to SMBv1 shares. This is now no longer available or disabled by default in most modern OS and NAS systems. To still use these devices without compromising you main storage by enabling SMB v1 either use a smb proxy like [scan-to-smb1](https://github.com/jan-di/scan-to-smb1) or a dedicated smb v1 docker image like [maxify-smbv1](https://github.com/mhelff/maxify-smbv1)._

[<a name="fnote4">4</a>]: _Doxie Q2: The caveat is that support will not be provided at all (as it's unsupported feature by them), and it may disappear in a firmware update. HTTPS is also not implemented on the device despite what the UI may get you to believe. They have not plans on finishing the webhook feature according to Paul S aka CEO of Doxie & Co due to no demand to do so. CANNOT recommend as a result. - samip5/kryptonian_

[<a name="fnote5">5</a>]: _Requires Firmware ```0P00``` and ScanSnap Home ```v2.12.0``` or newer (25July2023). See [Network Requirements](https://www.pfu.ricoh.com/imaging/downloads/manual/scansnap_help/en/pc/topic/ope_basic_networkfolder.html) and [Firmware Changelog](https://www.pfu.ricoh.com/global/scanners/scansnap/dl/firmware/ix1600.html)._

[<a name="fnote6">6</a>]: _Can prepare an email for use with a desktop email application or requires signing up for a free ScanSnap cloud account and is limited to 300 emails/month; not explicitely SMTP or IMAP compatable._



## Mobile phone software

You can use your phone to “scan” documents. The regular camera app will work, but may have too low contrast for OCR to work well. Apps specifically for scanning are recommended.

| Name                                                                                                                     | OS                                                                                                                                                                 | FTP | NFS | SMB | SMTP | WebDAV | Paperless API          | Custom HTTP Headers | Recommended By                                    |
| ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ | :-: | :-: | :-: | :--: | :----: | ---------------------- | :-----------------: | ------------------------------------------------- |
| [Genius Scan](https://www.thegrizzlylabs.com/genius-scan)                                                                | [Android](https://play.google.com/store/apps/details?id=com.thegrizzlylabs.geniusscan.free), [iOS](https://apps.apple.com/app/genius-scan-pdf-scanner/id377672876) | ✓   |     | ✓   | ✓    | ✓      |                        |                     | [hannahswain](https://github.com/hannahswain)     |   
| [Less Paper](https://apps.apple.com/app/less-paper/id6464425056)                                                         | [iOS](https://apps.apple.com/app/less-paper/id6464425056)                                                                                                          |     |     |     |      |        | ✓ (user/pass)          |                     | [mirisbowring](https://github.com/mirisbowring)   |
| [Microsoft Lens](https://support.microsoft.com/en-us/office/microsoft-lens-for-ios-fbdca5f4-1b1b-4391-a931-dc1c2582397b) | [Android](https://play.google.com/store/apps/details?id=com.microsoft.office.officelens), [iOS](https://apps.apple.com/app/microsoft-lens-pdf-scanner/id975925059) |     |     |     |      |        |                        |                     | [jonaswinkler](https://github.com/jonaswinkler)   |
| [OpenScan](https://github.com/Ethereal-Developers-Inc/OpenScan)                                                          | [Android](https://play.google.com/store/apps/details?id=com.ethereal.openscan)                                                                                     |     |     |     |      |        |                        |                     | [benjaminfrank](https://github.com/benjaminfrank) |
| [Paperparrot](https://paperparrot.me)                                                                                    | [iOS](https://apps.apple.com/app/paperparrot/id1663665267)                                                                                                         |     |     |     |      |        | ✓ (user/pass or token) | ✓                   | [thiemo](https://github.com/thiemo)               |
| [QuickScan](https://www.quickscanapp.com)                                                                                | [iOS](https://apps.apple.com/app/quickscan-scanner-text-ocr/id1513790291)                                                                                          |     |     | ✓   |      | ✓      | ✓ (user/pass or token) |                     | [holzhannes](https://github.com/holzhannes)       |
| [Scanly](https://apps.apple.com/app/scanly-pdf-scanner/id6744536164)                                                     | [iOS](https://apps.apple.com/app/scanly-pdf-scanner/id6744536164)                                                                                                  |     |     |     |      |        | ✓ (token)              |                     | [adamgolczak](https://github.com/adamgolczak)     |
| [Swift Paperless](https://github.com/paulgessinger/swift-paperless)                                                      | [iOS](https://apps.apple.com/app/swift-paperless/id6448698521)                                                                                                     |     |     |     |      |        | ✓ (user/pass or token) | ✓                   | [benonymity](https://github.com/benonymity)       |

On **Android**, you can use these applications in combination with one of the [Paperless-ngx compatible apps](https://github.com/paperless-ngx/paperless-ngx/wiki/Related-Projects) to “Share” the documents produced by these scanner apps with Paperless.

On **iOS**, you can share the scanned documents via iOS Sharing to e.g. mail, WebDav or FTP apps to make them available in Paperless. Apple's Files app support connecting to network shares as well.
There is also an **iOS Shortcut** that allows you to directly upload text, PDF and image documents available [here](https://www.icloud.com/shortcuts/dab4224978ff48ad8bacf1e224529324). Please note, the shortcut only works for documents downloaded to iCloud / the device, in other words not directly from a URL.

Apps with **Paperless API** support can upload documents directly to Paperless without another application, just by providing the URL and credentials.

# API Scanning Setup

This sections contains information on how to set up scanners to post directly to [Paperless API](https://docs.paperless-ngx.com/api/#api-file-uploads).

## Doxie Q2

This part assumes your Doxie is connected to WiFi and you know its IP.

1. Open your Doxie web UI by navigating to its IP address
2. Navigate to Options -> Webhook
3. Set the URL to `http://[your-paperless-ngx-instance]/api/documents/post_document/` (HTTPS is not supported)
4. Set the File Parameter Name to `document`
5. Add the username and password to the respective fields (Consider creating a user just for your Doxie) and click Submit at the bottom of the page

Congrats, you can now scan directly from your Doxie to your Paperless-ngx instance!
---

## Setup Help

### Reverse Proxies

[Nginx](#nginx) | [Nginx Proxy Manager](#nginx-proxy-manager-npm) | [Apache](#apache) | [Caddy](#caddy) | [Traefik](#traefik) 

If you want to expose paperless to the internet, you should hide it
behind a reverse proxy with SSL enabled. The officially supported method is Nginx.

If you get a `CSRF verification failed` error upon login, your compose or .env file is missing a valid [PAPERLESS_URL](https://docs.paperless-ngx.com/configuration/#PAPERLESS_URL) value.

# Nginx

In addition to the usual configuration for SSL, the following
configuration is required for paperless to operate:

```nginx
http {

    # Adjust as required. This is the maximum size for file uploads.
    # The default value 1M might be a little too small.
    client_max_body_size 10M;

    server {

        location / {

            # Adjust host and port as required. 
            # For docker you need to use the docker network 172.17.0.1:8000 instead of localhost
            proxy_pass http://localhost:8000;

            # These configuration options are required for WebSockets to work.
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection "upgrade";

            proxy_redirect off;
            proxy_set_header Host $host:$server_port;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Host $server_name;
            proxy_set_header X-Forwarded-Proto $scheme;
            add_header Referrer-Policy "strict-origin-when-cross-origin";
        }
    }
}
```

The `PAPERLESS_URL` configuration variable is also required when using a
reverse proxy; consider setting `PAPERLESS_USE_X_FORWARD_HOST=true`,  `PAPERLESS_USE_X_FORWARD_PORT=true` and `PAPERLESS_PROXY_SSL_HEADER='["HTTP_X_FORWARDED_PROTO", "https"]'`. Please refer to the [hosting and security](https://docs.paperless-ngx.com/configuration/#hosting-and-security) docs.

When using a domain subpath (e.g. `/paperless`), you need to set `PAPERLESS_FORCE_SCRIPT_NAME=/paperless` and ensure the proxy_pass setup strips that prefix:
```
        ...
        location /paperless/ {

            # Adjust host and port as required.
            proxy_pass http://localhost:8000;
        ...
```

Also read
[this](https://channels.readthedocs.io/en/stable/deploying.html#nginx-supervisor-ubuntu),
towards the end of the section.

Some have found adding the P3P header (`add_header P3P 'CP=""';` see [#817](https://github.com/paperless-ngx/paperless-ngx/issues/817)) works; only [IE and Edge](https://en.wikipedia.org/wiki/P3P) support it.

Also make sure to enable `Websocket Support` in nginx, see https://github.com/paperless-ngx/paperless-ngx/discussions/10762#discussioncomment-14299568.

# Nginx Proxy Manager (NPM)
In NPM create a new proxy host and enable websockets support:

<img width="545" height="647" alt="grafik" src="https://github.com/user-attachments/assets/de807b45-27d4-438f-96d2-9163bed9a658" />

Then under the SSL tab select your certificate and enable "Force SSL". All other options are optional:

<img width="547" height="371" alt="grafik" src="https://github.com/user-attachments/assets/4d4891f5-339b-4a64-b313-29e28b95ebd0" />

Nginx Proxy Manager uses a timeout of 90s by default. This is fine for loading the webpage but will cut the websocket connection if there are no updates for 90s. To prevent that, the following 2 lines can be added under the Custom Nginx Configuration Tab (settings icon):
```nginx
proxy_send_timeout 600m;  
proxy_read_timeout 600m;
```
Both values can be adjusted. `600m` means that NPM will hold the websocket connection open for 600 minutes.
<img width="546" height="459" alt="grafik" src="https://github.com/user-attachments/assets/f62d2f0f-5bbf-497a-9d94-0650fa10a35c" />

# Apache

Below is an example of an apache2 conf file that you may customize to fit your environment and needs.

```apache
    DEFINE local_url 127.0.0.1
    DEFINE local_port 8000
    DEFINE url_prefix paperless
    DEFINE public_url ${url_prefix}.my.domain
    DEFINE email ${url_prefix}@my.domain
    ServerTokens Prod
    SSLStaplingCache "shmcb:${APACHE_LOG_DIR}/stapling-cache(150000)"
    SSLSessionCache "shmcb:${APACHE_LOG_DIR}/ssl_scache(512000)"
    SSLSessionCacheTimeout 300
### If you have Google's Mod PageSpeed, disable it ###
#    ModPagespeed Off
<VirtualHost *:80>
    ServerName ${public_url}
    DocumentRoot /var/www/html
    ServerAdmin ${email}
    ErrorLog ${APACHE_LOG_DIR}/${url_prefix}.error.log
    CustomLog ${APACHE_LOG_DIR}/${url_prefix}.access.log combined
    RewriteEngine On
    RewriteCond %{REQUEST_URI} !^/\.well\-known/acme\-challenge/
    RewriteRule ^(.*)$ https://%{HTTP_HOST}$1 [R=301,L]
</VirtualHost>
<VirtualHost *:443>
    ServerName ${public_url}
    DocumentRoot /var/www/html
    ServerAdmin ${email}
    ErrorLog ${APACHE_LOG_DIR}/${url_prefix}.error.log
    CustomLog ${APACHE_LOG_DIR}/${url_prefix}.access.log combined
    SSLEngine On
    SSLCertificateFile /etc/letsencrypt/live/my.domain/fullchain.pem
    SSLCertificateKeyFile /etc/letsencrypt/live/my.domain/privkey.pem
### Forbid the http1.0 protocol ###
    Protocols h2 http/1.1
    Timeout 360
    ProxyRequests Off
    ProxyPreserveHost On
    ProxyTimeout 600
    ProxyReceiveBufferSize 4096
    SSLProxyEngine On
    RequestHeader set Front-End-Https "On"
    ServerSignature Off
    SSLCompression Off
    SSLUseStapling On
    SSLStaplingResponderTimeout 5
    SSLStaplingReturnResponderErrors Off
    SSLSessionTickets Off
    RequestHeader set X-Forwarded-Proto 'https' env=HTTPS
    Header always set Strict-Transport-Security "max-age=15552000; preload"
    Header always set X-Content-Type-Options nosniff
    Header always set X-Robots-Tag none
    Header always set X-XSS-Protection "1; mode=block"
    Header always set X-Frame-Options "SAMEORIGIN"
    Header always set Referrer-Policy "strict-origin-when-cross-origin"
    RequestHeader set X-Real-IP %{REMOTE_ADDR}s
### Lax CSP and will not score the best on Mozilla Observatory or other platforms alike, but won't need to be updated with version changes ###
    Header always set Content-Security-Policy "default-src 'none'; base-uri 'self'; font-src 'self' data: ${public_url}; media-src 'self' blob: data: https: ${public_url}; script-src 'self' 'unsafe-inline' ${public_url}; style-src 'self' 'unsafe-inline' ${public_url}; img-src 'self' data: blob: https: ${public_url}; worker-src * blob:; frame-src 'self' https://${public_url}; connect-src 'self' wss: https: ${public_url}; form-action 'self'; frame-ancestors 'self' https://${public_url} https://my.domain https://*.my.domain; manifest-src 'self'; object-src 'self' https://${public_url}"
    Header always set Permissions-Policy 'geolocation=(self "https://${public_url}"), midi=(self "https://${public_url}"), sync-xhr=(self "https://${public_url}"), microphone=(self "https://${public_url}"), camera=(self "https://${public_url}"), magnetometer=(self "https://${public_url}"), gyroscope=(self "https://${public_url}"), fullscreen=(self "https://${public_url}"), payment=(self "https://${public_url}")'
    SSLHonorCipherOrder Off
### Use next two for very secure connections ###
    SSLCipherSuite ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:DHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384
    SSLProtocol All -SSLv2 -SSLv3 -TLSv1 -TLSv1.1
### Use next two for secure connections and support more endpoints ###
    #SSLCipherSuite EECDH+AESGCM:EDH+AESGCM:AES256+EECDH:AES256+EDH:ECDHE-RSA-AES128-GCM-SHA384:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA128:DHE-RSA-AES128-GCM-SHA384:DHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES128-GCM-SHA128:ECDHE-RSA-AES128-SHA384:ECDHE-RSA-AES128-SHA128:ECDHE-RSA-AES128-SHA:ECDHE-RSA-AES128-SHA:DHE-RSA-AES128-SHA128:DHE-RSA-AES128-SHA128:DHE-RSA-AES128-SHA:DHE-RSA-AES128-SHA:ECDHE-RSA-DES-CBC3-SHA:EDH-RSA-DES-CBC3-SHA:AES128-GCM-SHA384:AES128-GCM-SHA128:AES128-SHA128:AES128-SHA128:AES128-SHA:AES128-SHA:DES-CBC3-SHA:HIGH:!aNULL:!eNULL:!EXPORT:!DES:!MD5:!PSK:!RC4
    #SSLProtocol All -SSLv2 -SSLv3 -TLSv1 -TLSv1.1
### Actually proxy the traffic and really the only important part ###
    AllowEncodedSlashes On
    RewriteEngine On
    SetEnvIf Cookie "(^|;\ *)csrftoken=([^;\ ]+)" csrftoken=$2
    RequestHeader set  X-CSRFToken "%{csrftoken}e"
### Proxy Websockets Section 1 (works for me) ###
    RewriteCond %{HTTP:UPGRADE} ^WebSocket$ [NC]
    RewriteCond %{HTTP:CONNECTION} Upgrade$ [NC]
    RewriteRule ^/?(.*) "ws://${local_url}:${local_port}/$1" [P,L]
### Proxy Websockets Section 2 (untested) ###
    #RewriteCond %{HTTP:UPGRADE} =websocket [NC]
    #RewriteRule ^/ws/(.*) ws://${local_url}:${local_port}/ws/$1 [P,L]
### Proxy everything else ###
    ProxyPass / http://${local_url}:${local_port}/ connectiontimeout=6 timeout=60
    ProxyPassReverse / http://${local_url}:${local_port}/
### If Docker and/or Paperless-NGX server is down but webserver is up, show error page ###
    ErrorDocument 503 '<!DOCTYPE html>\n<html xml:lang="en" lang="en" dir="ltr" prefix="og: http://ogp.me/ns#">\n<meta http-equiv="refresh" content="15" />\n<head id="head">\n<meta http-equiv="X-UA-Compatible" content="IE=edge"/>\n<title>Offline</title>\n<style>html{width:100%}body{background-color:#a6a6a6;text-align:center;font-family:Helvetica,Tahoma}</style>\n</head>\n<body>\n<h1>${public_url}</h1>\n<p>Appears to be offline... will try again every 15 seconds.<br><br>Nothing happening? Contact the <a href="mailto:${email}" target="_blank">admin</a>.</p>\n</body>\n</html>'
</VirtualHost>
```

# Caddy

Below is a simple example Caddy configuration running on same host

```
:80 {
    reverse_proxy http://localhost:8000 {
        header_down Referrer-Policy "strict-origin-when-cross-origin"
    }
}
```

Below is a more in-depth, although not comprehensive, Caddy configuration running on different host compatible with [Caddy+CloudflareDNS](https://github.com/silycr/caddy-cloudflaredns)


```
# Global Options Block
{
}

#### Reusable Snippets
(common) {
        tls youremailaddress@host.com {
                dns cloudflare {env.CLOUDFLARE_API_TOKEN}
        }
        header {
        # Enable HSTS
                Strict-Transport-Security "max-age=31536000; includeSubdomains"
                X-XSS-Protection 0
        # Prevent browsers from incorrectly detecting non-scripts as scripts and MIME type sniffing
                X-Content-Type-Options nosniff
                -Server
        # Enable cross-site filter (XSS) and tell browser to block detected attacks
                X-Frame-Options "ALLOW-FROM *.example.domain"
                Permissions-Policy "geolocation=(self  *.example.domain), microphone=(), interest-cohort=()"
                        import content-security-general
        }
}
#### Content Security Snippets
(content-security-general) { # Default setup
        # Disable unsafe inline/eval and plugins, only load scripts and stylesheets from same origin, fonts from google,
        #   and images from same origin and imgur. Sites should aim for policies like this.
        Content-Security-Policy "frame-ancestors  *.example.domain"
        #"default-src 'self'; style-src 'self'; script-src 'self'; font-src 'self'; img-src 'self'; form-action 'self'; connect-src 'self'; frame-ancestors 'none';"
        #default-src 'none'; font-src https://fonts.gstatic.com; img-src 'self' https://i.imgur.com; object-src 'none'; script-src 'self'; style-src 'self'
}
(content-security-basic) { # Most basic setup
        # Disable unsafe inline/eval, only load resources from same origin except also allow images from imgur
        # Also disables the execution of plugins
        Content-Security-Policy default-src 'self'; img-src 'self' https://i.imgur.com; object-src 'none'
}
(content-security-api) { # API
        # Disable the loading of any resources and disable framing, recommended for APIs to use
        Content-Security-Policy default-src 'none'; frame-ancestors 'none'
}
#### Sites

paperless.ProxiedExample.domain {
        import common
        reverse_proxy https://paperless.HostExample.domain {
                header_up Host {http.reverse_proxy.upstream.hostport}
        }
}
```

# Traefik

Below is an example Traefik configuration you would add to the webserver container.
- Make sure you replace `traefik_proxy` with the name of your own reverse proxy network.
- Change the hostname to your own.
- Adjust the entrypoints if needed. Usually `websecure`, some people have it setup as `https`.

```
    labels:
      - "traefik.enable=true"
      - "traefik.docker.network=traefik_proxy"
      - "traefik.http.routers.paperless.rule=Host(`paperless.example.com`)"
      - "traefik.http.routers.paperless.entrypoints=websecure"
      - "traefik.http.routers.paperless.tls=true"
      - "traefik.http.routers.paperless.tls.certresolver=letsencrypt"
      - "traefik.http.services.paperless.loadbalancer.server.port=8000"
```

### Security Tools

[Crowdsec](#crowdsec) | [Fail2ban](#fail2ban)


# Crowdsec
> [Crowdsec](https://www.crowdsec.net/) is a crowdsourced intrusion detection and prevention system (IDS/IPS) that will detect suspicious login activity and ban IP addresses. These bans result from both a) local detection of e.g. brute-force login attempts based on the Paperless-ngx log files and b) the real-time community feed of aggressive IPs (IPs that show malicious activity within the Crowdsec user community, will be added to this list).

1. Install the [Paperless-ngx collection](https://hub.crowdsec.net/author/andreasbrett/collections/paperless-ngx) via Crowdsec's `cscli` tool.

    `sudo cscli collections install andreasbrett/paperless-ngx`

2. Point Crowdsec to your Paperless-ngx logfile

    Edit `/etc/crowdsec/acquis.yaml` with your preferred text editor and add a section pointing to the location of your Paperless-ngx log. If you have set up Paperless-ngx as a Docker container the log file will reside within the volume you configured. The absolute path for Docker volumes should be `/var/lib/docker/volumes/...`.

    ```
    ---
    filenames:
        - /var/lib/docker/volumes/paperless_data/_data/log/paperless.log
    labels:
    type: Paperless-ngx
    ```

3. Reload Crowdsec configuration

    `sudo systemctl reload crowdsec`


# Fail2ban
> [Fail2ban](https://github.com/fail2ban/fail2ban) is a powerful tool for securing your server by monitoring log files for suspicious activity and banning IP addresses that exhibit malicious behavior.

1. Create the Fail2ban Jail

    The first step is to create a fail2ban jail configuration file for Paperless. Open your preferred text editor and create a new file named `paperless.conf` in the `/etc/fail2ban/jail.d/` directory.

    Add the following contents to the file:

    ```bash
    [paperless]
    enabled  = true
    maxretry = 5
    filter   = paperless
    logpath  = /var/lib/docker/volumes/paperless_data/_data/log/paperless.log 
    chain    = DOCKER-USER
    port     = 8000
    [paperless_proxy]
    enabled  = true
    maxretry = 5
    filter   = paperless
    logpath  = /var/lib/docker/volumes/paperless_data/_data/log/paperless.log
    port     = http,https
    ```

    If the Paperless Docker volumes are located to a different location (`/var/lib/docker/volumes/`), modify the `logpath` accordingly.

    If you are not using a reverse proxy to access Paperless you can remove the `[paperless_proxy]` section.

2. Create the Fail2ban Filter File

    This file will define the pattern that fail2ban will look for in the Paperless log file to identify malicious activity.

    Create a new file named `paperless.conf` in the `/etc/fail2ban/filter.d/` directory.

    If you're using Paperless v1.14.0 to v1.16.5 add the following contents to the file:

    ```
    [Definition]
    failregex = Login failed for user `.*` from (?:IP|private IP) `<HOST>\.`$
    ignoreregex =
    ```

    If you're using Paperless v1.16.6 or newer add the following contents to the file:

    ```
    [Definition]
    failregex = Login failed for user `.*` from (?:IP|private IP) `<HOST>`\.$
    ignoreregex =
    ```

3. Restart fail2ban

    Now that the jail and filter files have been created, you need to restart fail2ban for the changes to take effect.

    ```bash
    $ sudo systemctl restart fail2ban
    ```

4. Test the Fail2ban Jail

    To test that the jail is working correctly, try logging into Paperless with an incorrect username or password multiple times from a different IP address. After the fifth attempt, fail2ban should ban the IP address.

    You can view the status of the jail by running the following command:

    ```bash
    $ sudo fail2ban-client status paperless
    $ sudo fail2ban-client status paperless_proxy
    ```

    You can unban an IP address by running the following command:
    ```bash
    $ sudo fail2ban-client unban xx.xx.xx.xx
    ```

### Email OAuth Apps

> [!NOTE]  
> These instructions are user-maintained

See the [Paperless-ngx documentation](https://docs.paperless-ngx.com/usage/#oauth-email-setup) about setting up OAuth. In both cases you will need to specify your Paperless-ngx installation's Redirect URI as e.g. `https://paperless.example.com/api/oauth/callback/`.

### Gmail
See https://support.google.com/cloud/answer/6158849

1. Login to the Google Cloud Console and create a Project.

2. In the Cloud Console, navigate to the **“APIs & Services”** > **“Library”** section and enable **Gmail API**

3. In the Cloud Console, navigate to the **“APIs & Services”** > **“OAuth Consent Screen”** section and create a screen. Make no changes to the "Scopes" page.

4. Under **"Credentials"** create a new **"OAuth client ID"**, choose a web application and set the **authorized javascript origins** and **redirect URI**

5. Obtain Client ID and Client Secret. Simply copy it in your created "OAuth 2.0 Client IDs" in "Credentials" (Or download the `.json` files)

6. Set the appropriate [config variables](https://docs.paperless-ngx.com/configuration/#email_oauth).

### Outlook

See https://learn.microsoft.com/en-us/entra/identity-platform/quickstart-register-app and https://learn.microsoft.com/en-us/entra/identity-platform/quickstart-configure-app-access-web-apis

1. Login to the Azure portal, open the App registrations page, and click New registration.

2. Choose the account type (single tenant vs multi-tenant).
   For personal M365 accounts use the option `Accounts in any organizational directory (Any Microsoft Entra ID tenant - Multitenant) and personal Microsoft accounts (e.g. Skype, Xbox)`.

3. Set redirect URI. https://example.domain/api/oauth/callback

4. Navigate to the Authentication tab. Set "Implicit grant and hybrid flows" to allow both access and id tokens,

5. Navigate to the Certificates & Secrets tab and add a new secret and note this **value** (not ID).

8. Finally, on the "Overview" tab obtain the "Application (client) ID"

Notes:

* When using Outlook, you may need to change the character set in Paperless-ngx to `US-ASCII` in order to process emails.  
* Enable IMAP access to apps:  
> > [outlook.live.com](http://outlook.live.com/) >> Settings >> Forwarding and IMAP >> POP and IMAP >> enable 'Let devices and Apps use IMAP' >> Save  
* Use behind reverse proxy will require additional setup or oauth2 proxy, however access directly to the server may be simpler as setup process is only required to run once.  


---

## Examples

### Pre-Consume Scripts

This wiki page is a repository of example [pre-consume scripts](https://docs.paperless-ngx.com/advanced_usage/#pre-consume-script) contributed by the community.  As always, you should exercise caution when using a script and make sure you understand the code before using a script from the internet.


## Removing Blank Pages

> [!WARNING]
> **This script modifies the original file!**

> [!NOTE]  
> Original source: https://github.com/paperless-ngx/paperless-ngx/discussions/668#discussioncomment-3936343 with slight update (suppress warnings for Apple PDFs)

```bash
#!/bin/bash
#set -x -e -o pipefail
set -e -o pipefail
export LC_ALL=C

#IN="$1"
IN="$DOCUMENT_WORKING_PATH"

# Check for PDF format
TYPE=$(file -b "$IN")

if [ "${TYPE%%,*}" != "PDF document" ]; then
  >&2 echo "Skipping $IN - non PDF [$TYPE]."
  exit 0
fi

# PDF file - proceed

#PAGES=$(pdfinfo "$IN" | grep ^Pages: | tr -dc '0-9')
PAGES=$(pdfinfo "$IN" | awk '/Pages:/ {print $2}')

>&2 echo Total pages $PAGES


# Threshold for HP scanners
# THRESHOLD=1
# Threshold for Lexmar MC2425
THRESHOLD=0.8


non_blank() {
  for i in $(seq 1 $PAGES) ; do
    PERCENT=$(gs -o -  -dFirstPage=${i} -dLastPage=${i} -sDEVICE=ink_cov "${IN}" | grep CMYK | nawk 'BEGIN { sum=0; } {sum += $1 + $2 + $3 + $4;} END {  printf "%.5f\n", sum } ')
    >&2 echo -n "Color-sum in page $i is $PERCENT: "
    if awk "BEGIN { exit !($PERCENT > $THRESHOLD) }"; then
      echo $i
      >&2 echo "Page added to document"
    else
      >&2 echo "Page removed from document"
    fi
  done
}

NON_BLANK=$(non_blank)

if [ -n "$NON_BLANK" ]; then
  NON_BLANK=$(echo $NON_BLANK  | tr ' ' ",")
  qpdf "$IN" --warning-exit-0 --replace-input --pages . $NON_BLANK --
fi

```

## Cleaning with `qpdf`

- :warning: **This script modifies the original file**
- Useful for correcting certain structural issues with PDFs

```bash
#!/usr/bin/env bash

qpdf --replace-input "$DOCUMENT_WORKING_PATH"

```
### Post-Consume Scripts

This wiki page is a repository of example [post-consume scripts](https://docs.paperless-ngx.com/advanced_usage/#post-consume-script) contributed by the community. As always, you should exercise caution when using a script and make sure you understand the code before using a script from the internet.

## Python + API

A more advanced post consume script which uses Python and the API to assign some new values to a document which has just been consumed.  Make sure the script has execute permissions.

```python

#!/usr/bin/env python3

import os
import json

# TODO: The user can use anything in the standard library, installed for paperless
# or use the custom startup scripts to install additional libraries via pip
import requests


def _set_auth_tokens(paperless_url: str, timeout: float, session: requests.Session):
    # TODO: You fill these in or otherwise provide them
    credentials = {"username": "test", "password": "test"}

    response = session.get(paperless_url, timeout=timeout)
    response.raise_for_status()

    csrf_token = response.cookies["csrftoken"]

    response = session.post(
        paperless_url + "/api/token/",
        data=json.dumps(credentials),
        headers={
            "X-CSRFToken": csrf_token,
            "Content-Type": "application/json"
        },
        timeout=timeout,
    )
    response.raise_for_status()

    api_token = response.json()["token"]

    session.headers.update(
        {"Authorization": f"Token {api_token}", f"X-CSRFToken": csrf_token}
    )


if __name__ == "__main__":
    # Running inside the Docker container
    # TODO: Update this as needed
    paperless_url = "http://localhost:8000"
    timeout = 5.0

    with requests.Session() as sess:
        # Set tokens for the appropriate header auth
        _set_auth_tokens(paperless_url, timeout, sess)

        # Get the PK as provided via post-consume
        doc_pk = int(os.environ["DOCUMENT_ID"])

        # Query the API for the document info
        doc_info_resp = sess.get(
            paperless_url + f"/api/documents/{doc_pk}/", timeout=timeout
        )
        doc_info_resp.raise_for_status()
        doc_info = doc_info_resp.json()

        # Extract the currently assigned values
        correspondent = doc_info["correspondent"]
        doc_type = doc_info["document_type"]
        doc_original_name = doc_info["original_file_name"]
        # etc...

        # Parse, set, otherwise choose new values
        # TODO: Up to the user to decide how these new values should be set
        # Use regex, etc to get the primary key of the new values
        new_correspondent = 1
        new_doc_type = 1

        # Update the document
        resp = sess.patch(
            paperless_url + f"/api/documents/{doc_pk}/",
            headers={"Content-Type": "application/json"},
            data=json.dumps({"correspondent": new_correspondent, "document_type": new_doc_type}),
            timeout=timeout,
        )
        resp.raise_for_status()
```


## Send new document message via ntfy + Paperparrot

```python
#!/usr/bin/env python3

import os, requests, json

DOCUMENT_ID = os.getenv('DOCUMENT_ID')
USER = os.getenv('DOCUMENT_OWNER')

PAPERPARROT_URL = f"paperparrot://documents/{DOCUMENT_ID}"
NTFY_URL = "https://ntfy.example.com/"

requests.post(NTFY_URL, data=json.dumps({
    "topic": USER,
    "message": f"Hi, {USER}, a Document has been added",
    "actions": [{"action": "view", "label": "Open", "url": PAPERPARROT_URL}]
}), headers={"Click": PAPERPARROT_URL})
```
---

## Platform-Specific Troubleshooting

## SELinux
### Permission problems on Fedora Server (SELinux)
If you are trying to run *paperless-ngx* on Linux distributions with SELinux, for example, Fedora Server, you might
run into issues like:
```
Creating directory /usr/src/paperless/data/index
mkdir: cannot create directory '/usr/src/paperless/data/index': Permission denied
```
This usally happens due to SELinux being enabled on those devices, **especially if you mount directories into the container**.
For example, if you run paperless with Podman using `podman run -v /etc/paperless/consume:/usr/src/paperless/consume ...`.
Containers expect a SELinux context of `unconfined_u:object_r:container_file_t`, but depending on the folder you want to mount this
might differ.
#### Relabeling on the command line
In such cases, you need to tell Podman whether the mount is going to be used by others (`:z`) or not.
For example: `podman run -v /etc/paperless/consume:/usr/src/paperless/consume:z ...`.
#### Relabeling with `podman kube play`
Podman also has the ability to run Kubernetes Pod manifests, either with [podman-systemd](https://docs.podman.io/en/latest/markdown/podman-systemd.unit.5.html#kube-units-kube)
or `podman kube play`. Under those circumstances, several things can be done:
1. Pass the `mountPropagation` to each `volumeMount`, e.g:
```yaml
  # ...omitted for brevity
  volumeMounts:
  - mountPath: /usr/src/paperless/consume
    name: paperless-consume-pvc
    mountPropagation: Bidrectional # this is the important line!
```

2. Change the SELinux type on the host itself

You can also override the SELinux type on the host.
Under the assumption that we want to change the `/etc/paperless/consume` folder,
this can be done by executing the following commands:

```shell
$ sudo semanage fcontext --add --type container_file_t "/etc/paperless/consume(/.*)?"
```

After you added the SELinux override, it's time to relabel the directory and all subfolders and -files.

```shell
$ sudo restorecon -Rv /etc/paperless/consume
```
---

## Using and Generating ASN Barcodes


On this page information on the use, generation, and supply of ASN-Barcodes shall be given.

## Information on the Use of ASN-Barcodes/QR-Codes

Best have a look at the [barcode-Section](https://docs.paperless-ngx.com/configuration/#barcodes) from the configuration.

__Note on small (9mm x 9mm) barcodes__\
When using small barcodes like on Avery L4731REV and a scanning-resolution of 300dpi, set the Options [PAPERLESS_CONSUMER_BARCODE_UPSCALE=1.5](https://docs.paperless-ngx.com/configuration/#PAPERLESS_CONSUMER_BARCODE_UPSCALE) and [PAPERLESS_CONSUMER_BARCODE_DPI=600](https://docs.paperless-ngx.com/configuration/#PAPERLESS_CONSUMER_BARCODE_DPI).

## Sources to buy printed Labels

None mentioned yet. I found them very expensive in comparison to remvable labes and printing.

## Generation of ASN-Barcodes/QR-Codes for print-labels

### Avery L4731REV-Labels (25.4mm x 10mm)

* [Here](https://tobiasmaier.info/asn-qr-code-label-generator/), an online tool to generate lables for [Avery L4731REV](https://www.avery-zweckform.com/produkt/universal-etiketten-l4731rev-25) can be found (by Tobias L. Maier)
* Latex Script to generate labels for Avery [Avery L4731REV](https://www.avery-zweckform.com/produkt/universal-etiketten-l4731rev-25), see below

### Latex-Document for L4731REV Removable Labels

This script was tested on Linux using texlive. It should work on any up-to-date Latex setup or online-Latex editors. Just set the first ASN that should be used (`ASNcnt`) and the Number of pages that shall be generated (`genPages`).

__Hint:__ The script takes soooooome time to run. Best test with one page first to get a feeling and don't freak out. :)


```tex
% ASN-QR Codes for Avery Multipurpose Removable Labels L4731REV 25.4 x 10 mm x 189 Provided under CC0 1.0 Universal
\documentclass[a4paper,9pt]{article}
\usepackage[a4paper,left=8.5mm, top=13.5mm, ,bottom=2mm, right=2mm, nomarginpar]{geometry}
\usepackage{graphicx}
\usepackage{array}
\usepackage{helvet} % Use Helvetica as sans-serif font
\renewcommand{\familydefault}{\sfdefault} % Set sans-serif as default
\usepackage{forloop}
\usepackage{qrcode}
\pagestyle{empty} % Remove headers and footers

% Define Counters
\newcounter{ASNcnt} % Counter for ASN-Number
\newcounter{PAGEcnt} % Counter used for pages
\newcounter{genPages} % Counter for Number of pages to generate
\newcounter{COLUMNcnt} % Counter used for Columns
\newcounter{ROWcnt} % Counter used for Rows

%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
%%%%%%%%%%%%%%%%%%%% Define your variables here %%%%%%%%%%%%%%%%%%%%
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
\setcounter{ASNcnt}{1} % Set start ASN-Number
\setcounter{genPages}{1} % Set the number of pages to generate
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
%%%%%%%%%%%%%%%%%%%% Leave everything else be %%%%%%%%%%%%%%%%%%%%%%%
%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%

% Set all all additional length inside the table to 0
\renewcommand{\arraystretch}{0}
\setlength{\extrarowheight}{0.0mm}
\setlength{\arraycolsep}{0.0mm}
\setlength\tabcolsep{0pt}

% Function for padding with leading zeros
\newcommand{\padASN}{%
    \ifnum\value{ASNcnt}<10 0000\arabic{ASNcnt}
    \else%
        \ifnum\value{ASNcnt}<100 000\arabic{ASNcnt}
        \else%
            \ifnum\value{ASNcnt}<1000 00\arabic{ASNcnt}
            \else%
                \ifnum\value{ASNcnt}<10000 0\arabic{ASNcnt}
                \else%
                    \arabic{ASNcnt}
                \fi
            \fi%
        \fi%
    \fi%
}%

% Generate the texstring ASN with padded value
\newcommand{\ASN}{
    ASN\padASN
}

% Increase ASN-Counter, Indent QR-Code by 0.8mm, print QR-Code, Add ASN-Text close to QR-Code
\newcommand{\nextQR}{
    \stepcounter{ASNcnt}
    {\hspace{0.8mm}\qrcode[height=9mm]{\ASN}\footnotesize\hspace{-2pt}\ASN}
}

% Adapt for some of by 1 things
\addtocounter{ASNcnt}{-1} % Decrease ASN-Counter by 1
\stepcounter{genPages} % Increase genPages by 1 to allow fof < comparison

\begin{document}

    \forloop{PAGEcnt}{1}{\value{PAGEcnt} < \value{genPages}}{% Generated from "page" 1 to defined value
        \noindent
        \begin{tabular}{*{7}{m{28mm}}}% Column-Width consists of Sticker-width (25.4mm) + whitespace in between!
            \forloop{ROWcnt}{1}{\value{ROWcnt} < 28}{% Generate 27 rows
                \forloop{COLUMNcnt}{1}{\value{COLUMNcnt} < 7}{% Generate the first 6 cells and add 0.5mm vertical-space before QR
                    \vspace{0.5mm}\nextQR &}%
                \nextQR \\\vspace{0.5mm}% Generate last cell and add 0.5mm vertical-space below
            }%
        \end{tabular}
        \clearpage % Clear page, otherwise all tables will be generated upfront and Tex main memory size will be exceeded
    }
\end{document}
```

---

## v3 Ideas List

## Table of Contents

* [Breaking Changes](#breaking-changes)
    * [Removing GPG / Encryption](#removing-gpg--encryption)
    * [Settings Updates](#settings-updates)
    * [Regex Everywhere](#regex-everywhere)
    * [Re-design parsing/consumption chain](#re-design-parsingconsumption-chain)
    * [Actual Plugins](#actual-plugins)
    * [Simpler consumer](#simpler-consumer)
    * [Transition to Alpine container](#transition-to-alpine-container)
    * [Ditch celery for Huey](#ditch-celery-for-huey)
    * [Move to Postgres Only](#postgres-only)
* [Improved Tasks](#improved-tasks)
* [External Services](#external-services)
    * [External OCR](#external-ocr)
    * [External Machine Learning](#external-machine-learning)
* [Separate OCR from Archive](#separate-ocr-from-archive)
* [Django Ninja](#django-ninja)
    * [Blockers](#blockers)
* [Vector Embeddings](#vector-embeddings)
* [New Sanity Checker](#new-sanity-checker)
* [Testing Updates](#testing-updates)

## Breaking Changes

### Removing GPG / Encryption

- Encrypting documents unsupported since 0.9, many years ago
- Provides no benefit
- Does still linger in the code base here and there

### Settings Updates

- Remove all but Django settings from the environment
- Separate OCR vs other settings (call them site setting?)
- Create multiple levels of OCR settings:
  - A default system configuration, controlled by staff/superusers
  - A user specific settings set
  - The final settings used for OCR are then the combined set, with user, then default system settings
  - Other parsers, like text, etc also define these levels.  But it's separate entirely.
- Allow workflows/matching to set certain settings:
  - Document filename matches regex, disable archive generation and disable de-skew
- When a document starts consumption, settings go through the pipeline with it.  ie set once, not read (from DB) again

### Regex Everywhere

- Remove usages of `fnmatch` in favor of regex.  There was a PR that implemented some sort of multiple matching, where regex could have solved it

### Re-design parsing/consumption chain

- Use chains/pipelines to actually break the consumption into multiple tasks
- Results from one task move on to the next
- An initial task takes the file, waits for it to be unmodified, then determines the next task to start.
- Or alternatively, the initial task builds a pipeline and starts that.
- Handles deciding if the file can be consumed, rather than when a new file is seen (see plugin ideas)
- Make each step along the well a well defined status update, sent over websocket, but also configure something like apprise/ntfy
- TODO: If something fails along the chain, the DB shouldn't be updated.  Maybe 1 task, multiple steps, wrapped in a transaction?

### Actual Plugins

- Design a system to allow plugins, while splitting apart the current code into plugins
- I can see the following being plugins:
  - Parsers (obviously.  Includes things like AI/cloud OCR to get the content or even could talk to a remote API)
  - Archive generation (example, use Gotenberg to convert a PDF to PDF/A instead of ocrmypdf)
  - Thumbnail generation (maybe you want to handle PDFs differently than JPEGs?)
  - Date parsing (handling non-latin dates, for example)
  - Machine learning (provides an interface which returns the proposed tags, type, etc)
- Ideally, plugins should be registered when installed, declaring what mime types they support, with some sort of conflict resolution
- With the settings updates above, a workflow could also be used to set the parser based on matching certain values
- Provide "paperless", a core set of functionality, including models and common functionality (thumbnail generation for common types, current versions of ML, date parsing, etc)
- Provide the existing parsers, re-configured to match the new format
- Rework the other parts to conform to the plugin API spec


### Simpler consumer

- Use something like [watchfiles](https://github.com/samuelcolvin/watchfiles) for a simpler loop with only itself as a dependency
- See some ideas in https://github.com/paperless-ngx/paperless-ngx/tree/feature-simpler-consume-loop

### Transition to Alpine container

- Smaller image size
- Faster update cadence

### Ditch celery for Huey

- Celery is big and bulky, with support for memcached, sqs, etc, which we don't need
- Huey also has nice Django integrations, like for database connections, which we kind of hacked into Celery
- Would need to use its signals to implement task tracking, but the Django celery integrate is pretty "meh"

### Postgres Only

- Can remove type-specific code / workarounds
- Can safely implement some new features (accent folding)
- Simplify support etc.
- Downside is of course forced migration for users

## Improved Tasks

- Show scheduled tasks with next execution
- Simple task status
- Include more task types
- Include ability to trigger scheduled tasks "now"

## External Services

### External OCR

- External OCR services, using an API, could provide more recent tesseract and ghostscript versions, potentially fixing issues faster than Debian updates (thinking Alpine based image)
- This would be streamed the document, eventually return the content and an optional archive file
- Is time consuming, so might need celery/huey/task queue there?  And a database?
- fastapi could easily set this up, if there is no need for a database.
- Could use Redis/Valkey streams to manage state and show progress without a database

### External Machine Learning

- Again, define an API that the service provides so it could be swapped out
- Provided the content, suggests the tags, correspondents, etc
- External allows it to be hosted on a larger resourced machine
- Needs a task queue for scheduled training?

## Separate OCR from Archive

- The getting of a image or PDF document content should be separated from the generation of an archive file
- Just too many interactions between them, leading to odd combinations

## Django Ninja

- Really like the OpenAPI spec it generates
- async support for databases
- Strongly typed and validated with Pydantic

### Blockers

- Would need to implement Token based authentication
  - Could track, with some resolution, when a token was last used.  Might be nice to display and allow removing old tokens which haven't been used
  - Could implement expiration too
- Async pagination isn't working quite yet
- No idea about allauth/oidc integration

## Vector Embeddings

- This would require either a new database or everyone to use the same database (ala Immich with pgvecto.rs)
- Would enable semantic search, document similarity search
  - Maybe replacing Whoosh entirely?

## New Sanity Checker

- Sanity checker messages are attached to a document
- Can be dismissed (but still viewed)
- Visible in the UI somehow

## Testing Updates

- Fully transition to pytest-django, pytest style and fixtures, with appropriate scopes to limit the amount of work
- Actually define and use factory-boy factories for our models (including relations)

## Use File Storage API

- See [reference](https://docs.djangoproject.com/en/5.2/ref/files/storage/)
- Also can change to an in-memory storage for testing, so it's a little faster maybe?
- Allows storing files elsewhere easier
---

_Footer_

Feel free to contribute to the wiki pages - enhance and extend the content!

Also browse [Discussions](https://github.com/paperless-ngx/paperless-ngx/discussions) & connect in [Matrix](https://matrix.to/#/#paperless:matrix.org) chat.