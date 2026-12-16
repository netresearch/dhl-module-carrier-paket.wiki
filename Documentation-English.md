<span class="toc-anchor anchor-level-1" id="post-%26-dhl-shipping-for-magento-2"></span>
# Post & DHL Shipping for Magento 2

The Post & DHL Shipping extension for Magento 2 enables merchants with shipping origin in Germany to fulfill shipments with DHL Parcel and Deutsche Post. Shipping labels can be booked and cancelled. Delivery progress can be followed using the built-in tracking feature. Return shipment labels can be created by the merchant or the customer.

<div class="toc">
<ul>
<li>
<a href="#installation">Installation</a>
<ul>
<li>
<a href="#migration-from-dhl-shipping-version-1">Migration from DHL Shipping Version 1</a>
</ul>
</li>
<li>
<a href="#production-requirements">Production Requirements</a>
</li>
<li>
<a href="#scenarios">Scenarios</a>
<ul>
<li>
<a href="#how-to-check-out-with-dhl-parcel-germany">How to check out with DHL Parcel Germany</a>
<ul>
<li>
<a href="#store-configuration">Store configuration</a>
</li>
<li>
<a href="#rates-configuration">Rates configuration</a>
</li>
<li>
<a href="#module-configuration">Module configuration</a>
</ul>
</li>
<li>
<a href="#how-to-use-cash-on-delivery">How to use Cash on Delivery</a>
<ul>
<li>
<a href="#set-up-bank-account">Set up bank account</a>
</li>
<li>
<a href="#assign-payment-methods">Assign payment methods</a>
</ul>
</li>
<li>
<a href="#how-to-create-a-domestic-shipping-label">How to create a domestic shipping label</a>
</li>
<li>
<a href="#how-to-create-international-shipping-labels-with-customs-declaration">How to create international shipping labels with customs declaration</a>
<ul>
<li>
<a href="#shipments-to-the-usa-and-puerto-rico">Shipments to the USA and Puerto Rico</a>
</ul>
</li>
<li>
<a href="#how-to-ship-to-switzerland-with-paperless-customs">How to ship to Switzerland with Paperless Customs</a>
<ul>
<li>
<a href="#set-up-signature-and-customs-data">Set up signature and customs data</a>
</li>
<li>
<a href="#book-paperless-customs">Book Paperless Customs</a>
</li>
<li>
<a href="#transmission-errors">Transmission errors</a>
</li>
<li>
<a href="#download-and-retention-of-invoices">Download and retention of invoices</a>
</ul>
</li>
<li>
<a href="#how-to-print-a-logo-on-shipping-labels">How to print a logo on shipping labels</a>
</li>
<li>
<a href="#how-to-access-shipping-labels">How to access shipping labels</a>
</li>
<li>
<a href="#how-to-e-mail-shipping-labels">How to e-mail shipping labels</a>
</li>
<li>
<a href="#how-to-offer-value-added-services-for-recipients">How to offer value-added services for recipients</a>
</li>
<li>
<a href="#how-to-offer-pickup-location-deliveries-for-recipients">How to offer pickup location deliveries for recipients</a>
</li>
<li>
<a href="#how-to-book-additional-services-for-merchants">How to book additional services for merchants</a>
</li>
<li>
<a href="#how-to-display-selected-additional-services-in-confirmation-emails">How to display selected additional services in confirmation emails</a>
</li>
<li>
<a href="#how-to-track-a-shipment">How to track a shipment</a>
</li>
<li>
<a href="#how-to-batch-process-shipments">How to batch process shipments</a>
<ul>
<li>
<a href="#mass-action">Mass action</a>
</li>
<li>
<a href="#interactive-mass-action">Interactive mass action</a>
</li>
<li>
<a href="#cron">Cron</a>
</li>
<li>
<a href="#batch-size-and-failed-orders">Batch size and failed orders</a>
</ul>
</li>
<li>
<a href="#how-to-cancel-a-shipment">How to cancel a shipment</a>
</li>
<li>
<a href="#how-to-review-order-fulfillment-status">How to review order fulfillment status</a>
</li>
<li>
<a href="#how-to-export-shipment-data">How to export shipment data</a>
</li>
<li>
<a href="#how-to-offer-return-shipments">How to offer return shipments</a>
<ul>
<li>
<a href="#enclosed-return-label">Enclosed return label</a>
</li>
<li>
<a href="#on-demand-returns-in-the-admin-panel">On-demand returns in the admin panel</a>
</li>
<li>
<a href="#on-demand-returns-in-the-storefront">On-demand returns in the storefront</a>
</li>
<li>
<a href="#send-return-label-emails">Send Return Label Emails</a>
</ul>
</li>
</ul>
</li>
<li>
<a href="#data-privacy">Data privacy</a>
<ul>
<li>
<a href="#data-transmission-to-dhl">Data transmission to DHL</a>
</li>
<li>
<a href="#storage-in-database">Storage in database</a>
</li>
<li>
<a href="#storage-in-log-files">Storage in log files</a>
</li>
<li>
<a href="#cookies-and-local-storage">Cookies and Local Storage</a>
</ul>
</li>
<li>
<a href="#troubleshooting">Troubleshooting</a>
<ul>
<li>
<a href="#review-response-messages">Review response messages</a>
</li>
<li>
<a href="#shipments-cancelled-after-a-processing-error">Shipments cancelled after a processing error</a>
</li>
<li>
<a href="#review-log-files">Review log files</a>
</li>
<li>
<a href="#resolving-errors">Resolving errors</a>
</ul>
</li>
<li>
<a href="#uninstallation">Uninstallation</a>
</li>
<li>
<a href="#technical-support">Technical Support</a>
</li>
</ul>
</div>

<span class="toc-anchor anchor-level-2" id="installation"></span>
## Installation

The Post & DHL Shipping extension for Magento 2 consists of multiple packages. As an integrator, you acquire the [Composer metapackage](https://getcomposer.org/doc/04-schema.md#type) `dhl/shipping-m2` from the [Adobe Commerce Marketplace](https://commercemarketplace.adobe.com/dhl-shipping-m2.html) which defines the composition of required packages. Install it with Composer as described in [Manage third-party extensions](https://experienceleague.adobe.com/en/docs/commerce-operations/installation-guide/tutorials/extensions).

It is advised to install the additional package [`netresearch/module-shipping-inventory`](https://packagist.org/packages/netresearch/module-shipping-inventory) if you experience issues with Magento Inventory (MSI) stock deductions when creating shipping labels.

<span class="toc-anchor anchor-level-3" id="migration-from-dhl-shipping-version-1"></span>
### Migration from DHL Shipping Version 1

When upgrading DHL Shipping to version 2, then most of the data is migrated automatically:

* configuration settings
* product attributes
* order data

Nevertheless it is recommended to check the module configuration if everything is in place:

```
Stores → Configuration → Sales → Shipping Settings
Stores → Configuration → Sales → Post & DHL Shipping
```

<span class="toc-anchor anchor-level-2" id="production-requirements"></span>
## Production Requirements

The extension communicates with several web services. The DHL Parcel Germany integration can be tested using the extension's sandbox mode.

The Deutsche Post Internetmarke web services do not offer sandbox access.

In order to use the DHL Parcel Germany features in production mode, a DHL Business Customer contract is required. An account with DHL Parcel Germany can be set up using the [DHL registration form](https://www.dhl.de/en/geschaeftskunden/paket/kunde-werden/angebot-dhl-geschaeftskunden-online.html).

The following account data needs to be entered in the module configuration:

```
Stores → Configuration → Sales → Post & DHL Shipping → DHL Parcel Germany → Account Settings
Stores → Configuration → Sales → Post & DHL Shipping → DHL Parcel Germany Returns → Account Settings
```

* User name
* Password (signature)
* EKP (account number)
* Participation numbers

![en__account_settings](uploads/72053bb7211f5402dfef4e1a96b642f7/en__account_settings.png)

In order to use the Deutsche Post Internetmarke features, a "Portokasse" (prepaid wallet) postage account is required. An account can be set up using the [Deutsche Post Portokasse registration form](https://portokasse.deutschepost.de/portokasse/#!/register/).

```
Stores → Configuration → Sales → Post & DHL Shipping → Deutsche Post Internetmarke → Account Settings
```

Once the Portokasse credentials are configured, use the _Update Page Formats_ and _Update Product List_ buttons in the _Basic Setup_ group, then select a _Page Format_. Internetmarke labels cannot be created as long as no page format is selected.

The product list is loaded from the Deutsche Post Products API. A weekly cron job keeps it up to date; use _Update Product List_ to load it at once, e.g. after updating the extension. The list includes the products _Warensendung 2.000_, _Großbrief Integral + Einschreiben + Rückschein_ and _Maxibrief Integral + Einschreiben + Rückschein_.

![en__dpim_basic_settings](uploads/d8470ce2ded0a5d72f8d53a305586e55/en__dpim_basic_settings.png)

<span class="toc-anchor anchor-level-2" id="scenarios"></span>
## Scenarios

The following section describes common use-cases of shipping fulfillment. The individual chapters describe common requirements and how to achieve them.

<span class="toc-anchor anchor-level-3" id="how-to-check-out-with-dhl-parcel-germany"></span>
### How to check out with DHL Parcel Germany

<span class="toc-anchor anchor-level-4" id="store-configuration"></span>
#### Store configuration

The extension supports shipping from Germany only. It is essential to have the store configuration set up accordingly:

```
Stores → Configuration → General → General → Store-Information
```

* Store Name
* Store Contact Telephone

```
Stores → Configuration → Sales → Shipping Settings → Origin
```

* Country (must be Germany)
* Region / State
* ZIP / Postal Code
* City
* Street Address

Note that all addresses must be valid. Data like "test street 123" will not work.

<span class="toc-anchor anchor-level-4" id="rates-configuration"></span>
#### Rates configuration

In order to offer shipping with DHL to customers, at least one shipping method must be configured and linked to the extension. To configure a shipping method, navigate to the _Shipping Methods_ section. The following example uses the built-in _Flat Rate_ shipping method.

Navigate to the _Flat Rate_ shipping method configuration:

```
Stores → Configuration → Sales → Shipping Methods → Flat Rate
```

The shipping **cost** is subject to your individual contract. Configure the rates according to the method's capabilities. This sets the shipping **price** which will be collected from the customer. Make sure the method itself (in this example _Flat Rate_) is **not enabled**.

![en__flatrate_settings](uploads/1f0e98044039376a72af4a38644fe4bc/en__flatrate_settings.png)

<span class="toc-anchor anchor-level-4" id="module-configuration"></span>
#### Module configuration

Navigate to the _DHL Parcel Germany_ shipping method configuration.

```
Stores → Configuration → Sales → Post & DHL Shipping → DHL Parcel Germany
```

Activate the extension in the section _General Settings → Enabled_.

In the _Checkout Presentation_ group, select the offline shipping method to be used for rates calculation (in this example: _Flat Rate_).

![en__paket_checkout_presentation](uploads/928741e3cd48ad1c019e15b320205578/en__paket_checkout_presentation.png)

<span class="toc-anchor anchor-level-3" id="how-to-use-cash-on-delivery"></span>
### How to use Cash on Delivery

DHL Parcel Germany offers to collect payment on parcel delivery (Cash on Delivery / CoD). The collected amount will be transferred to the default bank account configured in the DHL Business Customer Portal.

<span class="toc-anchor anchor-level-4" id="set-up-bank-account"></span>
#### Set up bank account

In the DHL Business Customer Portal, navigate to:

```
Parcel & goods → Ship → Settings → Cash on delivery
```

![en__cod_bank_account](uploads/ca113d05bc5bc8634725254471ea0db2/en__cod_bank_account.png)

To assign incoming payments to orders, a *Reason for Payment* with placeholders can be set in the module configuration. This information will be visible on the bank account statement.

```
Stores → Configuration → Sales → Shipping Settings → Parcel Processing → Cash on Delivery Reason for Payment
```

![en__cod_reason_for_payment](uploads/d5cbe743969a127cd4f7369905426e99/en__cod_reason_for_payment.png)

> Note that the DHL Parcel Germany web service accepts two transfer notes of 35 characters each. The extension splits the *Reason for Payment* between words; text beyond 70 characters is cut off. Configure the placeholders so that the total length does not exceed that limit.

<span class="toc-anchor anchor-level-4" id="assign-payment-methods"></span>
#### Assign payment methods

In the module configuration, the desired payment method(s) must be linked to Cash on Delivery payments. If the customer places an order with one of these methods, a CoD indicator (black triangle) will be visible on the shipping label, and the courier will collect the payment from the recipient.

```
Stores → Configuration → Sales → Shipping Settings → Parcel Processing → Cash on Delivery Payment Methods
```

In the _General Settings_ group, select your desired _Cash on Delivery_ payment methods.

![en__cod_payment_methods](uploads/048c7456af631f87074eac61ab8c5862/en__cod_payment_methods.png)

The payment methods marked as _Cash on Delivery_ will automatically be disabled in checkout if
* CoD payment is not supported in the customer destination country, or
* incompatible value-added services are selected (e.g. delivery to a neighbor).

> Note that orders with CoD payment cannot be split into multiple partial shipments.

<span class="toc-anchor anchor-level-3" id="how-to-create-a-domestic-shipping-label"></span>
### How to create a domestic shipping label

When the [module configuration](#how-to-check-out-with-dhl-parcel-germany) is completed, orders can be placed using the DHL shipping method.

![en__orders_grid](uploads/a49a8b017962eaf9ddf2a2c8a16c0c73/en__orders_grid.png)

In order to retrieve a shipping label, a _shipment_ must be created in the admin panel.

Navigate to the _New Shipment_ page, select the items to ship, and check the _Create Shipping Label_ shipment option.

```
Sales → Orders → View → Ship
```

![en__new_shipment](uploads/6bc0d79fc1b85c6881454af4c64e7045/en__new_shipment.png)

When clicking the _Submit Shipment…_ button, the DHL packaging popup opens. This form allows to allocate the shipment's items to parcels and specify the parameters.

![en__packaging_popup_domestic](uploads/bf405e279b68c885b4ed8c603ef3d83a/en__packaging_popup_domestic.png)

> Note that item allocation to different parcels will result in multiple shipping labels with no reference to each other. So-called *multi-colli* shipments are currently not supported by DHL Parcel Germany.

The DHL packaging popup is prefilled with default values from the catalog (product attributes) and store configuration. If everything is set up properly, the shipping label is just one click away: Review the package parameters and submit using the _Create Shipping Label_ button.

For domestic shipments, the most important parameters are
* item weight
* shipping product
* package tare weight
* package dimensions (optional)

Numbers in the packaging popup (weights, dimensions, quantities, customs values, postal charges) can be entered with a decimal comma or a decimal point. A value that cannot be read is rejected with a message.

The item weight can be managed in the product catalog:

```
Catalog → Products → Edit → Weight
```

The shipping product default value can be set in the module configuration:

```
Stores → Configuration → Sales → Post & DHL Shipping → DHL Parcel Germany → Shipment Defaults → Shipping Products
```

For domestic orders, the following products are available:
* National Shipment (Paket National) for parcels up to 31.5 kg
* DHL Kleinpaket Maximum size 25 x 35.3 x 8 cm. Maximum weight 1 kg
* Deutsche Post Internetmarke products for smaller/low weight goods

> The availability of Deutsche Post shipping products depends on the [value-added services](#how-to-offer-value-added-services-for-recipients) chosen for the order and vice versa.

Packaging weight and dimensions can be configured in the module configuration:

```
Stores → Configuration → Sales → Shipping Settings → Parcel Processing → Packages
```

> If a shipment has already been created without booking a DHL shipping label, the packaging popup can be accessed again from the shipment details page:

```
Sales → Shipments → View → Shipping and Tracking Information → Create Shipping Label...
Sales → Orders → View → Shipments → View → Shipping and Tracking Information → Create Shipping Label...
```

<span class="toc-anchor anchor-level-3" id="how-to-create-international-shipping-labels-with-customs-declaration"></span>
### How to create international shipping labels with customs declaration

Creating a cross-border (international) shipment is similar to [domestic shipments](#how-to-create-a-domestic-shipping-label). When a shipment requires a customs declaration, the DHL packaging popup displays additional form fields: 

* Item customs value
* Tariff number (HS code)
* Country of origin
* Item export description
* Package customs value
* Package description
* Terms of trade
* Content type
* Content description
* Postal charges / fees
* Place of committal
* Permit number
* Attestation number
* Sender's customs reference
* Addressee's customs reference
* Electronic export notification (yes / no)

![en__packaging_popup_customs](uploads/10693e037ca4a16d88c623a99626acc9/en__packaging_popup_customs.png)

The additional parameters are prefilled with default values from the catalog (product attributes) and store configuration.

```
Catalog → Products → Edit → Item Description
Catalog → Products → Edit → HS Code
Catalog → Products → Edit → Country of Manufacture
```

```
Stores → Configuration → Sales → Post & DHL Shipping → General Configuration → Shipment Defaults
Stores → Configuration → Sales → Post & DHL Shipping → DHL Parcel Germany → Shipment Defaults
```

* Customs values are derived from the catalog prices and tax configuration and rounded to cents
* Postal charges are the order's shipping amount including tax, less refunded shipping costs. They are declared once per order: each shipment declares its share of the amount that earlier shipping labels have not declared yet. The share is computed by item weight, or by item quantity if an item of the order has no weight. The packages of a shipment split it in whole cents, and their values add up exactly.
* The packaging popup shows the postal charges of every package and updates them after each change. A value you enter is kept, and the other packages share the rest. Clear the field to have the value computed again. Postal charges accept at most two decimals and a maximum of 100000.
* Notices above the packages tell you when the values you entered exceed the remaining postal charges, or when part of the remaining postal charges is not declared in this shipment.
* Export description, HS code, and country of origin can be managed in the product catalog. Every item requires an export description; otherwise label creation fails and names the SKUs concerned.
* Item weights are declared in kilograms, also for stores that use pounds
* The package description and customs value are derived from the contained items
* The remaining parameters can be configured in the module configuration

![en__packaging_popup_postal_charges](uploads/e718bcbaa703299f21b567a5c8140856/en__packaging_popup_postal_charges.png)

The sender's _Customs Reference Numbers_ can be configured per destination country, e.g. VOEC registration number for export to Norway, EORI number for EU countries.

![en__shipmentdefaults_customsrefno](uploads/d923abf3e7c49e30d74617457fbb35ee/en__shipmentdefaults_customsrefno.png)

If customs duties and taxes were collected from the consumer during checkout, then select the PDDP service to announce that the sender handles import duties instead of the consignee. PDDP is only available for stores with EUR as base currency.

If the customs value of the items in a package is 1000 EUR or more, the _Electronic Export Notification_ is selected automatically, and DHL Warenpost International is not offered for that package. Select the option yourself for lower values only if the export was declared electronically and the export accompanying document is attached to the parcel.

Shipments to Northern Ireland (postcodes starting with BT) require no customs data. PDDP is not offered for them.


<span class="toc-anchor anchor-level-4" id="shipments-to-the-usa-and-puerto-rico"></span>
#### Shipments to the USA and Puerto Rico

US customs regulations impose additional requirements on shipments into the US customs territory (USA, Puerto Rico). The extension handles them automatically:

* Every item requires a 10-digit US customs tariff number (HTSUS code). The packaging popup validates the input. Maintain the codes in the product catalog to enable batch processing.
* The _Postal Delivery Duty Paid_ (PDDP) service is decided per package, because each package is a DHL shipment of its own. It is mandatory for packages with a customs value of up to 2,500 USD and not available above; then the recipient pays the import duties. DHL returns parcels booked the wrong way, so the extension does not create such labels. The packaging popup pre-selects or locks the service accordingly.
* Customs values and postal charges are transmitted to DHL in USD. Amounts in EUR are converted at DHL's fixed exchange rate of 0.85 EUR/USD (2,125 EUR = 2,500 USD). The value DHL receives decides about PDDP. The packaging popup itself continues to display amounts in the store's base currency.
* PDDP is only available for stores with EUR as base currency. Stores with USD base currency transmit their amounts unchanged and cannot book PDDP.
* DHL Warenpost International is not offered for shipments to the USA and Puerto Rico.

<span class="toc-anchor anchor-level-3" id="how-to-ship-to-switzerland-with-paperless-customs"></span>
### How to ship to Switzerland with Paperless Customs

With the _Paperless Customs_ service, the extension transmits the customs invoice to DHL electronically, it does not have to be attached to the parcel. The service is available for _DHL Paket International_ shipments from Germany to Switzerland. It cannot be combined with _Postal Delivery Duty Paid_ (PDDP).

> If you declared the export, the export accompanying document still has to be attached to the parcel.

The extension creates a separate invoice in English for each package. Goods, values, and weights are taken from the same customs data as the shipping label. The shipper is always the shipping origin configured in Magento, even if a [sender reference](#how-to-print-a-logo-on-shipping-labels) is configured for the label. The DHL address book entry should therefore belong to the same company, preferably with the same address. The invoice number is the shipment number, with a suffix from the second package on (e.g. `000000042-2`).

The invoice is intended for customs only and does not replace the invoice for the consumer.

<span class="toc-anchor anchor-level-4" id="set-up-signature-and-customs-data"></span>
#### Set up signature and customs data

The service requires a signature, which is printed on the invoice. It can be configured per website:

```
Stores → Configuration → Sales → Post & DHL Shipping → DHL Parcel Germany → Shipment Defaults → Customs Settings → Signature for Customs Documents
```

* Signature image (PNG or JPEG, dark signature on a white or transparent background; the margin is cut off and the image is scaled down automatically)
* Signatory name
* Signatory job title

![en__customs_signature](uploads/d507b997c70483784b599271937ad75f/en__customs_signature.png)

Signature image, signatory name and job title are sensitive configuration values: `bin/magento app:config:dump` writes them to `app/etc/env.php`, not to `app/etc/config.php`.

The invoice also shows your VAT number and the sender's customs reference. Configure at least one of them: the VAT number in the store information or the sender's customs reference for Switzerland.

```
Stores → Configuration → General → General → Store Information
Stores → Configuration → Sales → Post & DHL Shipping → DHL Parcel Germany → Shipment Defaults → Customs Settings → Customs Reference Numbers
```

If you issue a declaration of origin for preferential customs treatment, enter its wording in _Customs Settings → Preference Statement_. The text is printed on every invoice, also for products it does not apply to. You are responsible for the content.

Every item requires an export description, an HS code, and a country of origin. The HS code must have 6, 8, or 10 digits, for shipments with an export declaration 8 or 10 digits. To enable batch processing, [maintain these values in the product catalog](#how-to-create-international-shipping-labels-with-customs-declaration).

<span class="toc-anchor anchor-level-4" id="book-paperless-customs"></span>
#### Book Paperless Customs

In the packaging popup, book the service with the checkbox _Send the customs invoice to DHL electronically_. Untick the checkbox if the parcel needs original documents on paper.

![en__paperless_customs_service](uploads/4f172fd3fdac6217da4bb9c966b10843/en__paperless_customs_service.png)

To preselect the service in the packaging popup and to book it with mass action and cron as well, enable it in the module configuration:

```
Stores → Configuration → Sales → Post & DHL Shipping → DHL Parcel Germany → Shipment Defaults → Additional Services → Use Paperless Customs Service
```

If PDDP is enabled there too, Paperless Customs takes precedence for shipments to Switzerland. Without a signature, the shipment is not booked with PDDP but rejected, as described in the following note.

To find out if any details for the invoice are missing, click the _Validate Configuration_ button at the top of the _Post & DHL Shipping_ section and check the entry _Paperless Customs_.

> Without a signature, the packaging popup does not offer the service. If it is enabled in the shipment defaults, mass action and cron reject shipments to Switzerland without a signature: no shipping label is booked, and the message names the missing signature. Once the signature is stored, the label can be created in the packaging popup.

<span class="toc-anchor anchor-level-4" id="transmission-errors"></span>
#### Transmission errors

If the invoice cannot be created or transmitted to DHL, no shipping label is booked for this shipment. The error message names the reason, e.g.:

```
Paperless Customs requires the country of origin for every item. Missing for SKU: …
The customs invoice could not be uploaded to DHL: …
```

Correct the given values or try again later. The invoice is transmitted again with every attempt. To send the shipment without Paperless Customs, untick the service in the packaging popup and attach the customs documents to the parcel on paper.

The invoice supports European languages in Latin script only. If, for example, the recipient address or an export description contains other characters, the error message names the affected values.

If booking a label in the packaging popup fails, a shipment number may remain unused because it was already assigned as invoice number.

<span class="toc-anchor anchor-level-4" id="download-and-retention-of-invoices"></span>
#### Download and retention of invoices

The extension stores every invoice transmitted to DHL with the order. The invoices can be downloaded as PDF:

* on the shipment details page below the tracking numbers (invoices of this shipment),
* in the order on the _Customs Invoices_ tab (all invoices of the order). The tab is only displayed if there are invoices.

```
Sales → Shipments → View → Shipping and Tracking Information → Customs Invoices
Sales → Orders → View → Customs Invoices
```

On the shipment details page:

![en__customs_invoices](uploads/834031ec7a2cc03836ada75edc20d253/en__customs_invoices.png)

In the order:

![en__customs_invoices_order](uploads/e8ba287209e7fe499b4f9a72bbc8c612/en__customs_invoices_order.png)

An invoice is deleted when DHL confirms the [cancellation](#how-to-cancel-a-shipment) of the shipment or when the order is deleted. There is no automatic deletion after a certain time. As the merchant, you are responsible for the retention and deletion of the invoices.

If an invoice cannot be stored, the shipping label remains valid. In this case, a comment with the invoice number and the DHL shipment number is added to the shipment.

User roles with restricted access need separate permissions to manage the signature (_DHL Parcel Germany: Customs Signature_) and to download invoices (_DHL Parcel Germany: Download Customs Invoices_).

<span class="toc-anchor anchor-level-3" id="how-to-print-a-logo-on-shipping-labels"></span>
### How to print a logo on shipping labels

The DHL Business Customer Portal allows to manage address book entries for reuse.

![en__dhl_sender_address_book_menu_item](uploads/eccf5fa5f55b63395dd8e95aaace4d19/en__dhl_sender_address_book_menu_item.png)

A logo image can be uploaded to address book entries to be printed on the shipping label. In order to use one of the address book entries instead of the Magento shipping origin, set the entry's sender reference in the module configuration:

```
Stores → Configuration → Sales → Post & DHL Shipping → DHL Parcel Germany → Shipment Defaults → Sender Address Book Reference
```

> Note that this feature can only be used in production because the merchant address book cannot be accessed in sandbox mode.

<span class="toc-anchor anchor-level-3" id="how-to-access-shipping-labels"></span>
### How to access shipping labels

Shipping label PDFs can be accessed either individually per shipment or combined for multiple shipments (mass-action).

To access an individual shipment's labels, go to the shipment details page and click the _Print Shipping Label_ button in the _Shipping and Tracking Information_ section.

```
Sales → Shipments → View
Sales → Orders → View → Shipments → View
```

![en__print_shipping_label](uploads/0ea4af87d1f3ff0f64d2e741c0d797d4/en__print_shipping_label.png)

To access the shipping labels for multiple shipments at once:
* navigate to either the order list or shipment list,
* select the desired orders or shipments, and
* execute the _Print Shipping Labels_ mass action.

```
Sales → Shipments
```

![en__shipments_grid_mass_print](uploads/438afb28296543c88eb26f4a45f3f730/en__shipments_grid_mass_print.png)

```
Sales → Orders
```

![en__orders_grid_mass_print](uploads/f956d71a19ce0a1d304612ef3fcfff7a/en__orders_grid_mass_print.png)

Please note that only shipping labels which are already stored in the shop system can be accessed.

<span class="toc-anchor anchor-level-3" id="how-to-e-mail-shipping-labels"></span>
### How to e-mail shipping labels

In order to process shipping labels externally, they can be sent to an email address specified in the module configuration.

```
Stores → Configuration → Sales → Shipping Settings → Parcel Processing → Shipping Label Email
```

![en__shipping_label_email](uploads/23b51e7ed4d71ffc2087765d0fc3d8c6/en__shipping_label_email.png)

If the feature is enabled and a shipping label gets updated or added, then an email with the label attached is sent. This can be useful for e.g. email printing.

<span class="toc-anchor anchor-level-3" id="how-to-offer-value-added-services-for-recipients"></span>
### How to offer value-added services for recipients

DHL Parcel Germany offers value-added services to parcel recipients ("Wunschpaket"). The extension enables merchants to offer these services to the consumer via the module configuration:

```
Stores → Configuration → Sales → Post & DHL Shipping → DHL Parcel Germany → Shipping Services in Checkout
```

The _Parcel Announcement_ service transmits the customer's email address to DHL for delivery progress notifications. The _Drop-off Location_ and _Neighbor Delivery_ services allow customers to declare an alternate storage place for their delivery.

On the contrary, the _No Neighbor Delivery_ option allows customers to instruct a discreet dispatch of sensitive contents by excluding an alternative delivery to the neighbor.

The _Delivery Day_ service allows consumers to specify a day for their delivery. This service has extra costs which can be added to the consumer's order amount. If the additional charge is specified, it will be shown up as separate position in the order totals.

![en__service_surcharge](uploads/59e157e0e9592d73b260dd5583f64017/en__service_surcharge.png)

Some international destinations allow delivery to the _Closest Drop-Point_: a locker or parcel shop close to the given shipping address.

**GoGreen Plus:** Climate-neutral shipping with DHL GoGreen Plus. Available for domestic German shipments only. An additional charge can be configured. Note: If default authorization is enabled in the DHL business customer portal, this service will be automatically applied regardless of this store setting.

Value-added services are only available for consumers in checkout. They cannot be booked with admin orders. When creating the shipping label, the consumer's selection can only be disabled completely. It is not possible to alter the selected value (i.e. select another _Delivery Day_).

<span class="toc-anchor anchor-level-3" id="how-to-offer-pickup-location-deliveries-for-recipients"></span>
### How to offer pickup location deliveries for recipients

The extension enables consumers to choose a parcel pickup location for delivery. In checkout, an interactive map allows searching for locations where the parcel should be delivered to instead of the regular shipping address.

![en__parcel_station_search](uploads/1c4648292d2b42ad1471890ddb3eab75/en__parcel_station_search.png)

To offer pickup location delivery to consumers, configure a [MapBox API token](https://account.mapbox.com/access-tokens) for OpenStreetMap and enable the service in module configuration:

```
Stores → Configuration → Sales → Post & DHL Shipping → General Configuration → Location Finder Settings → MapBox API Token
Stores → Configuration → Sales → Post & DHL Shipping → DHL Parcel Germany → Shipping Services in Checkout → Offer Parcel Station Delivery
```

DHL Parcel Germany supports the following types of pickup locations for shipping label creation: *DHL Packstation*, *DHL postal outlet* (post office) and *DHL Parcelshop*.

Consumers must provide a *Post number* (DHL user account number) when *Packstation* delivery is selected. For *DHL postal outlet* (post office) and *DHL Parcelshop* deliveries, an email address is sufficient.

<span class="toc-anchor anchor-level-3" id="how-to-book-additional-services-for-merchants"></span>
### How to book additional services for merchants

Besides the value-added services for consumers (available during checkout), the extension allows merchants to book [additional services for shipments](https://www.dhl.de/en/geschaeftskunden/paket/leistungen-und-services/services/service-loesungen.html):

* Routing validation (print only if codeable)
* Visual check of age
* Named person only
* Recipient signature
* Return shipment
* Priority Shipping
* Postal delivery duty paid (PDDP)
* Electronic transmission of the customs invoice ([Paperless Customs](#how-to-ship-to-switzerland-with-paperless-customs))
* Additional insurance
* Bulky goods
* Retail outlet routing

_Visual check of age_, _Named person only_ and _Recipient signature_ cannot be booked together.

When creating a shipping label via the packaging popup, merchants can select which services to book with a shipment:

![en__additional_services](uploads/f60e3b83db79969122fd768051e293b1/en__additional_services.png)

To simplify recurring selection of services, default settings can be configured in module configuration:

```
Stores → Configuration → Sales → Post & DHL Shipping → DHL Parcel Germany → Shipment Defaults → Print Only If Codeable
Stores → Configuration → Sales → Post & DHL Shipping → DHL Parcel Germany → Shipment Defaults → Additional Services
```

<span class="toc-anchor anchor-level-3" id="how-to-display-selected-additional-services-in-confirmation-emails"></span>
### How to display selected additional services in confirmation emails

To display additional services chosen by the customer, add the following to your confirmation email template at the desired position:

`{{layout handle="sales_email_shipping_services" order_id=$order.entity_id area="frontend"}}` 

<span class="toc-anchor anchor-level-3" id="how-to-track-a-shipment"></span>
### How to track a shipment

The extension enables consumers and merchants to track delivery progress directly within the application. The tracking popup can be accessed through the following paths:

* Admin panel users:
  ```
  Sales → Orders → View → Shipping & Handling Information Section → Track Order
  Sales → Orders → View → Shipments → View → Shipping and Tracking Information Section → Track this shipment
  Sales → Orders → View → Shipments → View → Shipping and Tracking Information Section → [Tracking Number]
  Sales → Shipments → View → Shipping and Tracking Information Section → Track this shipment
  Sales → Shipments → View → Shipping and Tracking Information Section → [Tracking Number]
  ```
* Registered users in shop frontend:
  ```
  My Account → My Orders → Order Shipments → Track All Shipments
  My Account → My Orders → Order Shipments → Track this shipment
  My Account → My Orders → Order Shipments → [Tracking Number]
  ```
* Guests in shop frontend:
  ```
  Orders and Returns → Order Shipments → Track All Shipments
  Orders and Returns → Order Shipments → Track this shipment
  Orders and Returns → Order Shipments → [Tracking Number]
  ```

If a tracking history is available, tracking events will be displayed in the popup. Otherwise (e.g. if the shipping label has been created but not yet been scanned/processed by DHL), an external link to the DHL Track & Trace portal will be shown.

<span class="toc-anchor anchor-level-3" id="how-to-batch-process-shipments"></span>
### How to batch process shipments

Creating each shipment individually can be time-consuming for merchants with a high shipment volume. To solve this problem, the extension allows to process shipments in a batch, either manually or fully automated.

Both variants require product attributes and module configuration defaults (additional services, customs settings, etc.) to be properly set. Shipments that require merchant interaction (e.g. because item weight is not configured in the catalog) cannot be mass-processed.

Please note the following configuration:

```
Stores → Configuration → Sales → Shipping Settings → Batch Processing → Shipping Label Automation
```

<span class="toc-anchor anchor-level-4" id="mass-action"></span>
#### Mass action

To process a list of orders in a batch,

* navigate to the order list,
* select the orders to process,
* and use the _Create Shipments_ mass action.

![en__orders_grid_mass_create](uploads/218698b62d6f9aab8087a1a1c60a9c1d/en__orders_grid_mass_create.png)

<span class="toc-anchor anchor-level-4" id="interactive-mass-action"></span>
#### Interactive mass action

If configuring packaging or shipping product defaults for all orders alike is not applicable, then the interactive mass action offers an additional confirmation step to select these shipping settings per order.

To interactively process a list of orders in a batch

* enable the feature in the module configuration,
  ```
  Stores → Configuration → Sales → Shipping Settings → Batch Processing → Shipping Label Automation → Enable Interactive Mass Action
  ```
* navigate to the order list,
* select the orders to process,
* and use the _Create Shipments_ mass action.

As opposed to the regular mass action, a form page loads that allows to adjust packaging and shipping product where necessary.

![en__interactive_mass_action_form](uploads/be768a560526e3ac3d8c0f57c4563b7e/en__interactive_mass_action_form.png)

On form submission, the batch process gets executed with the selected settings instead of the configured defaults.

<span class="toc-anchor anchor-level-4" id="cron"></span>
#### Cron

To process all pending orders automatically with no interaction,

* [set up cron](https://experienceleague.adobe.com/en/docs/commerce-operations/configuration-guide/cli/configure-cron-jobs) and
* configure automated shipping label processing via
  ```
  Stores → Configuration → Sales → Shipping Settings → Batch Processing → Shipping Label Automation
  ```

When using cron for fully automated processing, it is highly recommended to keep an eye on shipment statuses to avoid accumulation of failed label requests.

<span class="toc-anchor anchor-level-4" id="batch-size-and-failed-orders"></span>
#### Batch size and failed orders

The DHL web service accepts at most 30 shipments per request. Mass action and cron send larger batches in several requests automatically, per store view. If DHL rejects a shipment, only that order fails, and DHL's reason is added to its comments history; the other orders still receive their labels. If a whole request fails, only the orders of that request fail. An order that does not pass the extension's own checks (e.g. a missing HTSUS code) or causes an unexpected error fails on its own as well.

Orders with label status _Failed_ are processed again by mass action and cron only if _Retry Failed Shipments_ is enabled:

```
Stores → Configuration → Sales → Shipping Settings → Batch Processing → Shipping Label Automation → Retry Failed Shipments
```

Alternatively, create the label for a failed order individually via _Create Shipping Label…_ on the shipment details page.

<span class="toc-anchor anchor-level-3" id="how-to-cancel-a-shipment"></span>
### How to cancel a shipment

Labels created via the DHL Parcel Germany web service are liable for costs as soon as they are manifested – no matter if they end up being used or not. The shipment manifestation happens automatically every day in the DHL Business Customer Portal.

As long as shipment orders are not manifested, they can be cancelled at no charge. To cancel a shipment's labels, go to the shipment details page and click the *Cancel Labels* button in the main actions toolbar:

```
Sales → Shipments → View
Sales → Orders → View → Shipments → View
```

If the cancellation of the shipment's tracking numbers did not entirely fail at the web service, then all DHL labels and tracks created for this shipment will be cancelled and removed. It is not possible to cancel individual labels of a multi-package shipment because Magento does not allow to recreate them individually.

Note that in the rare case of partial success (i.e. some of the shipment's tracking numbers could be cancelled but others could not) the labels and tracks will still be deleted from the system. [Customs invoices](#download-and-retention-of-invoices) are kept for packages whose cancellation was not confirmed by DHL.

DHL accepts at most 30 shipment numbers per cancellation request, larger cancellations are sent in several requests. If DHL rejects one of them, the affected packages remain active at DHL although Magento removed their tracks; the error message _Shipment … could not be cancelled_ names their shipment numbers. Cancel shipments with more than 30 packages in the [DHL Business Customer Portal](https://www.dhl-geschaeftskundenportal.de/) instead.

<span class="toc-anchor anchor-level-3" id="how-to-review-order-fulfillment-status"></span>
### How to review order fulfillment status

The Magento order status does not reflect whether or not a shipping *label* was created for an order. To overcome this, the extension introduces a separate *Label Status* column to the order list. The possible statuses are:

* *Pending*: Shipping labels for the order were either cancelled or not yet created.
* *Partial*: Shipping labels were successfully created for some order items.
* *Processed*: Shipping labels were successfully created for all order items.
* *Failed*: Shipping labels were requested but not successfully created.

To display the label status column, enable it in the *Columns* grid action:

![en__orders_grid_label_status_column](uploads/440fdff277935e664fbc3acede68cda3/en__orders_grid_label_status_column.png)

To search for particular statuses, select them in the *Filters* grid action:

![en__orders_grid_label_status_filter](uploads/b4ffd8f994493b7840dfede539364491/en__orders_grid_label_status_filter.png)

<span class="toc-anchor anchor-level-3" id="how-to-export-shipment-data"></span>
### How to export shipment data

The extension collects various data for shipping fulfillment that is not part of the default Magento data schema:

* Package options: parcel presets, customs values
* Item options: additional product attributes, customs values
* Service options: value-added services, incl. service charges

This data is collected from various sources during the order and fulfillment process:

* user input in checkout
* catalog data
* user input in admin panel
* module configuration

In order to enable third-party systems to fulfill shipments, the extension extends the schema of the Magento order.

Using the `{{baseUrl}}/V1/orders/:id` REST API call, the additional data relevant for shipping fulfillment can be found in the following fields:

* `extension_attributes.shipping_assignments.shipping.`
    * `address.extension_attributes.`
        * `nrshipping_street_name`: The name part of the shipping street
        * `nrshipping_street_number`: The number part of the shipping street
        * `nrshipping_street_supplement`: Additional street address information
    * `total.extension_attributes.`
        * `nrshipping_additional_fee`: The net service charge amount in the store currency
        * `nrshipping_additional_fee_incl_tax`: The gross service charge amount in the store currency
        * `base_nrshipping_additional_fee`: The net service charge amount in the base currency
        * `base_nrshipping_additional_fee_incl_tax`: The gross service charge amount in the base currency
    * `extension_attributes.`
        * `nrshipping_shipping_options.package`: Properties describing the parcel, e.g. weight, dimensions, customs value, electronic export notification, shipping product to use
        * `nrshipping_shipping_options.services`: Features and services to be booked with the shipment order, e.g. Cash on Delivery, Additional Insurance
* `extension_attributes.shipping_assignments.items[].`
    * `extension_attributes.`
        * `nrshipping_country_of_manufacture`: The product's country of manufacture
        * `nrshipping_hs_code`: The product's HS code
        * `nrshipping_export_description`: The product's customs description
* `extension_attributes.item_applied_taxes[type=nrshipping_fee].applied_taxes[].`
    * `percent`: tax percentage applied on service charges
    * `amount`: tax amount applied on service charges in the store currency
    * `base_amount`: tax amount applied on service charges in the base currency

<span class="toc-anchor anchor-level-3" id="how-to-offer-return-shipments"></span>
### How to offer return shipments

The extension enables merchants and consumers to create return shipment labels, either together with the regular shipping label or on demand.

> To use the returns feature in production, the DHL Business Customer account contract must include the *Returns* feature as well as a billing number for the *Returns* shipping product.

<span class="toc-anchor anchor-level-4" id="enclosed-return-label"></span>
#### Enclosed return label

A return shipment label can be requested together with the regular shipping label. This can be achieved per shipment in the packaging popup, or by default via the module configuration.

To book a return shipment label individually per shipment, select the _Return Shipment_ service in the packaging popup.

![en__enclosed_return_label_service_selection](uploads/8560e56ff4e4553bf5c9a428fbfe048f/en__enclosed_return_label_service_selection.png)

To book a return shipment label by default with mass-processed shipments, select the _Return Shipment_ service in the module configuration.

```
Stores → Configuration → Sales → Post & DHL Shipping → DHL Parcel Germany → Shipment Defaults → Additional Services → Use Return Shipment Service: Yes
```

![en__enclosed_return_label_default_setting](uploads/74a06f3ee2bcfec21fd3f7cd1d739c04/en__enclosed_return_label_default_setting.png)

The return shipment label will be available as additional page in the label PDF and can be [printed](#how-to-access-shipping-labels) and enclosed in the parcel.

<span class="toc-anchor anchor-level-4" id="on-demand-returns-in-the-admin-panel"></span>
#### On-demand returns in the admin panel

A return shipment label can be created on demand by merchants after a shipment was created. This option integrates with the native RMA feature on Magento Commerce (formerly Enterprise Edition) but is also available on Magento Open Source (formerly Community Edition). The difference between both platforms is that Magento Commerce requires to authorize a return first, while on Magento Open Source, a return shipment label can be created anytime with no prior authorization. An on-demand return shipment label can be created with DHL Parcel Germany no matter which carrier delivered the original parcel.

To enable on-demand returns, configure the *DHL Parcel Germany Returns* account credentials:

```
Stores → Configuration → Sales → Post & DHL Shipping → DHL Parcel Germany Returns
```

On Magento Commerce, refer to the [Magento Commerce RMA user documentation](https://experienceleague.adobe.com/en/docs/commerce-admin/stores-sales/order-management/returns/returns) for more information about the native RMA process.

On Magento Open Source, navigate to an order in the admin panel and click the _Create Returns_ button in the main actions toolbar. Confirm the sender address and select the items to return, then submit the form.

The new shipment with its labels can be accessed in the _Return Shipments_ tab on the order details page.

![en__return_shipments_grid](uploads/e8492679a8dcfa862774604725fe4198/en__return_shipments_grid.png)

<span class="toc-anchor anchor-level-4" id="on-demand-returns-in-the-storefront"></span>
#### On-demand returns in the storefront

On Magento Commerce, a return shipment label can be created on demand by consumers with the native RMA feature. 

```
Stores → Configuration → Sales → Sales → RMA Settings → Enable RMA on Storefront: Yes
```

If the native RMA feature is not enabled on storefront – or not available on Magento Open Source – then the leaner custom workflow can be enabled in the module configuration:

```
Stores → Configuration → Sales → Post & DHL Shipping → DHL Parcel Germany Returns → General Settings → Enabled
```

This allows the consumer to create return shipment labels from the order details page in the customer account.

```
My Account → My Orders → View Order → Create Return Label
Orders and Returns → Submit Order Data →  Create Return Label
```

![en__ondemand_return_button_guest](uploads/65b07b7931d778bc2f598cf5ddfae085/en__ondemand_return_button_guest.png)

A form opens to review the sender address and select items to return. On form submission, a new page opens with the return shipment label PDF and (in case of domestic shipments) a QR-code image. The QR code image can be used to have the label printed by a courier or a drop-off location (e.g. post office) when handing over the return shipment.

![en__ondemand_return_labels](uploads/eebb8da8e0c82bbc006bb1a693455826/en__ondemand_return_labels.png)

If the customer registered an account, then they can access the documents again in the _My Return Labels_ section.

![en__ondemand_my_return_labels_section](uploads/ebd54330511d52880cd8e76f456869d9/en__ondemand_my_return_labels_section.png)

In the admin panel, the return shipment documents can be accessed in the _Return Shipments_ tab on the order details page.

<span class="toc-anchor anchor-level-4" id="send-return-label-emails"></span>
#### Send Return Label Emails

Any return shipment documents, whether created in the admin panel or storefront, can be sent to the customer via email.

Labels for return deliveries are listed in the _Return Shipments_ tab on the order details page in the admin panel. The grid features a _Send Return Label_ action that sends the return shipment documents to the customer email address.

The default email template can be replaced by creating a custom template in _Marketing → Email Templates_. Give the template a unique name and configure it in the module configuration:

```
Stores → Configuration → Sales → Shipping Settings → Parcel Processing → Return Label Email Template
```

The email sender equals the identity configured in the _Sales Emails_ configuration:

```
Stores → Configuration → Sales → Sales Emails → Shipment → Shipment Email Sender
```

<span class="toc-anchor anchor-level-2" id="data-privacy"></span>
## Data privacy

<span class="toc-anchor anchor-level-3" id="data-transmission-to-dhl"></span>
### Data transmission to DHL

The extension sends customer data to the DHL web services for shipping fulfillment:

* In order to determine possible value-added services in checkout, the consumer's **postal code** is sent to the DHL Parcel Management API.
* In order to create a shipping label, the consumer's **shipping address** is sent to the DHL Business Customer Shipping API.
* If the *Parcel Announcement* service was chosen, the consumer's **email address** is sent to the DHL Business Customer Shipping API to notify the consumer about parcel delivery progress updates.
* If the *Pickup Location Delivery* (Packstation or Postfiliale) service was chosen, the consumer's **Postnumber** is sent to the DHL Business Customer Shipping API to notify the consumer about parcel delivery.
* If *Postfiliale* delivery service was chosen and no "Postnumber" was specified, the consumer's **email address** is sent to the DHL Business Customer Shipping API to notify the consumer about parcel delivery.
* If the *Neighbor Delivery* service was chosen, the **neighbor's address** is sent to the DHL Business Customer Shipping API to have the courier deliver the parcel to an alternate location.
* In order to book a return shipment label, the consumer's **shipping address** is sent to the DHL Returns API.
* If the *Paperless Customs* service was chosen, the customs invoice is sent to the DHL Business Customer Shipping API. It contains the consumer's **shipping address** and **ordered items** as well as the **phone number** and **email address** if these are also sent to DHL for the shipping label.

<span class="toc-anchor anchor-level-3" id="storage-in-database"></span>
### Storage in database

In addition to the Magento database schema, the extension stores consumer data in the following database tables:

* `nrshipping_recipient_street`: The `sales_order_address.street` field, split into parts (street name, street number, address addition)
* `nrshipping_quote_address_shipping_option_selection` and `nrshipping_order_address_shipping_option_selection`: value-added service details specified in checkout, e.g.
    * the consumer's "Postnumber" in case of pickup location delivery or
    * the neighbor's address in case of neighbor delivery.
* `dhlpaket_customs_invoice`: The [customs invoices](#download-and-retention-of-invoices) transmitted to DHL (PDF) with the aforementioned consumer data

<span class="toc-anchor anchor-level-3" id="storage-in-log-files"></span>
### Storage in log files

If logging has been enabled, the DHL log files in the Magento log directory may also contain the aforementioned data. Logging should be enabled for troubleshooting only, and the log files should be cleared regularly.

<span class="toc-anchor anchor-level-3" id="cookies-and-local-storage"></span>
### Cookies and Local Storage

The extension saves an entry named `nrshipping_data_storage` in the Local Storage of the browser. This is used to save the selected value-added DHL services (e.g. delivery day) during the checkout process. The extension explicitly does not set cookies in the browser.

<span class="toc-anchor anchor-level-2" id="troubleshooting"></span>
## Troubleshooting

The *Label Status* column in the orders grid indicates when a label creation failed. This section describes different ways to track down and fix error causes. In case of any questions not answered in this section, please have a look at the [Support Portal (FAQ)](https://dhl.support.lufox.de/).

<span class="toc-anchor anchor-level-3" id="review-response-messages"></span>
### Review response messages

Error responses from the DHL web service are added to the order comments history.

![en__error_message_comments_history](uploads/17ed199f7c545f13888ec416111aa8a7/en__error_message_comments_history.png)

The accuracy of the message depends on the type of error. In cases where only a generic error message was added, the exact failure cause of an order with label status _Failed_ can be obtained by processing that particular order individually:

* When shipping an order manually via the packaging popup, the error message from the web service is immediately visible.

  ![en__error_message_packaging_popup](uploads/1c499ce506fd44cd1b6ca2047aa96e76/en__error_message_packaging_popup.png)

* When shipping via the *Create Shipments* mass-action, the error cause(s) for the particular order is displayed above the orders listing.

  ![en__error_message_orders_grid](uploads/99c2b39d67276d6ee0afcae07bfb0bc6/en__error_message_orders_grid.png)

In rare cases, the communication to the DHL Parcel Germany web service times out _after_ the shipping label has been created in the DHL Business Customer Portal. This is indicated by the following error message:

```
No response received from web service. If a label was created in the DHL Business Customer Portal, please cancel it and try again.
```

In this case, it is advised to log in to your [DHL business customer account](https://www.dhl-geschaeftskundenportal.de/) and, if a label was created for the respective order, cancel it there. Afterwards, book the label again in the admin panel to access the PDF file and tracking history from within the Magento instance.

<span class="toc-anchor anchor-level-3" id="shipments-cancelled-after-a-processing-error"></span>
### Shipments cancelled after a processing error

If DHL created a shipment but the extension cannot process it, e.g. because the label document cannot be read, the extension cancels the shipment at DHL. The error message names the DHL shipment number and the outcome:

```
Label for DHL shipment … could not be processed. The shipment was cancelled at DHL.
Label for DHL shipment … could not be processed. Please cancel it in the DHL business customer portal.
```

In the packaging popup, the message is displayed directly. Mass action and cron add it as shipment comment and mark the order as _Failed_; the other orders of the batch are processed as usual. Shipment numbers that could not be cancelled are logged to `var/log/system.log`, the cause of the error to `var/log/exception.log`. Please cancel those shipments in the [DHL Business Customer Portal](https://www.dhl-geschaeftskundenportal.de/). For shipments with Paperless Customs, the [invoice](#download-and-retention-of-invoices) remains in the order's _Customs Invoices_ tab, even if no shipment was created.

If an error occurs in a later processing step, after Magento received the label (e.g. while rendering the label in the admin panel or saving the shipment), the shipment is not cancelled automatically. In this case Magento stores neither label nor tracking number, but the shipment is active at DHL. Find it in the DHL Business Customer Portal by its shipment reference, the order number, and cancel it there.

<span class="toc-anchor anchor-level-3" id="review-log-files"></span>
### Review log files

The extension can be configured to log web service communication. Navigate to the module configuration and enable logging.

```
Stores → Configuration → Sales → Post & DHL Shipping → DHL Parcel Germany → General Settings → Logging: Yes
Stores → Configuration → Sales → Post & DHL Shipping → DHL Parcel Germany → General Settings → Log Level
Stores → Configuration → Sales → Post & DHL Shipping → DHL Parcel Germany Returns → General Settings → Logging: Yes
Stores → Configuration → Sales → Post & DHL Shipping → DHL Parcel Germany Returns → General Settings → Log Level
Stores → Configuration → Sales → Post & DHL Shipping → Deutsche Post Internetmarke → General Settings → Logging: Yes
Stores → Configuration → Sales → Post & DHL Shipping → Deutsche Post Internetmarke → General Settings → Log Level
```

The *Log Level* setting allows to filter the messages by severity:

* Errors: Requests that failed to create a label
* Warnings: *Errors* + Requests that succeeded to create a label, but with issues solved at the web service
* Info: *Errors* + *Warnings* + Requests that succeeded to create a label with no issues

Log files can be found in the Magento log directory:

* `var/log/dhl_paket.log`
* `var/log/dhl_paket_returns.log`
* `var/log/deutschepost_internetmarke.log`

<span class="toc-anchor anchor-level-3" id="resolving-errors"></span>
### Resolving errors

Once the error cause is known, the input data can be corrected to successfully create a label. The relevant data sets for shipping label creation are:

* Module configuration
* Shipping address
* Shipping options

In the **module configuration**, make sure the DHL Business Customer account data (user, password, EKP) are properly configured. Participation numbers must be set according to the account contract positions. The contract position billing number consists of *EKP*, *Procedure* and *Participation.* Example:

| Billing Number | EKP          | Procedure    | Participation |
|----------------|------------|--------------|---------------|
| 22222222220101 | 2222222222 | 01 (V01PAK)  | 01                |
| 22222222225302 | 2222222222 | 53 (V53WPAK) | 02                |
| 22222222220703 | 2222222222 | 07 (V07PAK)  | 03                |

The consumer's **shipping address** can be edited in the order's *Address Information* section. Editing the address will trigger a mechanism to split the street into separate street name and house number fields. If that mechanism fails or does not lead to the desired result, the split address can be edited manually.

![en__address_edit](uploads/ff787af4176ae4e93e38187dfb402cf7/en__address_edit.png)

The _Print Only If Codeable_ option controls whether a shipping label should be booked even though address validation errors occur. If this option is enabled, any validation error will prevent the label from being created. If disabled, the DHL web service will attempt to correct minor mistakes in the address, if possible.

**Shipping options** (e.g. wrong weight or invalid service selections) can be corrected by shipping an order manually using the packaging popup.

Before sending a request, the extension checks the values against the limits of the DHL web service. Required values that DHL does not accept are reported with the field and its limit (_DHL does not accept the following values. Please correct them: …_). Optional values above the limits are shortened or left out.

<span class="toc-anchor anchor-level-2" id="uninstallation"></span>
## Uninstallation

Please see the file `README.md` for detailed uninstallation instructions.

<span class="toc-anchor anchor-level-2" id="technical-support"></span>
## Technical Support

In case of questions or problems, please have a look at the Support Portal (FAQ) first: https://dhl.support.lufox.de

If the problem cannot be resolved, you can contact the support team via the Support Portal or by sending an email to <dhl.support@lufox.de>