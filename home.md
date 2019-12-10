DHL Paket for Magento® 2

[[_TOC_]]

## Introduction

The DHL Paket extension for Magento® 2 enables merchants to fulfill shipments with DHL Paket. Shipping labels can be booked and cancelled for orders placed with a DHL shipping method. Delivery progress can be followed using the built-in tracking feature.

## Installation

The DHL Paket extension for Magento® 2 consists of multiple packages. As an integrator, you acquired the [Composer metapackage](https://getcomposer.org/doc/04-schema.md#type) from the [Magento Marketplace](https://marketplace.magento.com/) which defines the composition of required packages. Proceed with the [installation via Magento Extension Manager](https://docs.magento.com/marketplace/user_guide/buyers/install-extension.html) or follow the [command line installation procedure](https://devdocs.magento.com/extensions/install/).

❗add link to marketplace page and metapackage name once available.

## Migration from DHL Shipping

Explain that modules should be installed in parallel, Shipping M2 disabled for checkout, labels processed, data migrated

## Production Requirements

Explain that the module communicates with various webservices. Each of them has a sandbox mode. Production use requires a DHL account (EKP, participation numbers, …). Include links to DHL registration portal or partner management contact.

## Scenarios

Explain that the following sections describe common use cases for shipping fulfillment.

### How to check out with DHL Paket

Explain that shipping origin and store information must be properly set up. Explain necessary module configuration, esp. "enable" and rate emulation. Mention that method name can be configured in the proxy'd shipping method.

Note that this works with admin orders, too.

### How to offer Cash on Delivery

Explain COD method assignment in config. Explain that COD gets automatically disabled under certain conditions (give examples).

### How to create a domestic shipping label

Explain packaging popup, how to get there, what package and item options are. Explain where defaults come from, e.g. weight from catalog, package dimensions from module configuration.

### How to create a shipping label with customs declaration

Explain product attributes (hs code, export description). Explain config settings used as export defaults.

Explain that multi-package shipments end up as separate labels with no reference to each other (no multi-colli support).

### How to access shipping labels

Shipment view
Mass action orders / shipments listing

### How to offer value-added services

Describe necessary module configuration changes for

* Preferred Location, Preferred Neighbour
* Preferred Day, Preferred Time with fees and drop-off day configuration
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

### How to track a shipment

Explain how to access tracking history with a customer account, as guest, as admin panel user.

### How to batch process shipments

Explain mass action and cron, the difference between them.

### How to cancel a shipment

Explain why it is necessary to cancel shipments (manifestation). Explain where shipments can be cancelled. Explain that multi-package shipments' labels can only be cancelled together, not individually.

### How to review orders' fulfillment status

Explain that there is no distinction between "shipment created" and "label created" in Magento order statuses.
Explain that a column "label status" can be enabled in orders grid.
Explain how to view all orders that require action (pending, partially, failed filter)

### How to export shipment data

Explain that the M2 order endpoint is extended by checkout selection and DHL shipping defaults.

### How to offer return shipments

Explain difference between return shipment (Beilegeretoure) and online return. Explain difference between CE and EE integrations. Mention the _Sales → Sales → RMA Settings_ configuration. Explain the difference between PDF label and QR code.

## Troubleshooting

Explain how to edit a shipping address that was not properly split into street name and number.

Explain that batch error causes are visible in shipment comments / order comment history.

Mention that all modules support web service communication logging. Explain log level setting and where to find log files.

Link to FAQ

## Uninstallation

Describe how to remove the extension entirely from the installation. Explain that module data must be removed before removing the metapackage/module sources. If modules must be removed in a certain order, mention it here.