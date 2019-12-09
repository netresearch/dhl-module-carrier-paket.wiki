## Introduction

What it does, who it needs.

## Installation

Describe that the module consists of multiple packages, describe Metapackage installation.

NOTE: system/tech requirements are only listed in READMEs, too hard to keep in sync and also visible on Marketplace page.

## Migration from DHL Shipping

Explain that modules should be installed in parallel, Shipping M2 disabled for checkout, labels processed, data migrated

## Production Requirements

Explain that the module communicates with various webservices. Each of them has a sandbox mode. Production use requires a DHL account (EKP, participation numbers, …). Include links to DHL registration portal or partner management contact.

## Scenarios

Explain that the following sections describe common use cases for shipping fulfillment.

### Check out with DHL Paket

Explain necessary module configuration, esp. "enable" and rate emulation. Mention that method name can be configured in the proxy'd shipping method.

Note that this works with admin orders, too.

### Cash on Delivery

Explain COD method assignment in config. Explain that COD gets automatically disabled under certain conditions (give examples).

### How to create a domestic shipping label

Explain packaging popup, how to get there, what package and item options are. Explain where defaults come from, e.g. weight from catalog, package dimensions from module configuration.

### How to create a shipping label with customs declaration

Explain product attributes (hs code, export description). Explain config settings used as export defaults.

### How to offer value-added services

Module configuration

* Preferred Location, Preferred Neighbour
* Preferred Day, Preferred Time with fees. Drop-Off day configuration
* Parcel Announcement with email address transmission

Explain that these services cannot be booked with admin orders and that they can only be deselected, not changed in packaging popup.

### How to offer pickup location deliveries

Module configuration, explain that OpenStreetMaps is utilized. Explain that Paketshops are not supported. Explain that a Postnumber is required for Packstation delivery.

### How to book additional services

Module configuration, short explanation of service

* Print Only If Codeable
* Visual Check of Age
* Return Shipment
* Additional Insurance
* Bulky Goods
* Parcel Outlet Routing

## How to batch process shipments

Explain mass action and cron, the difference between them

## Troubleshooting

Explain that batch error causes are visible in shipment comments / order comment history.

Mention that all modules support web service communication logging. Explain log level setting. 
