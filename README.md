![Awesome In-Person Point of Sale (POS) Banner](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 💳 Awesome-In-Person-Point-Of-Sale-POS

## 🏪 Top In-Person Point of Sale (POS) Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Retail & Restaurant POS Terminals, Offline-First Checkout, Barcode & Receipt Printing, Kitchen Display Systems (KDS) & Omnichannel Inventory Sync*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **In-Person Point of Sale (POS)**. These systems power physical retail stores, restaurants, cafes, salons, and pop-up shops—handling fast barcode/touch checkout, EMV/NFC tap-to-pay card terminals, UPI/QR code payments, offline-first transaction queuing, ESC/POS thermal receipt printing, Kitchen Display Systems (KDS), and real-time multi-store inventory and accounting synchronization.



**Examples** include Stripe Terminal, Square POS, Toast, Clover, Lightspeed, Shopify POS, SumUp, Revel Systems, Adyen POS, and SpotOn (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for full-featured retail & hospitality POS systems (`Odoo Community POS`, `ERPNext POS & POS Awesome`, `Floreant POS`, `TastyIgniter`, `uniCenta oPOS`, `Chromis POS`, `WallacePOS`, `Openbravo POS`), modern web/e-commerce-connected POS apps (`Medusa POS`, `Saleor POS`, `WooCommerce OpenPOS`, `Inventree / Grocy`), and ESC/POS thermal printer & barcode drivers (`python-escpos`, `node-escpos`, `QZ Tray`) — ideal for retail/hospitality operators, fintech engineers, and open-source builders.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)

- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)

- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)

- [🤝 How to Contribute](#-how-to-contribute)

- [⭐ Star History](#-star-history)

- [💖 Support](#-support)

- [⚠️ Disclaimer](#️-disclaimer)



## 📊 Sector Overview & Market Dynamics

The global Point of Sale (POS) terminal market (hardware, software, and services) is estimated at **$121B–$125B in 2026** (up from ~$112B–$116B in 2025), while the standalone POS software segment is valued at **$18B–$19.2B** (growing at ~10.8%–13.2% CAGR). Overall, the sector is **moderately fragmented** rather than winner-take-all: no single vendor holds a dominant monopoly (the top 5 players combined account for under 15% of the aggregate market), leaving room for both horizontal fintech ecosystems (Square, Shopify, Stripe) and specialized vertical SaaS platforms (Toast, Lightspeed).



## ☁️ SaaS/Hosted Platforms

| Platform | Description | Starting Pricing | Free Tier / Trial Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Shopify POS](https://shopify.com)** | Unified retail point-of-sale system syncing brick-and-mortar registers, Tap to Pay, and barcode scanners directly with Shopify online storefronts and warehouse stock. | **POS Lite** included with Shopify plans; **POS Pro** starts at **$89/mo per location**. | **3-day free trial** (no credit card required), followed by **$1/mo for the first 3 months** on select core plans. | **~$225B–$236B** market cap ($11.56B FY2025 revenue) |
| **[Stripe Terminal](https://stripe.com)** | Programmable in-person payments SDK and pre-certified EMV/NFC smart readers unifying physical checkout, Tap to Pay on iPhone/Android, and online Stripe Connect/Billing ledgers. | **$0/mo** subscription; **2.7% + 5¢** per in-person US card transaction; readers from **$59**. | **No free trial or free hardware** for raw payment processing; pay-as-you-go per transaction (Stripe Billing supports up to **730-day** customer trials). | **$159B** valuation (Feb 2026 tender; $1.9T 2025 TPV) |
| **[Clover (Fiserv)](https://clover.com)** | Modular POS hardware and software ecosystem supporting retail, quick-service, and full-service restaurants with barcode scanning, table mapping, and an app marketplace. | **$0–$16/mo** (Starter/Clover Go); **$50–$170+/mo** for hardware-software bundles + **2.3%–2.6% + 10¢** in-person. | **Up to 90-day promotional free trial** on select software plans (1 per business tax ID; hardware bundles typically require a 36-month agreement). | **~$35B+** implied standalone valuation ($3.3B+ revenue; parent: Fiserv) |
| **[Square POS](https://squareup.com)** | All-in-one retail and restaurant point-of-sale platform combining countertop/handheld POS hardware, offline payments, inventory tracking, employee scheduling, and instant payouts. | **$0/mo** (Free plan) + **2.6% + 15¢** in-person; paid tiers from **$49/mo per location** (Square Plus). | **Free forever plan ($0/mo)** with core checkout & item management; blocks advanced inventory, scheduling, and multi-location permissions. | **$24.19B** FY2025 revenue (Block, Inc.; Square seller gross profit: $3.94B) |
| **[Toast](https://toasttab.com)** | Cloud-based restaurant management and POS platform engineered for food service with handheld tableside ordering, Kitchen Display Systems (KDS), online ordering, and payroll. | **$0/mo** (Starter Kit, pay-as-you-go hardware); Standard POS from **$69/mo** + **~2.49%+ + 15¢** processing. | **No traditional free trial**; offers **$0/mo Starter Kit** forever tier (typically bound by 24-month service agreements). | **~$17B–$20B** market cap ($6.15B FY2025 revenue) |
| **[SumUp](https://sumup.com)** | Mobile card reader and streamlined cloud POS solution tailored for small merchants, cafes, and service providers with zero monthly fee tiers and instant invoicing. | **$0/mo** (Pay-As-You-Go) + **1.69%–2.75%** per transaction; paid POS tiers from **$19–$49+/mo**. | **Free forever plan ($0/mo)** with basic POS, invoicing, and **no hard transaction/sales volume cap**; advanced floor/table plans require paid tiers. | **~$8.5B** valuation (~$600M–$700M+ est. annual revenue) |
| **[SpotOn](https://spoton.com)** | Hospitality and retail POS software uniting handheld ordering, reservation/waitlist management, Kitchen Display Systems, loyalty marketing, and labor scheduling. | **$0/mo** (All-In Plan, 2-yr contract, ~2.79% + 20¢); paid plans from **$55–$99+/station/mo**. | **No self-serve free trial**; offers live personalized demos and **$0/mo All-In Plan** (requires 24-month contract and monthly processing minimums). | **$3.6B** valuation (~$519M–$750M est. annual revenue) |
| **[Adyen POS (Unified Commerce)](https://adyen.com)** | Enterprise global in-person payment terminal and unified commerce platform connecting physical EMV/NFC terminals across 100+ countries directly to online payment flows. | **$0/mo** subscription; Interchange++ pricing starting at **$0.13 + variable scheme fee** per transaction. | **No free trial or free version**; requires enterprise underwriting and may enforce minimum monthly invoice thresholds. | **€2.36B** (~$2.5B) FY2025 net revenue (Euronext: ADYEN) |
| **[Lightspeed (Retail & Restaurant)](https://lightspeedhq.com)** | Omnichannel cloud POS and commerce platform offering multi-location inventory matrices, supplier catalogs, loyalty programs, and table-service hospitality workflows. | **$89/mo** (Retail Basic, billed annually; ~$109/mo monthly); Restaurant plans from **$40–$50/mo**. | **14-day free trial** with full feature access (no credit card required); **no permanently free tier** after trial expires. | **~$1.2B** market cap ($1.23B FY2026 revenue) |
| **[Revel Systems](https://revelsystems.com)** | iPad-based enterprise cloud POS platform built for multi-location quick-service restaurants and retailers with offline mode, drive-thru KDS, and open APIs. | **$99/mo per terminal** (annual billing); *Revel+* add-on from **$11.99/mo per location**. | **60-day (2-month) free trial** on *Revel+* add-on; core POS suite requires sales demo with no open-ended self-serve free trial. | **$245.3M** acquisition by Shift4 (June 2024; ~$26M–$150M+ est. revenue) |



## 🛠️ Open-Source GitHub Projects

- **[Odoo Community Point of Sale (`odoo/odoo`)](https://github.com/odoo/odoo)** [![GitHub Repo stars](https://img.shields.io/github/stars/odoo/odoo?style=social&color=white)](https://github.com/odoo/odoo/stargazers)  
  LGPL-3.0 browser-based, offline-capable retail and restaurant POS uniting barcode scanning, floor/table plans, kitchen order printing, loyalty cards, and real-time double-entry accounting.

- **[Hyperswitch (`juspay/hyperswitch`)](https://github.com/juspay/hyperswitch)** [![GitHub Repo stars](https://img.shields.io/github/stars/juspay/hyperswitch?style=social&color=white)](https://github.com/juspay/hyperswitch/stargazers)  
  Apache-2.0 open-source Rust payment switch and orchestration engine connecting checkout systems to global payment processors, QR/UPI rails, and omnichannel reconciliation.

- **[ERPNext (`frappe/erpnext`)](https://github.com/frappe/erpnext)** [![GitHub Repo stars](https://img.shields.io/github/stars/frappe/erpnext?style=social&color=white)](https://github.com/frappe/erpnext/stargazers)  
  GPL-3.0 full-featured open-source ERP with a built-in omnichannel Point of Sale module supporting offline billing, batch/serial tracking, loyalty programs, and real-time accounting.

- **[Medusa (`medusajs/medusa`)](https://github.com/medusajs/medusa)** [![GitHub Repo stars](https://img.shields.io/github/stars/medusajs/medusa?style=social&color=white)](https://github.com/medusajs/medusa/stargazers)  
  MIT-licensed headless commerce engine widely paired with React/Electron POS frontends to unify in-store registers, Tap-to-Pay readers, and online e-commerce inventory.

- **[Saleor (`saleor/saleor`)](https://github.com/saleor/saleor)** [![GitHub Repo stars](https://img.shields.io/github/stars/saleor/saleor?style=social&color=white)](https://github.com/saleor/saleor/stargazers)  
  BSD-3-Clause GraphQL-first headless commerce platform powering custom omnichannel retail POS registers and multi-warehouse inventory sync.

- **[RxDB (`pubkey/rxdb`)](https://github.com/pubkey/rxdb)** [![GitHub Repo stars](https://img.shields.io/github/stars/pubkey/rxdb?style=social&color=white)](https://github.com/pubkey/rxdb/stargazers)  
  Local-first IndexedDB/SQLite replication engine ensuring web POS terminals keep ringing up sales seamlessly during internet outages.

- **[Grocy (`grocy/grocy`)](https://github.com/grocy/grocy)** [![GitHub Repo stars](https://img.shields.io/github/stars/grocy/grocy?style=social&color=white)](https://github.com/grocy/grocy/stargazers)  
  MIT-licensed self-hosted inventory and barcode management system ideal for small cafes, pantries, and retail stockrooms.

- **[InvenTree (`inventree/InvenTree`)](https://github.com/inventree/InvenTree)** [![GitHub Repo stars](https://img.shields.io/github/stars/inventree/InvenTree?style=social&color=white)](https://github.com/inventree/InvenTree/stargazers)  
  MIT-licensed Python/Django inventory and barcode management platform paired with retail POS frontends for real-time SKU stock levels, supplier reorders, and QR label printing.

- **[Dolibarr TakePOS (`Dolibarr/dolibarr`)](https://github.com/Dolibarr/dolibarr)** [![GitHub Repo stars](https://img.shields.io/github/stars/Dolibarr/dolibarr?style=social&color=white)](https://github.com/Dolibarr/dolibarr/stargazers)  
  GPL-3.0 built-in web and tablet Point of Sale module inside Dolibarr ERP/CRM supporting restaurant table layouts, split bills, barcode scanning, and multi-warehouse stock deduction.

- **[BTCPay Server POS (`btcpayserver/btcpayserver`)](https://github.com/btcpayserver/btcpayserver)** [![GitHub Repo stars](https://img.shields.io/github/stars/btcpayserver/btcpayserver?style=social&color=white)](https://github.com/btcpayserver/btcpayserver/stargazers)  
  MIT-licensed self-hosted payment processor featuring a built-in web Point-of-Sale keypad and item catalog for instant in-person crypto and Lightning QR payments with zero fees.

- **[html5-qrcode (`mebjas/html5-qrcode`)](https://github.com/mebjas/html5-qrcode)** [![GitHub Repo stars](https://img.shields.io/github/stars/mebjas/html5-qrcode?style=social&color=white)](https://github.com/mebjas/html5-qrcode/stargazers)  
  Apache-2.0 cross-platform library for adding camera-based 1D/2D barcode and QR code scanning to browser and tablet POS terminals.

- **[OpenSourcePOS (`opensourcepos/opensourcepos`)](https://github.com/opensourcepos/opensourcepos)** [![GitHub Repo stars](https://img.shields.io/github/stars/opensourcepos/opensourcepos?style=social&color=white)](https://github.com/opensourcepos/opensourcepos/stargazers)  
  MIT-licensed CodeIgniter retail POS with barcode generation, gift cards, customer rewards, and multi-location inventory.

- **[TastyIgniter (`tastyigniter/TastyIgniter`)](https://github.com/tastyigniter/TastyIgniter)** [![GitHub Repo stars](https://img.shields.io/github/stars/tastyigniter/TastyIgniter?style=social&color=white)](https://github.com/tastyigniter/TastyIgniter/stargazers)  
  MIT-licensed open-source Laravel restaurant ordering, table reservation, and hospitality POS management platform with kitchen order workflows and payment gateway plugins.

- **[escpos-php (`mike42/escpos-php`)](https://github.com/mike42/escpos-php)** [![GitHub Repo stars](https://img.shields.io/github/stars/mike42/escpos-php?style=social&color=white)](https://github.com/mike42/escpos-php/stargazers)  
  MIT-licensed PHP driver for ESC/POS thermal receipt printers, supporting images, barcodes, QR codes, and cash drawer kicks over USB, serial, and network.

- **[node-escpos (`lsongdev/node-escpos`)](https://github.com/lsongdev/node-escpos)** [![GitHub Repo stars](https://img.shields.io/github/stars/lsongdev/node-escpos?style=social&color=white)](https://github.com/lsongdev/node-escpos/stargazers)  
  MIT-licensed Node.js ESC/POS thermal printer driver enabling web and Electron POS apps to print receipts, kitchen tickets, and QR codes directly to local hardware.

- **[python-escpos (`python-escpos/python-escpos`)](https://github.com/python-escpos/python-escpos)** [![GitHub Repo stars](https://img.shields.io/github/stars/python-escpos/python-escpos?style=social&color=white)](https://github.com/python-escpos/python-escpos/stargazers)  
  MIT-licensed Python library for controlling Epson and compatible ESC/POS thermal receipt printers, cash drawers, QR/barcode printing, and paper cutters over USB, Serial, and Network.

- **[NexoPOS (`blair2004/NexoPOS`)](https://github.com/blair2004/NexoPOS)** [![GitHub Repo stars](https://img.shields.io/github/stars/blair2004/NexoPOS?style=social&color=white)](https://github.com/blair2004/NexoPOS/stargazers)  
  GPL-3.0 open-source Laravel and Vue retail and grocery POS featuring multi-store inventory, cash register shift closing (Z-reports), barcode label generation, and customer credit.

- **[QZ Tray (`qzind/tray`)](https://github.com/qzind/tray)** [![GitHub Repo stars](https://img.shields.io/github/stars/qzind/tray?style=social&color=white)](https://github.com/qzind/tray/stargazers)  
  LGPL-2.1 cross-platform Java bridge allowing browser-based cloud POS applications to send raw ESC/POS, ZPL barcode labels, and serial scale commands directly to local USB hardware.

- **[POS Awesome (`yrestom/POS-Awesome`)](https://github.com/yrestom/POS-Awesome)** [![GitHub Repo stars](https://img.shields.io/github/stars/yrestom/POS-Awesome?style=social&color=white)](https://github.com/yrestom/POS-Awesome/stargazers)  
  GPL-3.0 open-source Vue/Vuetify Point of Sale interface for ERPNext featuring offline mode, batch/serial selection, loyalty points, split payments, and thermal receipt printing.

- **[WallacePOS (`micwallace/wallacepos`)](https://github.com/micwallace/wallacepos)** [![GitHub Repo stars](https://img.shields.io/github/stars/micwallace/wallacepos?style=social&color=white)](https://github.com/micwallace/wallacepos/stargazers)  
  LGPL-3.0 modern HTML5/PHP web-based POS and retail management system featuring real-time WebSocket updates, offline caching, ESC/POS receipt printing, and Xero accounting sync.

- **[OCA Point of Sale Addons (`OCA/pos`)](https://github.com/OCA/pos)** [![GitHub Repo stars](https://img.shields.io/github/stars/OCA/pos?style=social&color=white)](https://github.com/OCA/pos/stargazers)  
  Hundreds of Odoo Community Association open-source POS plugins adding loyalty programs, fiscal printers, payment terminal drivers, and kitchen screens.

- **[Frappe India Compliance (`resilient-tech/india-compliance`)](https://github.com/resilient-tech/india-compliance)** [![GitHub Repo stars](https://img.shields.io/github/stars/resilient-tech/india-compliance?style=social&color=white)](https://github.com/resilient-tech/india-compliance/stargazers)  
  Automates Indian GST tax invoices, HSN codes, and dynamic UPI QR codes on ERPNext POS receipts.

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-In-Person-Point-Of-Sale-POS&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-In-Person-Point-Of-Sale-POS&type=date&legend=top-left)

## 💖 Support

Thank you for checking out **Awesome-In-Person-Point-Of-Sale-POS**! 🙏 If you found this curated list helpful, please consider:
- ⭐ **Starring** the repository
- 🍴 **Forking** and contributing new POS tools
- 📢 **Sharing** it with your team or community
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**

## ⚠️ Disclaimer

All trademarks, logos, and brand names are the property of their respective owners. Pricing, valuation, and feature details are subject to change—always verify with official vendor documentation.
