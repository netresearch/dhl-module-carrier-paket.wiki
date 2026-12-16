<span class="toc-anchor anchor-level-1" id="post-%26-dhl-shipping-f%C3%BCr-magento-2"></span>
# Post & DHL Shipping für Magento 2

Mit der Extension Post & DHL Shipping für Magento 2 können Händler, die aus Deutschland versenden, Sendungen mit DHL Paket und Deutsche Post abwickeln. Versandlabels können gebucht und storniert werden. Der Lieferfortschritt kann über die integrierte Tracking-Funktion verfolgt werden. Retourenaufkleber können durch Händler oder Kunden erzeugt werden.

<div class="toc">
<ul>
<li>
<a href="#installation">Installation</a>
<ul>
<li>
<a href="#migration-von-dhl-shipping-version-1">Migration von DHL Shipping Version 1</a>
</ul>
</li>
<li>
<a href="#anforderungen-f%C3%BCr-produktivbetrieb">Anforderungen für Produktivbetrieb</a>
</li>
<li>
<a href="#szenarien">Szenarien</a>
<ul>
<li>
<a href="#checkout-mit-dhl-paket">Checkout mit DHL Paket</a>
<ul>
<li>
<a href="#store-konfiguration">Store-Konfiguration</a>
</li>
<li>
<a href="#konfiguration-der-versandkosten">Konfiguration der Versandkosten</a>
</li>
<li>
<a href="#modulkonfiguration">Modulkonfiguration</a>
</ul>
</li>
<li>
<a href="#nutzung-von-nachnahme-%28cash-on-delivery%2C-cod%29">Nutzung von Nachnahme (Cash on Delivery, CoD)</a>
<ul>
<li>
<a href="#bankkonto-einrichten">Bankkonto einrichten</a>
</li>
<li>
<a href="#zahlarten-zuweisen">Zahlarten zuweisen</a>
</ul>
</li>
<li>
<a href="#erstellen-eines-nationalen-versandauftrags">Erstellen eines nationalen Versandauftrags</a>
</li>
<li>
<a href="#erstellen-eines-internationalen-versandauftrags-mit-zollpapieren">Erstellen eines internationalen Versandauftrags mit Zollpapieren</a>
<ul>
<li>
<a href="#sendungen-in-die-usa-und-nach-puerto-rico">Sendungen in die USA und nach Puerto Rico</a>
</ul>
</li>
<li>
<a href="#versand-in-die-schweiz-mit-paperless-customs">Versand in die Schweiz mit Paperless Customs</a>
<ul>
<li>
<a href="#unterschrift-und-zolldaten-einrichten">Unterschrift und Zolldaten einrichten</a>
</li>
<li>
<a href="#paperless-customs-buchen">Paperless Customs buchen</a>
</li>
<li>
<a href="#fehler-bei-der-%C3%BCbermittlung">Fehler bei der Übermittlung</a>
</li>
<li>
<a href="#rechnungen-herunterladen-und-aufbewahren">Rechnungen herunterladen und aufbewahren</a>
</ul>
</li>
<li>
<a href="#aufdruck-eines-logos-auf-das-versandlabel">Aufdruck eines Logos auf das Versandlabel</a>
</li>
<li>
<a href="#zugriff-auf-versandlabel">Zugriff auf Versandlabel</a>
</li>
<li>
<a href="#versandlabel-per-e-mail-versenden">Versandlabel per E-Mail versenden</a>
</li>
<li>
<a href="#dhl-zusatzservices-anbieten-%28f%C3%BCr-k%C3%A4ufer%29">DHL-Zusatzservices anbieten (für Käufer)</a>
</li>
<li>
<a href="#lieferungen-an-dhl-abholorte-%28f%C3%BCr-k%C3%A4ufer%29">Lieferungen an DHL-Abholorte (für Käufer)</a>
</li>
<li>
<a href="#buchen-weiterer-services-%28f%C3%BCr-h%C3%A4ndler%29">Buchen weiterer Services (für Händler)</a>
</li>
<li>
<a href="#dhl-zusatzservices-in-bestellbest%C3%A4tigungs--und-versandbest%C3%A4tigungsemail">DHL-Zusatzservices in Bestellbestätigungs- und Versandbestätigungsemail</a>
</li>
<li>
<a href="#sendungsverfolgung-%28tracking%29">Sendungsverfolgung (Tracking)</a>
</li>
<li>
<a href="#massenverarbeitung-von-sendungen">Massenverarbeitung von Sendungen</a>
<ul>
<li>
<a href="#massenaktion">Massenaktion</a>
</li>
<li>
<a href="#interaktive-massenaktion">Interaktive Massenaktion</a>
</li>
<li>
<a href="#cron">Cron</a>
</li>
<li>
<a href="#anzahl-je-anfrage-und-fehlgeschlagene-bestellungen">Anzahl je Anfrage und fehlgeschlagene Bestellungen</a>
</ul>
</li>
<li>
<a href="#stornieren-von-sendungen">Stornieren von Sendungen</a>
</li>
<li>
<a href="#%C3%BCberblick-%C3%BCber-den-label-status-von-bestellungen">Überblick über den Label-Status von Bestellungen</a>
</li>
<li>
<a href="#export-von-versandinformationen">Export von Versandinformationen</a>
</li>
<li>
<a href="#erstellung-von-retouren">Erstellung von Retouren</a>
<ul>
<li>
<a href="#beilegeretoure">Beilegeretoure</a>
</li>
<li>
<a href="#online-retoure-im-h%C3%A4ndlerbereich">Online-Retoure im Händlerbereich</a>
</li>
<li>
<a href="#online-retoure-im-kundenbereich">Online-Retoure im Kundenbereich</a>
</li>
<li>
<a href="#versenden-von-retourenlabels-via-e-mail">Versenden von Retourenlabels via E-Mail</a>
</ul>
</li>
</ul>
</li>
<li>
<a href="#datenschutz">Datenschutz</a>
<ul>
<li>
<a href="#daten%C3%BCbertragung-an-dhl">Datenübertragung an DHL</a>
</li>
<li>
<a href="#speicherung-in-datenbank">Speicherung in Datenbank</a>
</li>
<li>
<a href="#speicherung-in-logdateien">Speicherung in Logdateien</a>
</li>
<li>
<a href="#cookies-und-local-storage">Cookies und Local Storage</a>
</ul>
</li>
<li>
<a href="#fehlerbehebung">Fehlerbehebung</a>
<ul>
<li>
<a href="#webservice-antworten-pr%C3%BCfen">Webservice-Antworten prüfen</a>
</li>
<li>
<a href="#stornierung-nach-einem-verarbeitungsfehler">Stornierung nach einem Verarbeitungsfehler</a>
</li>
<li>
<a href="#log-dateien-pr%C3%BCfen">Log-Dateien prüfen</a>
</li>
<li>
<a href="#fehler-beheben">Fehler beheben</a>
</ul>
</li>
<li>
<a href="#deinstallation">Deinstallation</a>
</li>
<li>
<a href="#technischer-support">Technischer Support</a>
</li>
</ul>
</div>

<span class="toc-anchor anchor-level-2" id="installation"></span>
## Installation

Die Post & DHL Shipping-Extension für Magento 2 besteht aus mehreren Paketen. Als Integrator erhalten Sie das [Composer-Metapackage](https://getcomposer.org/doc/04-schema.md#type) `dhl/shipping-m2` vom [Adobe Commerce Marketplace](https://commercemarketplace.adobe.com/dhl-shipping-m2.html), das die Zusammensetzung der erforderlichen Pakete definiert. Installieren Sie es mit Composer, wie unter [Manage third-party extensions](https://experienceleague.adobe.com/en/docs/commerce-operations/installation-guide/tutorials/extensions) beschrieben.

Es wird empfohlen, das ergänzende Modul [`netresearch/module-shipping-inventory`](https://packagist.org/packages/netresearch/module-shipping-inventory) zu installieren, falls die Anpassung des Multi-Source-Lagerbestands (Magento Inventory, MSI) während der Erstellung von Sendungen und Versandetiketten nicht korrekt funktioniert.

<span class="toc-anchor anchor-level-3" id="migration-von-dhl-shipping-version-1"></span>
### Migration von DHL Shipping Version 1

Wenn Sie DHL Shipping auf Version 2 aktualisieren, dann werden die wesentlichen Daten automatisch übernommen:

* Konfigurationseinstellungen
* Produktattribute
* Sendungsdaten bestehender Bestellungen

Es wird dennoch dringend empfohlen, insbesondere die Modulkonfiguration nach der Aktualisierung zu überprüfen:

```
Stores → Konfiguration → Verkäufe → Versandeinstellungen
Stores → Konfiguration → Verkäufe → Versenden mit Post & DHL
```

<span class="toc-anchor anchor-level-2" id="anforderungen-f%C3%BCr-produktivbetrieb"></span>
## Anforderungen für Produktivbetrieb

Die Extension kommuniziert mit verschiedenen Webservices. Die Integration von DHL Paket kann im Sandbox-Modus getestet werden.

Deutsche Post Internetmarke bietet keinen Sandbox-Zugriff.

Um DHL Paket im Produktivbetrieb nutzen zu können, ist ein DHL-Geschäftskundenvertrag erforderlich. Ein Konto bei DHL Paket Deutschland kann über das [DHL Registrierungsformular](https://www.dhl.de/de/geschaeftskunden/paket/kunde-werden/angebot-dhl-geschaeftskunden-online.html) eingerichtet werden.

Die folgenden Angaben sind zur Konfiguration der Extension erforderlich:

```
Stores → Konfiguration → Verkäufe → Versenden mit Post & DHL → DHL Paket → Kontoeinstellungen
Stores → Konfiguration → Verkäufe → Versenden mit Post & DHL → DHL Paket Retouren → Kontoeinstellungen
```

* Benutzername
* Passwort (Signatur)
* EKP (DHL Kundennummer)
* Teilnahmenummern

![de__account_settings](uploads/828834a62423715425a8ca765f37e311/de__account_settings.png)

Um Deutsche Post Internetmarke nutzen zu können, ist ein Portokasse-Guthabenkonto erforderlich. Dieses können Sie über das [Portokasse-Registrierungsformular](https://portokasse.deutschepost.de/portokasse/#!/register/) erstellen.

```
Stores → Konfiguration → Verkäufe → Versenden mit Post & DHL → Deutsche Post Internetmarke → Kontoeinstellungen
```

Sobald die Zugangsdaten zur Portokasse konfiguriert sind, rufen Sie in der _Grundkonfiguration_ über _Druckformate aktualisieren_ und _Produktliste aktualisieren_ die Druckformate und Versandprodukte ab. Wählen Sie anschließend ein _Druckformat_ aus – ohne Druckformat lassen sich keine Internetmarke-Labels erstellen.

Die Produktliste stammt aus der Products API der Deutschen Post. Ein wöchentlicher Cronjob hält sie aktuell; mit _Produktliste aktualisieren_ laden Sie sie sofort, etwa nach einem Update der Extension. Die Liste enthält auch die Produkte _Warensendung 2.000_, _Großbrief Integral + Einschreiben + Rückschein_ und _Maxibrief Integral + Einschreiben + Rückschein_.

![de__dpim_basic_settings](uploads/3ae2cd1f75bd60bc1a52efefa1e6a206/de__dpim_basic_settings.png)

<span class="toc-anchor anchor-level-2" id="szenarien"></span>
## Szenarien

Im folgenden Abschnitt werden allgemeine Anwendungsfälle für die Versandabwicklung beschrieben. Die einzelnen Kapitel erläutern die Anforderungen und Abläufe.

<span class="toc-anchor anchor-level-3" id="checkout-mit-dhl-paket"></span>
### Checkout mit DHL Paket

<span class="toc-anchor anchor-level-4" id="store-konfiguration"></span>
#### Store-Konfiguration

Die Extension unterstützt nur den Versand aus Deutschland. Es ist wichtig, die Store-Konfiguration dementsprechend vorzunehmen:

```
Stores → Konfiguration → Allgemein → Allgemein → Store-Information
```
* Store Name
* Store Kontakt Telefon
```
Stores → Konfiguration → Verkäufe → Versandeinstellungen → Ursprung
```
* Land (muss Deutschland sein)
* Region / Bundesland
* Postleitzahl
* Stadt
* Adresse

Beachten Sie, dass alle Adressen gültig sein müssen. Daten wie "Teststr. 123" funktionieren nicht.

<span class="toc-anchor anchor-level-4" id="konfiguration-der-versandkosten"></span>
#### Konfiguration der Versandkosten

Um den DHL-Versand für Kunden anbieten zu können, muss mindestens eine Versandmethode konfiguriert und mit der Extension verknüpft sein. Navigieren Sie zum Konfigurieren einer Versandart zum Abschnitt _Versandarten_. Im folgenden Beispiel wird die integrierte Versandmethode _Flat Rate (Festpreis)_ verwendet.

Gehen Sie in die Konfiguration der Versandart _Flat Rate_:

```
Stores → Konfiguration → Verkäufe → Versandarten → Flat Rate (Festpreis)
```

Die anfallenden *Versandkosten* richten sich nach Ihrem individuellen Vertrag. Den *Versandpreis*, der dem Kunden berechnet wird, konfigurieren Sie je nach Möglichkeit der verwendeten Versandart. Stellen Sie sicher, dass die Versandart selbst (in diesem Beispiel _Flat Rate_) **nicht aktiviert** ist.

![de__flatrate_settings](uploads/1fb03d3039d62a3fa47deae1dbcf51cf/de__flatrate_settings.png)

<span class="toc-anchor anchor-level-4" id="modulkonfiguration"></span>
#### Modulkonfiguration

Navigieren Sie in die Konfiguration der Versandart _DHL Paket_:

```
Stores → Konfiguration → Verkäufe → Versenden mit Post & DHL → DHL Paket
```

Aktivieren Sie die Extension im Abschnitt _Allgemeine Einstellungen → Aktiviert_.

Wählen Sie im Abschnitt _Checkout-Darstellung_ die Offline-Versandart aus, die für die Kostenberechnung verwendet werden soll (in diesem Beispiel _Flat Rate_).

![de__paket_checkout_presentation](uploads/1f381d1ddf8b6f8d4e92643a993d540a/de__paket_checkout_presentation.png)

<span class="toc-anchor anchor-level-3" id="nutzung-von-nachnahme-%28cash-on-delivery%2C-cod%29"></span>
### Nutzung von Nachnahme (Cash on Delivery, CoD)

DHL Paket bietet die Zustellung von Paketsendungen per Nachnahme (Cash on Delivery) an. Der eingezogene Betrag wird auf das im DHL Geschäftskundenportal konfigurierte Standard-Bankkonto überwiesen.

<span class="toc-anchor anchor-level-4" id="bankkonto-einrichten"></span>
#### Bankkonto einrichten

Gehen Sie im DHL Geschäftskundenportal in den Abschnitt:

```
Paket & Waren → Versenden → Einstellungen → Nachnahme
```

![de__cod_bank_account](uploads/a1b91b7458fc3be478ef501f91534d36/de__cod_bank_account.png)

Um eingehende Zahlungen den Bestellungen zuordnen zu können, kann in der Modulkonfiguration der *Verwendungszweck* (mit Platzhaltern) eingegeben werden. Diese Informationen erscheinen auf dem Kontoauszug.

```
Stores → Konfiguration → Verkäufe → Versandeinstellungen → Sendungsverarbeitung → Verwendungszweck Nachnahmezahlung
```

![de__cod_reason_for_payment](uploads/766e52969ca9e5df525c39a0e96e70b4/de__cod_reason_for_payment.png)

> Der DHL Paket Webservice nimmt zwei Verwendungszweckzeilen mit je 35 Zeichen an. Die Extension teilt den Verwendungszweck zwischen den Wörtern auf; was über 70 Zeichen hinausgeht, wird abgeschnitten. Konfigurieren Sie die Platzhalter so, dass die Gesamtlänge diese Grenze nicht überschreitet.

<span class="toc-anchor anchor-level-4" id="zahlarten-zuweisen"></span>
#### Zahlarten zuweisen

In der Modulkonfiguration müssen Nachnahmezahlarten explizit als solche markiert werden. Wenn der Kunde eine Bestellung mit einer dieser Zahlarten aufgibt, ist auf dem Versandetikett ein Nachnahme-Indikator (schwarzes Dreieck) zu sehen, und der Paketbote holt die Zahlung beim Empfänger ab.

```
Stores → Konfiguration → Verkäufe → Versandeinstellungen → Sendungsverarbeitung → Nachnahmezahlungsmethoden
```

Wählen Sie die Zahlart(en) für Nachnahmezahlungen aus.

![de__cod_payment_methods](uploads/fe172374332dd09fa8cb5d04ac8d17af/de__cod_payment_methods.png)

Zahlarten, die hier mit Nachnahme verknüpft wurden, werden im Checkout automatisch ausgeblendet, wenn:
* Nachnahmezahlungen für das Empfängerland nicht verfügbar sind, oder
* Zusatzservices gewählt wurden, die mit Nachnahme nicht kompatibel sind (z.B. Zustellung an Nachbarn)

> Beachten Sie, dass Nachnahmesendungen nicht in mehrere Teilsendungen (Partial Shipments) aufgeteilt werden können.

<span class="toc-anchor anchor-level-3" id="erstellen-eines-nationalen-versandauftrags"></span>
### Erstellen eines nationalen Versandauftrags

Sofern die [Konfiguration der Extension](#checkout-mit-dhl-paket) vollständig ist, können Bestellungen mit der DHL Versandart angelegt werden.

![de__orders_grid](uploads/6d6d434505dd1b72564ad2cb2d14c819/de__orders_grid.png)

Um ein Versandlabel zu erstellen, muss eine _Sendung_ (Lieferung) im Adminpanel erstellt werden.

Navigieren Sie zur Seite _Neue Sendung_, wählen Sie die zu versendenden Artikel aus und aktivieren Sie die Checkbox _Versandetikett erstellen_ (Create shipping labels).

```
Verkäufe → Bestellungen → Ansehen → Versenden
```

![de__new_shipment](uploads/4c04665c1e2dccd1f3beaa6a5a30508f/de__new_shipment.png)

Wenn Sie auf die Schaltfläche _Lieferschein erstellen…_ (Submit shipment) klicken, wird das Packaging-Popup geöffnet. Hier können die gewählten Artikel einzelnen Paketen zugeordnet und Sendungsparameter angegeben werden.

![de__packaging_popup_domestic](uploads/cdefc42a649c188779ade9a4f77657d4/de__packaging_popup_domestic.png)

> Beachten Sie, dass die Zuordnung von Artikeln zu verschiedenen Paketen zu mehreren Versandlabeln ohne Bezug zueinander führt. Sogenannte *Multi-Colli*-Sendungen werden derzeit nicht von DHL Paket unterstützt.

Das DHL Packaging-Popup ist mit Standardwerten aus dem Katalog (Produktattribute) und der Store-Konfiguration vorbelegt. Wenn alles richtig eingestellt ist, ist das Versandetikett nur einen Klick entfernt: Überprüfen Sie die Paket-Einstellungen und klicken Sie auf die Schaltfläche "Versandetikett erstellen".

Für nationale Sendungen sind die wichtigsten Parameter:
* Artikelgewicht
* Versandprodukt
* Verpackungsgewicht (Tara)
* Verpackungsmaße (optional)

Zahlen im Packaging-Popup (Gewichte, Maße, Mengen, Zollwerte, Versandkosten) können Sie mit Dezimalkomma oder Dezimalpunkt eingeben. Werte, die sich nicht als Zahl lesen lassen, lehnt das Popup mit einer Meldung ab.

Das Artikelgewicht kann (und sollte) im Produktkatalog verwaltet werden:

```
Katalog → Produkte → Bearbeiten → Gewicht
```

Der Standardwert für das Versandprodukt kann in der Modulkonfiguration eingestellt werden:

```
Stores → Konfiguration → Verkäufe → Versenden mit Post & DHL → DHL Paket → Voreinstellungen für Lieferungen → Versandprodukte
```

Für nationale Sendungen stehen folgende Versandprodukte zur Verfügung:
* Paket National für Sendungen bis 31,5 kg
* DHL Kleinpaket Maxgröße 25 x 35,3 x 8 cm. Maximalgewicht 1kg
* Deutsche Post Internetmarke für kleinere/leichtere Sendungen

> Die Verfügbarkeit der Internetmarke-Versandprodukte hängt von den gewählten [Zusatzservices](#dhl-zusatzservices-anbieten-für-käufer) ab, die buchbaren [Zusatzservices](#buchen-weiterer-services-für-händler) vom ausgewählten Versandprodukt.

Verpackungsgewicht und -abmessungen können in der Modulkonfiguration eingestellt werden:

```
Stores → Konfiguration → Verkäufe → Versandeinstellungen → Sendungsverarbeitung → Paketgrößen
```

> Wenn bereits eine Sendung (Lieferung) ohne Buchung eines DHL-Versandetiketts erstellt wurde, können Sie das DHL Packaging-Popup auch nachträglich über die Seite mit den Sendungsdetails aufrufen:

```
Verkäufe → Lieferungen → Anzeigen → Versand und Tracking Information → Versandetikett erstellen...
Verkäufe → Bestellungen → Anzeigen → Lieferungen → Anzeigen → Versand und Tracking Information → Versandetikett erstellen...
```

<span class="toc-anchor anchor-level-3" id="erstellen-eines-internationalen-versandauftrags-mit-zollpapieren"></span>
### Erstellen eines internationalen Versandauftrags mit Zollpapieren

Die Erstellung einer internationalen Sendung ähnelt einer [nationalen Sendung](#erstellen-eines-nationalen-versandauftrags). Wenn eine Sendung Zollpapiere erfordert, erscheinen im DHL Packaging-Popup zusätzliche Eingabefelder:
* Zollwert
* Tarifnummer (HS Code)
* Ursprungsland
* Exportbeschreibung (pro Artikel)
* Zollwert des Pakets
* Paketbeschreibung
* Handelsklauseln
* Inhaltskategorie
* Beschreibung des Inhalts
* Versandkosten / Gebühren
* Einlieferungsstelle
* Genehmigungs-Nummer
* Bescheinigungs-Nummer
* Zollreferenz des Absenders
* Zollreferenz des Empfängers
* Elektronische Export-Benachrichtigung (ja / nein)

![de__packaging_popup_customs](uploads/a51fb714a792be215e20ed39b5280bc1/de__packaging_popup_customs.png)

Die zusätzlichen Angaben sind mit Standardwerten aus Katalog (Produkt-Attribute) und Modulkonfiguration vorbefüllt.

```
Katalog → Produkte → Bearbeiten → Item Export Description
Katalog → Produkte → Bearbeiten → HS Code
Katalog → Produkte → Bearbeiten → Herstellungsland
```

```
Stores → Konfiguration → Verkäufe → Versenden mit Post & DHL → Allgemeine Konfiguration → Voreinstellungen für Lieferungen
Stores → Konfiguration → Verkäufe → Versenden mit Post & DHL → DHL Paket → Voreinstellungen für Lieferungen
```

* Zollwert wird berechnet aus Artikelpreisen und Steuerkonfiguration und auf Cent gerundet
* Als Versandkosten gelten die Versandkosten der Bestellung inklusive Steuer, abzüglich erstatteter Versandkosten. Sie werden je Bestellung einmal angegeben: Jede Lieferung meldet ihren Anteil an dem Betrag, den frühere Versandetiketten noch nicht gemeldet haben. Der Anteil richtet sich nach dem Artikelgewicht – hat ein Artikel der Bestellung kein Gewicht, nach der Stückzahl. Auf die Pakete einer Lieferung wird er centgenau aufgeteilt, ohne dass dabei ein Cent verloren geht.
* Das Packaging-Popup zeigt die Versandkosten jedes Pakets an und aktualisiert sie nach jeder Änderung. Einen von Hand eingetragenen Wert behält es bei, die übrigen Pakete teilen sich den Rest. Leeren Sie das Feld, wird der Wert wieder berechnet. Erlaubt sind höchstens zwei Nachkommastellen und ein Höchstwert von 100000.
* Hinweise über den Paketen zeigen an, wenn die von Hand eingetragenen Werte die restlichen Versandkosten übersteigen oder ein Teil der restlichen Versandkosten in dieser Lieferung nicht gemeldet wird.
* Exportbeschreibung, HS-Code und Ursprungsland können im Katalog verwaltet werden. Jeder Artikel braucht eine Exportbeschreibung, sonst schlägt die Label-Erstellung fehl und nennt die betroffenen SKUs.
* Artikelgewichte werden in Kilogramm übermittelt, auch wenn der Shop mit Pfund arbeitet
* Paketbeschreibung basiert auf den einzelnen Artikeln
* Die übrigen Parameter können in der Modulkonfiguration eingestellt werden

![de__packaging_popup_postal_charges](uploads/e29b78a4e89a1c9d3f511e002bb4289c/de__packaging_popup_postal_charges.png)

Die _Kennnummern für Zollzwecke_ des Absenders kann je Zielland konfiguriert werden, bspw. VOEC-Nummer für den Versand nach Norwegen oder EORI-Nummer für EU-Länder.

![de__shipmentdefaults_customsrefno](uploads/2f181b9a35b0c4918641fac135765ddb/de__shipmentdefaults_customsrefno.png)

Sollten Sie anfallende Steuern und Abgaben bereits im Checkout vom Kunden erhoben haben, dann wählen Sie den Service _Postal Delivery Duty Paid_ (PDDP), damit der Versender anstelle des Empfängers die Abgaben abführt. PDDP steht nur Shops mit der Basiswährung EUR zur Verfügung.

Beträgt der Zollwert der Artikel eines Pakets 1000 EUR oder mehr, wählt die Extension _Sendung mit Ausfuhranmeldung_ automatisch aus; DHL Warenpost International wird für dieses Paket dann nicht angeboten. Bei geringeren Werten wählen Sie die Option nur selbst aus, wenn die Ausfuhr elektronisch angemeldet wurde und das Ausfuhrbegleitdokument am Paket angebracht ist.

Sendungen nach Nordirland (Postleitzahlen beginnend mit BT) brauchen keine Zolldaten. PDDP wird für sie nicht angeboten.


<span class="toc-anchor anchor-level-4" id="sendungen-in-die-usa-und-nach-puerto-rico"></span>
#### Sendungen in die USA und nach Puerto Rico

Für Sendungen in das US-Zollgebiet (USA, Puerto Rico) gelten zusätzliche Zollvorgaben, die die Extension automatisch umsetzt:

* Jeder Artikel benötigt eine 10-stellige US-Zolltarifnummer (HTSUS-Code). Das Packaging-Popup validiert die Eingabe. Für die Stapelverarbeitung müssen die Codes im Produktkatalog gepflegt sein.
* Über den Service _Postal Delivery Duty Paid_ (PDDP) wird je Paket entschieden, denn jedes Paket ist bei DHL eine eigene Sendung. Bis zu einem Zollwert von 2.500 USD ist PDDP Pflicht, darüber nicht verfügbar; dann zahlt der Empfänger die Einfuhrabgaben. Falsch gebuchte Pakete schickt DHL zurück, deshalb erstellt die Extension für sie kein Label. Das Packaging-Popup wählt den Service entsprechend vor bzw. sperrt ihn.
* Zollwerte und Versandkosten/Gebühren werden in USD an DHL übermittelt. EUR-Beträge rechnet die Extension zum festen DHL-Kurs von 0,85 EUR/USD um (2.125 EUR = 2.500 USD). Maßgeblich für PDDP ist der Wert, den DHL erhält. Das Packaging-Popup zeigt Beträge weiterhin in der Basiswährung des Shops an.
* PDDP steht nur Shops mit der Basiswährung EUR zur Verfügung. Shops mit der Basiswährung USD übermitteln ihre Beträge unverändert und können PDDP nicht buchen.
* DHL Warenpost International wird für Sendungen in die USA und nach Puerto Rico nicht angeboten.

<span class="toc-anchor anchor-level-3" id="versand-in-die-schweiz-mit-paperless-customs"></span>
### Versand in die Schweiz mit Paperless Customs

Mit dem Service _Paperless Customs_ übermittelt die Extension die Rechnung für Zollzwecke elektronisch an DHL, sie muss nicht am Paket angebracht werden. Der Service ist für Sendungen mit _DHL Paket International_ aus Deutschland in die Schweiz verfügbar. Er kann nicht mit _Postal Delivery Duty Paid_ (PDDP) kombiniert werden.

> Haben Sie die Ausfuhr angemeldet, muss das Ausfuhrbegleitdokument weiterhin am Paket angebracht werden.

Die Extension erstellt für jedes Paket eine eigene Rechnung in englischer Sprache. Waren, Werte und Gewichte stammen aus denselben Zolldaten wie das Versandlabel. Als Absender erscheint immer der in Magento hinterlegte Versandursprung, auch wenn für das Label eine [Absenderreferenz](#aufdruck-eines-logos-auf-das-versandlabel) konfiguriert ist. Der Eintrag im DHL-Adressbuch sollte deshalb zum selben Unternehmen gehören, am besten mit derselben Anschrift. Die Rechnungsnummer entspricht der Nummer der Lieferung, ab dem zweiten Paket mit einem Zusatz (z.B. `000000042-2`).

Die Rechnung ist nur für den Zoll bestimmt und ersetzt nicht die Rechnung an den Käufer.

<span class="toc-anchor anchor-level-4" id="unterschrift-und-zolldaten-einrichten"></span>
#### Unterschrift und Zolldaten einrichten

Der Service setzt eine Unterschrift voraus, die auf die Rechnung gedruckt wird. Sie kann je Website hinterlegt werden:

```
Stores → Konfiguration → Verkäufe → Versenden mit Post & DHL → DHL Paket → Voreinstellungen für Lieferungen → Zolleinstellungen → Unterschrift für Zolldokumente
```

* Bild der Unterschrift (PNG oder JPEG, dunkle Unterschrift auf weißem oder transparentem Hintergrund; der Rand wird abgeschnitten und das Bild automatisch verkleinert)
* Name des Unterzeichners
* Funktion des Unterzeichners

![de__customs_signature](uploads/f9e1ac83634f9588698973991db30a8c/de__customs_signature.png)

Bild, Name und Funktion des Unterzeichners sind sensible Konfigurationswerte: `bin/magento app:config:dump` schreibt sie in `app/etc/env.php`, nicht in `app/etc/config.php`.

Die Rechnung nennt außerdem Ihre USt-ID und die Zollreferenz des Absenders. Hinterlegen Sie mindestens eine der beiden Angaben: die USt-ID in der Store-Information oder die Zollreferenz des Absenders für die Schweiz.

```
Stores → Konfiguration → Allgemein → Allgemein → Store-Information
Stores → Konfiguration → Verkäufe → Versenden mit Post & DHL → DHL Paket → Voreinstellungen für Lieferungen → Zolleinstellungen → Kennnummern für Zollzwecke
```

Falls Sie eine Ursprungserklärung für eine Zollpräferenz abgeben, tragen Sie deren Wortlaut unter _Zolleinstellungen → Präferenznachweis_ ein. Der Text wird auf jede Rechnung gedruckt, auch bei Produkten, für die er nicht zutrifft. Für den Inhalt sind Sie verantwortlich.

Jeder Artikel benötigt eine Exportbeschreibung, einen HS-Code und ein Ursprungsland. Der HS-Code muss aus 6, 8 oder 10 Ziffern bestehen, bei Sendungen mit Ausfuhranmeldung aus 8 oder 10 Ziffern. Für die Massenverarbeitung müssen diese Angaben [im Produktkatalog gepflegt](#erstellen-eines-internationalen-versandauftrags-mit-zollpapieren) sein.

<span class="toc-anchor anchor-level-4" id="paperless-customs-buchen"></span>
#### Paperless Customs buchen

Im Packaging-Popup buchen Sie den Service mit der Checkbox _Rechnung für den Zoll elektronisch an DHL senden_. Wählen Sie die Checkbox ab, wenn dem Paket Originaldokumente auf Papier beiliegen müssen.

![de__paperless_customs_service](uploads/8f568b8e9011ed2fb5cbded6224dd025/de__paperless_customs_service.png)

Damit der Service im Packaging-Popup vorausgewählt ist und auch bei Massenaktion und Cron gebucht wird, aktivieren Sie ihn in der Modulkonfiguration:

```
Stores → Konfiguration → Verkäufe → Versenden mit Post & DHL → DHL Paket → Voreinstellungen für Lieferungen → Zusätzliche Dienstleistungen → Service Paperless Customs aktivieren
```

Ist dort auch PDDP aktiviert, hat Paperless Customs bei Sendungen in die Schweiz Vorrang. Fehlt die Unterschrift, wird die Sendung nicht mit PDDP gebucht, sondern wie im folgenden Hinweis beschrieben abgelehnt.

Ob Angaben für die Rechnung fehlen, zeigt die Schaltfläche _Konfiguration prüfen_ am Anfang des Abschnitts _Versenden mit Post & DHL_ im Eintrag _Paperless Customs_.

> Ohne hinterlegte Unterschrift bietet das Packaging-Popup den Service nicht an. Ist er in den Voreinstellungen aktiviert, lehnen Massenaktion und Cron Sendungen in die Schweiz ohne Unterschrift ab: Es wird kein Versandlabel gebucht, und die Meldung nennt die fehlende Unterschrift. Nach dem Hinterlegen lässt sich das Label im Packaging-Popup erstellen.

<span class="toc-anchor anchor-level-4" id="fehler-bei-der-%C3%BCbermittlung"></span>
#### Fehler bei der Übermittlung

Kann die Rechnung nicht erstellt oder nicht an DHL übermittelt werden, wird für diese Sendung kein Versandlabel gebucht. Die Fehlermeldung nennt den Grund, z.B.:

```
Paperless Customs braucht für jeden Artikel das Ursprungsland. Es fehlt für SKU: …
Die Rechnung für Zollzwecke konnte nicht an DHL übermittelt werden: …
```

Korrigieren Sie die genannten Angaben oder versuchen Sie es später erneut. Bei jedem Versuch wird die Rechnung neu übermittelt. Soll die Sendung ohne Paperless Customs verschickt werden, wählen Sie den Service im Packaging-Popup ab und bringen Sie die Zolldokumente auf Papier am Paket an.

Die Rechnung unterstützt nur europäische Sprachen in lateinischer Schrift. Enthalten z.B. die Empfängeradresse oder eine Exportbeschreibung andere Schriftzeichen, nennt die Fehlermeldung die betroffenen Angaben.

Schlägt die Buchung im Packaging-Popup fehl, kann eine Lieferungsnummer ungenutzt bleiben, weil sie bereits als Rechnungsnummer vergeben wurde.

<span class="toc-anchor anchor-level-4" id="rechnungen-herunterladen-und-aufbewahren"></span>
#### Rechnungen herunterladen und aufbewahren

Die Extension speichert jede an DHL übermittelte Rechnung zur Bestellung. Sie können die Rechnungen als PDF herunterladen:

* auf der Seite mit den Versanddetails unterhalb der Sendungsnummern (Rechnungen dieser Lieferung),
* in der Bestellung auf der Registerkarte _Rechnungen für Zollzwecke_ (alle Rechnungen der Bestellung). Die Registerkarte erscheint nur, wenn Rechnungen vorhanden sind.

```
Verkäufe → Lieferungen → Ansehen → Versand und Tracking Information → Rechnungen für Zollzwecke
Verkäufe → Bestellungen → Ansehen → Rechnungen für Zollzwecke
```

Auf der Seite mit den Versanddetails:

![de__customs_invoices](uploads/812b6ba765a46536cde5ef91d99763f3/de__customs_invoices.png)

In der Bestellung:

![de__customs_invoices_order](uploads/ad28710665b1d3be7bc6824387b6997f/de__customs_invoices_order.png)

Eine Rechnung wird gelöscht, wenn DHL die [Stornierung](#stornieren-von-sendungen) der Sendung bestätigt oder wenn die Bestellung gelöscht wird. Eine automatische Löschung nach Ablauf einer Frist gibt es nicht. Für die Aufbewahrung und Löschung der Rechnungen sind Sie als Shopbetreiber verantwortlich.

Kann eine Rechnung nicht gespeichert werden, bleibt das Versandlabel gültig. Die Lieferung erhält in diesem Fall einen Kommentar mit der Rechnungs- und der Sendungsnummer.

Benutzerrollen mit eingeschränkten Rechten benötigen eigene Berechtigungen, um die Unterschrift zu verwalten (_DHL Paket: Unterschrift für Zolldokumente_) und um Rechnungen herunterzuladen (_DHL Paket: Rechnungen für Zollzwecke herunterladen_).

<span class="toc-anchor anchor-level-3" id="aufdruck-eines-logos-auf-das-versandlabel"></span>
### Aufdruck eines Logos auf das Versandlabel

Im DHL Geschäftskundenportal ist es möglich, wiederverwendbare Adressbucheinträge zu verwalten.

![de__dhl_sender_address_book_menu_item](uploads/96aae9aa6dfb9b72502eefb25341b085/de__dhl_sender_address_book_menu_item.png)

An einem Adressbucheintrag kann ein Logo hinterlegt werden, das auf den Paketaufkleber aufgedruckt wird. Um anstelle des in Magento hinterlegten Versandursprungs eine Absenderadresse aus dem DHL-Adressbuch zu verwenden, hinterlegen Sie die "Absenderreferenz" des gewünschten Eintrags in der Magento Modulkonfiguration: 

```
Stores → Konfiguration → Verkäufe → Versenden mit Post & DHL → DHL Paket → Voreinstellungen für Lieferungen → Absenderreferenz im DHL-Adressbuch
```

> Beachten Sie, dass diese Funktionalität nur produktiv genutzt werden kann, da das persönliche Adressbuch im Sandbox-Modus nicht zur Verfügung steht.

<span class="toc-anchor anchor-level-3" id="zugriff-auf-versandlabel"></span>
### Zugriff auf Versandlabel

Auf die Versandlabel-PDFs kann einzeln oder gesammelt für mehrere Lieferungen zugegriffen werden (Massenaktion).

Um das Label für eine einzelne Lieferung zu öffnen, gehen Sie auf die Lieferungs-Detailseite und klicken Sie im Abschnitt _Versand und Tracking-Informationen_ auf _Versandaufkleber drucken_.

```
Verkäufe → Lieferungen → Ansehen
Verkäufe → Bestellungen → Ansehen → Lieferungen → Ansehen
```

![de__print_shipping_label](uploads/9ec7521c63670a9b842a7a4bb706ed64/de__print_shipping_label.png)

Zum Öffnen der Versandlabel mehrerer Lieferungen auf einmal:
* gehen Sie in die Liste der Bestellungen oder der Lieferungen,
* wählen Sie die gewünschten Bestellungen oder Lieferungen,
* wählen Sie die Massenaktion _Paketaufkleber drucken_.

```
Verkäufe → Lieferungen
```

![de__shipments_grid_mass_print](uploads/25182eb1bb44f7f79eb42dfd4ade7c00/de__shipments_grid_mass_print.png)

```
Verkäufe → Bestellungen
```

![de__orders_grid_mass_print](uploads/2c9cd1bcedf7dba34ea87c5c8a7370b4/de__orders_grid_mass_print.png)

Beachten Sie bitte, dass hiermit nur Versandlabels geöffnet werden können, die bereits im Shopsystem angelegt sind.

<span class="toc-anchor anchor-level-3" id="versandlabel-per-e-mail-versenden"></span>
### Versandlabel per E-Mail versenden

Um Versandlabel extern weiterzuverarbeiten, können sie an eine in der Modulkonfiguration hinterlegte E-Mail-Adresse gesendet werden.

```
Stores → Konfiguration → Verkäufe → Versandeinstellungen → Sendungsverarbeitung → Label-E-Mail
```

![de__shipping_label_email](uploads/4d216c2b8937bb36052dc80aa3f8f787/de__shipping_label_email.png)

Wenn die Funktionalität aktiviert ist und ein Versandlabel aktualisiert oder hinzugefügt wird, dann wird eine E-Mail mit Label im Anhang versendet. Dies kann z.B. für E-Mail Printing nützlich sein.

<span class="toc-anchor anchor-level-3" id="dhl-zusatzservices-anbieten-%28f%C3%BCr-k%C3%A4ufer%29"></span>
### DHL-Zusatzservices anbieten (für Käufer)

DHL Paket bietet Paketempfängern zusätzliche Services an. Mit der Extension können Händler dem Käufer diese Dienste über die Modulkonfiguration anbieten:

```
Stores → Konfiguration → Verkäufe → Versenden mit Post & DHL → DHL-Paket → Zusätzliche Versandservices im Checkout
```

Der Service _Paketankündigung_ überträgt die E-Mail-Adresse des Käufers an DHL, um Benachrichtigungen über den Lieferfortschritt zu ermöglichen. Mit den Services _Ablageort_ und _Nachbarschaftszustellung_ können Käufer einen alternativen Zustellort für ihre Lieferung angeben.

Der Service _Keine Nachbarschaftszustellung_ hingegen ermöglicht Ihren Kunden eine diskrete Zustellung von sensiblen Sendungsinhalten, indem eine Ersatzzustellung beim Nachbarn ausgeschlossen wird.

Mit dem Dienst _Liefertag_ können Käufer einen Tag für die Zustellung angeben. Dieser Service ist mit zusätzlichen Kosten verbunden, die zum Bestellbetrag des Käufers hinzugefügt werden können. Wenn zusätzliche Gebühren angegeben werden, werden diese als separate Position in der Bestellung angezeigt.

![de__service_surcharge](uploads/a25d0a3f05fb12a988a57128d6825030/de__service_surcharge.png)

Einige internationale Ziele erlauben die Zustellung an den _Closest Drop-Point_: ein Schließfach oder einen Paketshop nahe der angegebenen Lieferadresse.

**GoGreen Plus:** Klimaneutraler Versand mit DHL GoGreen Plus. Verfügbar nur für Inlandssendungen innerhalb Deutschlands. Ein Aufpreis kann konfiguriert werden. Hinweis: Bei aktivierter Standardbeauftragung im DHL Geschäftskundenportal wird dieser Service automatisch angewendet, unabhängig von dieser Shop-Einstellung.

Zusatzservices sind nur für Käufer im Checkout verfügbar. Sie können nicht bei Admin-Bestellungen gebucht werden. Beim Erstellen des Versandlabels kann die Auswahl des Käufers nur vollständig deaktiviert werden. Es ist nicht möglich, den ausgewählten Wert zu ändern (z.B. einen anderen Liefertag auszuwählen).

<span class="toc-anchor anchor-level-3" id="lieferungen-an-dhl-abholorte-%28f%C3%BCr-k%C3%A4ufer%29"></span>
### Lieferungen an DHL-Abholorte (für Käufer)

Mit der Extension können Käufer einen Abholort für die Zustellung auswählen. Im Checkout ermöglicht eine interaktive Karte die Suche nach Orten, an die das Paket anstelle der regulären Lieferadresse geliefert werden soll.

![de__parcel_station_search](uploads/af0221d29724dfa71babfcff4c190db4/de__parcel_station_search.png)

Konfigurieren Sie dazu ein [MapBox-API-Token](https://account.mapbox.com/access-tokens) für OpenStreetMap und aktivieren Sie den Dienst in der Modulkonfiguration:

```
Stores → Konfiguration → Verkäufe → Versenden mit Post & DHL → Allgemeine Konfiguration → Einstellungen für Abholort-Suche → MapBox-API-Token
Stores → Konfiguration → Verkäufe → Versenden mit Post & DHL → DHL-Paket → Zusätzliche Versandservices im Checkout → Lieferung an Paketstation anbieten
```

DHL Paket unterstützt folgende Arten von Abholorten für die Erstellung von Versandlabeln: *DHL Packstation*, *DHL Postfiliale* und *DHL Paketshop*.

Verbraucher müssen eine *Post-Nummer* angeben, wenn *Packstation*-Lieferung ausgewählt ist. Für Lieferungen an *Postfiliale* und *DHL Paketshop* ist eine E-Mail-Adresse ausreichend.

<span class="toc-anchor anchor-level-3" id="buchen-weiterer-services-%28f%C3%BCr-h%C3%A4ndler%29"></span>
### Buchen weiterer Services (für Händler)

Neben den Zusatzservices für Käufer (verfügbar im Checkout) ermöglich die DHL-Extension die [Buchung weiterer Services](https://www.dhl.de/de/geschaeftskunden/paket/leistungen-und-services/services/service-loesungen.html) für Händler:

* Adress-Validierung (Leitkodierung)
* Alterssichtprüfung
* Persönliche Übergabe
* Empfängerunterschrift
* Beilege-Retoure
* Bevorzugter Transport
* Übernahme der Einfuhrabgaben (PDDP)
* Elektronische Übermittlung der Rechnung für Zollzwecke ([Paperless Customs](#versand-in-die-schweiz-mit-paperless-customs))
* Zusatzversicherung
* Sperrgut
* Filialrouting

_Alterssichtprüfung_, _Persönliche Übergabe_ und _Empfängerunterschrift_ lassen sich nicht zusammen buchen.

Beim Erstellen eines Versandlabels über das Packaging-Popup können Händler die gewünschten Services wählen:

![de__additional_services](uploads/5956f5fb5054a1547a97f2a4ec59ce94/de__additional_services.png)

Um die wiederholte Service-Auswahl zu vereinfachen können Standardeinstellungen in der Modulkonfiguration gesetzt werden:

```
Stores → Konfiguration → Verkäufe → Versenden mit Post & DHL → DHL Paket → Voreinstellungen für Lieferungen → Nur leitkodierbare Versandaufträge erteilen
Stores → Konfiguration → Verkäufe → Versenden mit Post & DHL → DHL Paket → Voreinstellungen für Lieferungen → Zusätzliche Dienstleistungen
```

<span class="toc-anchor anchor-level-3" id="dhl-zusatzservices-in-bestellbest%C3%A4tigungs--und-versandbest%C3%A4tigungsemail"></span>
### DHL-Zusatzservices in Bestellbestätigungs- und Versandbestätigungsemail

Möchten Sie die vom Kunden in Checkout gewählten Zusatzservices in Transaktions-E-Mails aufführen, geben Sie Folgendes in Ihren E-Mail Templates an der gewünschten Stelle an:

```
{{layout handle="sales_email_shipping_services" order_id=$order.entity_id area="frontend"}}
```

<span class="toc-anchor anchor-level-3" id="sendungsverfolgung-%28tracking%29"></span>
### Sendungsverfolgung (Tracking)

Mit der Extension können Käufer und Händler den Versandfortschritt direkt verfolgen. Auf das Tracking-Popup kann über die folgenden Pfade zugegriffen werden:

* Admin-Panel Benutzer:
```
Verkäufe → Bestellungen → Ansehen → Abschnitt Versandinformationen → Bestellung verfolgen
Verkäufe → Bestellungen → Ansehen → Lieferungen → Ansehen → Versand und Trackinginformationen → Sendung verfolgen
Verkäufe → Bestellungen → Ansehen → Lieferungen → Ansehen → Versand und Trackinginformationen → [Tracking-Nummer]
Verkäufe → Lieferungen → Ansehen → Versand und Trackinginformationen → Diese Sendung verfolgen
Verkäufe → Lieferungen → Ansehen → Versand und Trackinginformationen → [Tracking-Nummer]
```
* Registrierte Benutzer im Shop-Frontend:
```
Mein Konto → Meine Bestellungen → Lieferungen → Alle Sendungen verfolgen
Mein Konto → Meine Bestellungen → Lieferungen → Diese Sendung verfolgen
Mein Konto → Meine Bestellungen → Lieferungen → [Tracking-Nummer]
```
* Gäste im Shop-Frontend:
```
Bestellungen und Retouren → Lieferungen → Alle Sendungen verfolgen
Bestellungen und Retouren → Lieferungen → Diese Sendung verfolgen
Bestellungen und Retouren → Lieferungen → [Tracking-Nummer]
```

Wenn Trackinginformationen verfügbar sind, wird die Tracking-Historie im Popup angezeigt. Andernfalls (z. B. wenn das Versandetikett erstellt, aber noch nicht von DHL Paket gescannt / verarbeitet wurde) wird ein externer Link zum DHL Track & Trace-Portal angezeigt.

<span class="toc-anchor anchor-level-3" id="massenverarbeitung-von-sendungen"></span>
### Massenverarbeitung von Sendungen

Jede Sendung einzeln zu erstellen kann für Händler mit einem hohen Sendungsvolumen zeitaufwändig sein. Um dieses Problem zu lösen, ermöglicht die Extension die Massenverarbeitung von Sendungen, entweder manuell oder vollautomatisch.

Für beide Varianten müssen Produktattribute und Standardeinstellungen in der Modulkonfiguration (zusätzliche Services, Zolleinstellungen usw.) korrekt festgelegt worden sein. Sendungen, die eine Händlerinteraktion erfordern (z.B. weil das Artikelgewicht nicht im Katalog konfiguriert ist), können nicht über die Massenverarbeitung verarbeitet werden.

Beachten Sie dazu bitte auch die folgenden Einstellungen:

```
Stores → Konfiguration → Verkäufe → Versandeinstellungen → Massenverarbeitung → Automatische Erzeugung von Versandetiketten
```

<span class="toc-anchor anchor-level-4" id="massenaktion"></span>
#### Massenaktion

Um mehrere bestimmte Bestellungen manuell zu verarbeiten,

* navigieren Sie zur Bestellliste,
* wählen Sie die zu verarbeitenden Bestellungen aus und
* verwenden Sie die Massenaktion _Versandetiketten erzeugen_.

![de__orders_grid_mass_create](uploads/715fcb289fd1969727b894067e89f183/de__orders_grid_mass_create.png)

<span class="toc-anchor anchor-level-4" id="interaktive-massenaktion"></span>
#### Interaktive Massenaktion

Wenn es nicht sinnvoll ist, Versandkarton oder Versandprodukt für alle Bestellungen gleichermaßen zentral in der Modulkonfiguration zu setzen, dann bietet die interaktive Massenaktion einen zusätzlichen Schritt, um diese Einstellungen für jede selektierte Bestellung individuell festzulegen.

Um mehrere bestimmte Bestellungen interaktiv zu verarbeiten,

* aktivieren Sie das Feature in der Modulkonfiguration,
  ```
  Stores → Konfiguration → Verkäufe → Versandeinstellungen → Massenverarbeitung → Automatische Erzeugung von Versandetiketten → Interaktive Massenaktion aktivieren
  ```
* navigieren Sie zur Bestellliste,
* wählen Sie die zu verarbeitenden Bestellungen aus und
* verwenden Sie die Massenaktion _Versandetiketten erzeugen_.

Im Gegensatz zur regulären Massenaktion öffnet sich daraufhin ein Formular, das es ermöglicht, Versandkarton oder Versandprodukt individuell anzupassen.

![de__interactive_mass_action_form](uploads/f6cd4a83d72b755f8beab7e2d71a39c1/de__interactive_mass_action_form.png)

Nach dem Absenden des Formulars wird die Massenverarbeitung mit den gewählten Einstellungen anstelle der zentral konfigurierten Standardwerte ausgeführt.

<span class="toc-anchor anchor-level-4" id="cron"></span>
#### Cron

Um alle wartenden Bestellungen automatisch zu verarbeiten

* [richten Sie Cronjobs ein](https://experienceleague.adobe.com/en/docs/commerce-operations/configuration-guide/cli/configure-cron-jobs) und
* konfigurieren Sie die automatische Label-Erstellung unter
  ```
  Stores → Konfiguration → Verkäufe → Versandeinstellungen → Massenverarbeitung → Automatische Erzeugung von Versandetiketten
  ```

Wenn Sie Cronjobs für die vollautomatische Verarbeitung verwenden, wird dringend empfohlen, den Versandstatus im Auge zu behalten, um eine Anhäufung fehlgeschlagener Sendungen zu vermeiden.

<span class="toc-anchor anchor-level-4" id="anzahl-je-anfrage-und-fehlgeschlagene-bestellungen"></span>
#### Anzahl je Anfrage und fehlgeschlagene Bestellungen

Der DHL Paket-Webservice nimmt höchstens 30 Sendungen je Anfrage an. Massenaktion und Cron teilen größere Mengen automatisch auf mehrere Anfragen auf, getrennt nach Store-View. Lehnt DHL eine Sendung ab, schlägt nur diese Bestellung fehl, und die Begründung von DHL erscheint in ihren Bestellkommentaren; die übrigen Bestellungen erhalten ihre Label. Scheitert eine Anfrage als Ganzes, schlagen nur die Bestellungen dieser Anfrage fehl. Eine Bestellung, die die Prüfungen der Extension nicht besteht (z.B. wegen eines fehlenden HTSUS-Codes) oder einen unerwarteten Fehler auslöst, schlägt ebenfalls allein fehl.

Bestellungen mit dem Label-Status _Fehlgeschlagen_ verarbeiten Massenaktion und Cron nur dann erneut, wenn die _Wiederholung fehlgeschlagener Sendungen_ aktiviert ist:

```
Stores → Konfiguration → Verkäufe → Versandeinstellungen → Massenverarbeitung → Automatische Erzeugung von Versandetiketten → Wiederholung fehlgeschlagener Sendungen
```

Alternativ erstellen Sie das Label einer fehlgeschlagenen Bestellung einzeln über _Versandetikett erstellen…_ auf der Seite mit den Versanddetails.

<span class="toc-anchor anchor-level-3" id="stornieren-von-sendungen"></span>
### Stornieren von Sendungen

Alle über den DHL Paket-Webservice erstellten Label sind nach ihrer Manifestation kostenpflichtig - unabhängig davon, ob sie tatsächlich verwendet werden oder nicht. Die Sendungsmanifestation erfolgt automatisch jeden Tag im DHL Geschäftskundenportal.

Solange Versandaufträge nicht manifestiert sind, können sie kostenlos storniert werden. Um die Label einer Sendung zu stornieren, rufen Sie die Seite mit den Versanddetails auf und klicken Sie in der Symbolleiste der Hauptaktionen auf die Schaltfläche *Versandaufträge stornieren*:

```
Verkäufe → Lieferungen → Ansehen
Verkäufe → Bestellungen → Ansehen → Lieferungen → Ansehen
```

Wenn die Stornierung der Trackingnummern am Webservice nicht fehlgeschlagen ist, werden alle für diese Sendung erstellten DHL-Label storniert und entfernt. Es ist nicht möglich, einzelne Label einer Lieferung mit mehreren Paketen zu stornieren, da Magento es nicht erlaubt, sie einzeln neu zu erstellen.

Beachten Sie, dass in seltenen Fällen einer teilweisen Stornierung (d.h. einige der Trackingnummern konnten storniert werden, andere jedoch nicht) die Label dennoch aus dem System gelöscht werden. [Rechnungen für Zollzwecke](#rechnungen-herunterladen-und-aufbewahren) bleiben für Pakete erhalten, deren Stornierung DHL nicht bestätigt hat.

DHL nimmt höchstens 30 Sendungsnummern je Stornierungsanfrage an, größere Stornierungen werden auf mehrere Anfragen aufgeteilt. Lehnt DHL eine davon ab, bleiben die betroffenen Pakete bei DHL aktiv, obwohl Magento ihre Trackingnummern entfernt hat; die Fehlermeldung _Der Versandauftrag … konnte nicht storniert werden_ nennt ihre Sendungsnummern. Stornieren Sie Lieferungen mit mehr als 30 Paketen deshalb direkt im [DHL Geschäftskundenportal](https://www.dhl-geschaeftskundenportal.de/).

<span class="toc-anchor anchor-level-3" id="%C3%BCberblick-%C3%BCber-den-label-status-von-bestellungen"></span>
### Überblick über den Label-Status von Bestellungen

Der Magento-Bestellstatus gibt nicht an, ob für eine Bestellung ein *Versandlabel* erstellt wurde oder nicht. Dafür fügt die Extension der Bestellliste eine separate Spalte *Label Status* hinzu. Die möglichen Einträge sind:

* *Ausstehend*: Versandlabel wurden storniert oder noch nicht erstellt.
* *Teilweise*: Versandlabel wurden für einige der bestellten Artikel erstellt.
* *Verarbeitet*: Versandlabel wurden für alle bestellten Artikel erstellt.
* *Fehlgeschlagen*: Versandlabel-Erstellung wurde versucht, ist aber fehlgeschlagen.

Damit der Label-Status in der Tabelle angezeigt wird, muss die Spalte in den Einstellungen aktiviert werden:

![de__orders_grid_label_status_column](uploads/84508397ae264cdfeefd2e8f9f4a0f75/de__orders_grid_label_status_column.png)

Um nach bestimmten Zuständen zu suchen, kann die Filterfunktion genutzt werden:

![de__orders_grid_label_status_filter](uploads/7707112e2f4980fdbf01522e683422fb/de__orders_grid_label_status_filter.png)

<span class="toc-anchor anchor-level-3" id="export-von-versandinformationen"></span>
### Export von Versandinformationen

Die Extension sammelt verschiedene Daten für die Label-Erzeugung, die nicht Teil des Standard-Magento-Datenschemas sind:

* Paket-Parameter: Paket-Voreinstellungen, Zollinformationen
* Artikel-Parameter: zusätzliche Produktattribute, Zollinformationen
* Service-Parameter: DHL Zusatzservices inkl. Mehrkosten

Diese Daten werden von verschiedenen Quellen während des Bestell- und Verarbeitungsprozesses gesammelt:

* Nutzereingaben Checkout
* Katalogdaten
* Eingaben im Admin-Panel
* Modulkonfiguration

Damit Dritt-Systeme in der Lage sind, Lieferungen zu verarbeiten, erweitert die Extension das Schema von Magento-Bestellungen.

Über einen REST API Aufruf von `{{baseUrl}}/V1/orders/:id` können die notwendigen Zusatzinformationen zur Versandverarbeitung aus folgenden Feldern gelesen werden:

* `extension_attributes.shipping_assignments.shipping.`
    * `address.extension_attributes.`
        * `nrshipping_street_name`: Straßenname (ohne Hausnummer)
        * `nrshipping_street_number`: Hausnummer
        * `nrshipping_street_supplement`: Zusatzangaben zur Straßenadresse
    * `total.extension_attributes.`
        * `nrshipping_additional_fee`: Netto-Serviceaufschlag in Währung des Shops
        * `nrshipping_additional_fee_incl_tax`: Brutto-Serviceaufschlag in Währung des Shops
        * `base_nrshipping_additional_fee`: Netto-Serviceaufschlag in Basiswährung
        * `base_nrshipping_additional_fee_incl_tax`: Brutto-Serviceaufschlag in Basiswährung
    * `extension_attributes.`
        * `nrshipping_shipping_options.package`: Paket-Parameter, z.B. Gewicht, Maße, Zollwert, Ausfuhranmeldung, DHL-Versandprodukt
        * `nrshipping_shipping_options.services`: Weitere Services, z.B. Nachnahme, Zusatzversicherung
* `extension_attributes.shipping_assignments.items[].`
    * `extension_attributes.`
        * `nrshipping_country_of_manufacture`: Herstellungsland des Artikels
        * `nrshipping_hs_code`: Zolltarifnummer (HS-Code) des Artikels
        * `nrshipping_export_description`: Zollbeschreibung des Artikels
* `extension_attributes.item_applied_taxes[type=nrshipping_fee].applied_taxes[].`
    * `percent`: Steuer-Prozentsatz auf Serviceaufschlag
    * `amount`: Steuerbetrag für Serviceaufschlag in Währung des Shops
    * `base_amount`: Steuerbetrag für Serviceaufschlag in Basiswährung

<span class="toc-anchor anchor-level-3" id="erstellung-von-retouren"></span>
### Erstellung von Retouren

Mit der Extension können Retourenlabel entweder zusammen mit dem regulären Versandetikett oder nachträglich auf Anfrage erstellt werden.

> Um die Retourenfunktion nutzen zu können, muss der DHL Geschäftskundenvertrag die Funktion *Retouren* sowie eine Abrechnungsnummer für das Produkt *Retoure* enthalten.

<span class="toc-anchor anchor-level-4" id="beilegeretoure"></span>
#### Beilegeretoure

Ein Retourenlabel kann durch den Händler zusammen mit dem regulären Versandlabel angefordert werden. Dies kann pro Sendung im Packaging-Popup oder standardmäßig über die Modulkonfiguration erreicht werden.

Um ein Retourenlabel für eine einzelne Sendung zu buchen, wählen Sie im Packaging-Popup den Service _Beilegeretoure_.

![de__enclosed_return_label_service_selection](uploads/9e9e476eab18f4a1b5c91bfa2b3ac74b/de__enclosed_return_label_service_selection.png)

Um standardmäßig ein Retourenlabel bei der Massenverarbeitung von Sendungen zu erstellen, aktivieren Sie _Beilegeretoure_ in der Modulkonfiguration.

```
Stores → Konfiguration → Verkäufe → Versenden mit Post & DHL → DHL Paket → Voreinstellungen für Lieferungen → Zusätzliche Dienstleistungen → Beilegeretoure aktivieren
```

![de__enclosed_return_label_default_setting](uploads/5bda96491556edf1f00017d81308ed14/de__enclosed_return_label_default_setting.png)

Das Retourenlabel erscheint als weitere Seite im Label-PDF und kann dann [gedruckt](#zugriff-auf-versandlabel) und beim Versand ins Paket gelegt werden.

<span class="toc-anchor anchor-level-4" id="online-retoure-im-h%C3%A4ndlerbereich"></span>
#### Online-Retoure im Händlerbereich

Ein Retourenlabel kann nachträglich von Händlern abgerufen werden, wenn eine Sendung bereits erstellt wurde. Diese Option lässt sich in die native RMA-Funktion von Magento Commerce (ehemals Enterprise Edition) integrieren, ist aber auch in Magento Open Source (ehemals Community Edition) verfügbar. Der Unterschied zwischen beiden Plattformen besteht darin, dass Magento Commerce die vorherige Autorisierung einer Retoure ermöglicht, während der Käufer bei Magento Open Source jederzeit ohne vorherige Genehmigung ein Retourenlabel erstellen kann. Mit der Extension kann ein On-Demand-Retourenlabel erstellt werden, unabhängig davon, welcher Spediteur die Hinsendung geliefert hat.

Um Online-Retoure zu aktivieren, müssen die Login-Daten für *DHL Paket Retoure* konfiguriert sein:

```
Stores → Konfiguration → Verkäufe → Versenden mit Post & DHL → DHL Paket Retoure
```

Um Retourenlabels auf Magento Commerce zu erzeugen, folgen Sie der [Magento Commerce RMA user documentation](https://experienceleague.adobe.com/en/docs/commerce-admin/stores-sales/order-management/returns/returns).

Um Retourenlabels auf Magento Open Source zu erzeugen, öffnen Sie eine Bestellung im Händlerbereich und betätigen Sie die Schaltfläche _Rücksendung erzeugen_ in der Aktionsleiste. Bestätigen Sie die Absenderadresse und wählen Sie die zu retournierenden Artikel. Übermitteln Sie abschließend das Formular.

Die neue Rücksendung mit erzeugten Retourenlabels finden Sie im Reiter _Rücksendungen_.

![de__return_shipments_grid](uploads/6ce0845c91d149b4a25cc71e56d4e1e7/de__return_shipments_grid.png)


<span class="toc-anchor anchor-level-4" id="online-retoure-im-kundenbereich"></span>
#### Online-Retoure im Kundenbereich

In Magento Commerce können Retourenlabels durch den Kunden mittels des nativen RMA-Prozesses erstellt werden.

```
Stores → Konfiguration → Verkäufe → Verkäufe → RMA Einstellungen → RMA in Storefront aktivieren: Ja
```

Wenn die native Funktionalität nicht aktiviert ist – oder auf Magento Open Source nicht verfügbar ist – dann kann der vereinfachte Ablauf in der Modulkonfiguration aktiviert werden:

```
Stores → Konfiguration → Verkäufe → Versenden mit Post & DHL → DHL Paket Retouren → Allgemeine Einstellungen → Aktiviert
```

Somit können Kunden Retourenlabels in der Bestellansicht im Kundenkonto erstellen.

```
Mein Konto → Meine Bestellungen → Bestellung ansehen → Rücksendeetikett erstellen
Bestellungen und Retouren → Bestelldaten absenden → Rücksendeetikett erstellen
```

![de__ondemand_return_button_guest](uploads/51a5bfb85c31998f9ae20eb656d53361/de__ondemand_return_button_guest.png)

Es erscheint ein Formular, in dem die Absenderadresse überprüft und diejenigen Artikel ausgewählt werden können, die retourniert werden sollen. Beim Absenden des Formulars wird eine neue Seite mit dem Retourenlabel-PDF und (bei Versand im Inland) einem QR-Code-Bild geöffnet. Das QR-Code-Bild kann verwendet werden, um das Retourenlabel durch den Paketboten oder die Abgabestelle (z. B. eine Postfiliale) bei Einlieferung drucken zu lassen.

![de__ondemand_return_labels.png](uploads/6b4a9de687193dd3e7e7121012929103/de__ondemand_return_labels.png)

Falls der Kunde ein Kundenkonto besitzt, dann kann später im Bereich _Meine Rücksendeetiketten_ erneut auf die Dokumente zugegriffen werden.

![de__ondemand_my_return_labels_section](uploads/fa6a9c4d9b6fefe3568bbd2baf9a0e92/de__ondemand_my_return_labels_section.png)

Im Händlerbereich können die durch den Kunden erzeugten Dokumente im Reiter _Rücksendungen_ einer Bestellung eingesehen werden.

<span class="toc-anchor anchor-level-4" id="versenden-von-retourenlabels-via-e-mail"></span>
#### Versenden von Retourenlabels via E-Mail

Retourenlabels, egal ob sie im Händlerbereich oder Kundenkonto erstellt worden sind, können dem Kunden via E-Mail zugesendet werden.

Labels für Retouren werden im Reiter _Rücksendungen_ einer Bestellung im Händlerbereich angezeigt. Die Auflisting enthält eine Aktion _Rücksendeetikett senden_, welche die Labels an die E-Mail-Adresse des Kunden verschickt.

Das Standard-Template kann angepasst werden, indem Sie ein eigenes Template unter _Marketing → E-Mail-Vorlagen_ erstellen. Geben Sie dem angepassten Template einen eindeutigen Namen und wählen Sie es in der Modulkonfiguration:

```
Stores → Konfiguration → Verkäufe → Versandeinstellungen → Sendungsverarbeitung → E-Mail-Template für Retouren
```

Der Absender der E-Mail wird durch die Einstellung in den Verkaufs-E-Mails bestimmt:

```
Stores → Konfiguration → Verkäufe → Verkaufs-E-Mails → Versand → Absender Versand-E-Mail
```

<span class="toc-anchor anchor-level-2" id="datenschutz"></span>
## Datenschutz

<span class="toc-anchor anchor-level-3" id="daten%C3%BCbertragung-an-dhl"></span>
### Datenübertragung an DHL

Die Post & DHL Shipping-Erweiterung sendet Kundendaten zur Ausführung des Versands an die DHL-Webservices:

* Um verfügbare Zusatzservices im Checkout zu ermitteln, wird die **Postleitzahl** des Käufers an die DHL Parcel Management API gesendet.
* Um ein Versandlabel zu erstellen, wird die **Empfängeradresse** des Käufers an die DHL Business Customer Shipping API gesendet.
* Wenn der Dienst *Paketankündigung* ausgewählt wurde, wird die **E-Mail-Adresse** des Käufers an die DHL Business Customer Shipping API gesendet, um den Käufer über den Paketzustellungs-Fortschritt zu informieren.
* Wenn der Service *Zustellung an Abholort* (Packstation oder Postfiliale) ausgewählt wurde, wird die **Postnummer des Käufers** an die DHL Business Customer Shipping API gesendet, um den Käufer über die Paketzustellung zu informieren.
* Wenn die Zustellung an eine *Postfiliale* ausgewählt wurde und keine Postnummer angegeben wurde, wird die **E-Mail-Adresse** des Käufers an die DHL Business Customer Shipping API gesendet, um den Käufer über die Paketzustellung zu informieren.
* Wenn der Service *Nachbarschaftszustellung* ausgewählt wurde, wird die **Adresse des Nachbarn** an die DHL Business Customer Shipping API gesendet, damit der Paketbote das Paket dorthin liefert.
* Um ein Retourenlabel zu buchen, wird die **Empfängeradresse** des Käufers an die DHL Retouren API gesendet.
* Wenn der Service *Paperless Customs* ausgewählt wurde, wird die Rechnung für Zollzwecke an die DHL Business Customer Shipping API gesendet. Sie enthält die **Empfängeradresse** und die **bestellten Artikel** des Käufers sowie **Telefonnummer** und **E-Mail-Adresse**, sofern diese auch für das Versandlabel an DHL gesendet werden.

<span class="toc-anchor anchor-level-3" id="speicherung-in-datenbank"></span>
### Speicherung in Datenbank

Zusätzlich zum Standard Magento Datenbank-Schema speichert die Extension folgende Kundendaten in den genannten Datenbank-Tabellen:

* `nrshipping_recipient_street`: Das `sales_order_address.street` Feld, aufgeteilt in Straßenname, Hausnummer, Adresszusatz
* `nrshipping_quote_address_shipping_option_selection` und `nrshipping_order_address_shipping_option_selection`: Details zu Zusatzservices, die im Checkout gewählt wurden, z.B.
    * die Postnummer des Käufers bei Lieferung an einen Abholort
    * die Adresse des Nachbarn bei Nutzung der Nachbarschaftszustellung
* `dhlpaket_customs_invoice`: Die an DHL übermittelten [Rechnungen für Zollzwecke](#rechnungen-herunterladen-und-aufbewahren) (PDF) mit den oben genannten Daten des Käufers

<span class="toc-anchor anchor-level-3" id="speicherung-in-logdateien"></span>
### Speicherung in Logdateien

Wenn die Protokollierung (Logging) aktiviert wurde, können die DHL-Logdateien im Magento-Logverzeichnis ebenfalls die oben genannten Daten enthalten. Die Protokollierung sollte nur zur Fehlerbehebung aktiviert sein, und die Log sollten regelmäßig gelöscht werden.

<span class="toc-anchor anchor-level-3" id="cookies-und-local-storage"></span>
### Cookies und Local Storage

Die Extension speichert einen Eintrag mit dem Namen `nrshipping_data_storage` im Local Storage des Browsers. Dieser dient dazu, die gewählten DHL-Zusatzservices (z.B. Wunschzeit) während des Checkout-Vorgangs zwischenzuspeichern. Die Extension setzt explizit keine Cookies im Browser.

<span class="toc-anchor anchor-level-2" id="fehlerbehebung"></span>
## Fehlerbehebung

Die Spalte *Label Status* in der Bestelliste zeigt an, ob eine Labelerstellung fehlgeschlagen ist. In diesem Abschnitt werden verschiedene Möglichkeiten zum Aufspüren und Beheben von Fehlerursachen beschrieben. Falls Sie Fragen haben, die in diesem Abschnitt nicht beantwortet wurden, schauen Sie bitte in das [Support Portal (FAQ)](https://dhl.support.lufox.de/).

<span class="toc-anchor anchor-level-3" id="webservice-antworten-pr%C3%BCfen"></span>
### Webservice-Antworten prüfen

Fehlermeldungen vom DHL Paket Webservice werden zu den Bestellkommentaren hinzugefügt.

![de__error_message_comments_history](uploads/556e70b7937d15064c3b5cdadd4bdfc3/de__error_message_comments_history.png)

Die Genauigkeit der Fehlermeldungen hängt von der Art des Fehlers ab. Wenn nur eine allgemeine Fehlermeldung erscheint, kann die genaue Fehlerursache ggf. ermittelt werden, indem die Bestellung einzeln (von Hand) verarbeitet wird:

* Wenn Sie eine Bestellung manuell über das Packaging-Popup versenden, wird die Fehlermeldung des Webservices sofort angezeigt.

  ![de__error_message_packaging_popup](uploads/09ef99452ec025b2cd7dd16dacc48ece/de__error_message_packaging_popup.png)

* Beim Nutzung der Massenaktion *Sendungen erstellen* werden die Fehlerursachen für die jeweilige Bestellung über der Auftragsliste angezeigt.

  ![de__error_message_orders_grid](uploads/969f3b07729df3d6ceacbd70247d54cb/de__error_message_orders_grid.png)

In seltenen Fällen bricht die Kommunikation zum DHL Webservice ab, _nachdem_ das Versandetikett im Geschäftskundenportal bereits erzeugt wurde. Dies sollte geprüft werden, wenn folgende Fehlermeldung auftritt:

```
No response received from web service. If a label was created in the DHL Business Customer Portal, please cancel it and try again.
```

Melden Sie sich im [DHL Geschäftskundenportal](https://www.dhl-geschaeftskundenportal.de/) an und stornieren Sie dort das Versandetikett, falls es für die betroffene Bestellung vorliegt. Buchen Sie das Label anschließend wie gewohnt erneut, um das PDF-Dokument und die Tracking-Historie in Ihrer Magento-Installation zur Verfügung zu haben.

<span class="toc-anchor anchor-level-3" id="stornierung-nach-einem-verarbeitungsfehler"></span>
### Stornierung nach einem Verarbeitungsfehler

Hat DHL eine Sendung angelegt, die die Extension nicht verarbeiten kann, z.B. weil das Label-Dokument nicht lesbar ist, storniert die Extension die Sendung bei DHL. Die Fehlermeldung nennt die DHL-Sendungsnummer und das Ergebnis:

```
Der Paketaufkleber für den DHL-Versandauftrag … konnte nicht verarbeitet werden. Der Versandauftrag wurde bei DHL storniert.
Der Paketaufkleber für den DHL-Versandauftrag … konnte nicht verarbeitet werden. Bitte stornieren Sie den Versandauftrag im DHL-Geschäftskundenportal.
```

Im Packaging-Popup erscheint die Meldung direkt. Massenaktion und Cron fügen sie als Kommentar zur Lieferung hinzu und setzen die Bestellung auf _Fehlgeschlagen_; die übrigen Bestellungen werden wie gewohnt verarbeitet. Sendungsnummern, deren Stornierung fehlgeschlagen ist, stehen in `var/log/system.log`, die Fehlerursache in `var/log/exception.log`. Stornieren Sie diese Sendungen bitte im [DHL Geschäftskundenportal](https://www.dhl-geschaeftskundenportal.de/). Bei Sendungen mit Paperless Customs bleibt die [Rechnung](#rechnungen-herunterladen-und-aufbewahren) in der Registerkarte _Rechnungen für Zollzwecke_ der Bestellung erhalten, auch wenn keine Lieferung angelegt wurde.

Tritt ein Fehler erst in einem späteren Schritt auf, nachdem Magento das Label erhalten hat (z.B. beim Darstellen des Labels im Admin-Bereich oder beim Speichern der Lieferung), wird die Sendung nicht automatisch storniert. Magento speichert dann weder Label noch Trackingnummer, bei DHL ist die Sendung jedoch aktiv. Suchen Sie sie im DHL Geschäftskundenportal über die Sendungsreferenz, die Bestellnummer, und stornieren Sie sie dort.

<span class="toc-anchor anchor-level-3" id="log-dateien-pr%C3%BCfen"></span>
### Log-Dateien prüfen

Die Post & DHL Shipping-Erweiterung kann so konfiguriert werden, dass die Webservice-Kommunikation protokolliert wird. Navigieren Sie zur Modulkonfiguration und aktivieren Sie die Protokollierung (Logging).

```
Stores → Konfiguration → Verkäufe → Versenden mit Post & DHL → DHL Paket → Allgemeine Einstellungen → Protokollierung
Stores → Konfiguration → Verkäufe → Versenden mit Post & DHL → DHL Paket → Allgemeine Einstellungen → Protokollierungsstufe
Stores → Konfiguration → Verkäufe → Versenden mit Post & DHL → DHL Paket Retouren → Allgemeine Einstellungen → Protokollierung
Stores → Konfiguration → Verkäufe → Versenden mit Post & DHL → DHL Paket Retouren → Allgemeine Einstellungen → Protokollierungsstufe
Stores → Konfiguration → Verkäufe → Versenden mit Post & DHL → Deutsche Post Internetmarke → Allgemeine Einstellungen → Protokollierung
Stores → Konfiguration → Verkäufe → Versenden mit Post & DHL → Deutsche Post Internetmarke → Allgemeine Einstellungen → Protokollierungsstufe
```

Die *Protokollierungsstufe* filtert die Meldungen je nach Schweregrad:

* Fehler: Requests, bei denen die Label-Erstellung fehlgeschlagen ist
* Warnungen: *Fehler* + Requests mit erfolgreicher Label-Erstellungen, bei denen aber Probleme aufgetreten sind, die vom Webservice gelöst wurden
* Info: *Fehler* + *Warnungen* + erfolgreiche Label-Erstellungen ohne Probleme

Die Log-Dateien liegen im Magento Log-Verzeichnis:
* `var/log/dhl_paket.log`
* `var/log/dhl_paket_returns.log`
* `var/log/deutschepost_internetmarke.log`

<span class="toc-anchor anchor-level-3" id="fehler-beheben"></span>
### Fehler beheben

Sobald die Fehlerursache bekannt ist, können die Daten korrigiert werden, um ein Label zu erstellen. Die relevanten Daten für die Erstellung von Labels sind:

* Modulkonfiguration
* Adressen (Absender und Empfänger)
* Versandoptionen

Stellen Sie in der **Modulkonfiguration** sicher, dass die DHL Geschäftskundendaten (Benutzer, Kennwort, EKP) korrekt konfiguriert sind. Die Teilnahmenummern müssen entsprechend den Vertragsdaten im DHL Konto eingetragen werden. Die Abrechnungsnummer besteht aus *EKP*, *Verfahren* und *Teilnahmenummer*. Beispiel:

| Abrechnungsnummer | EKP        | Verfahren    | Teilnahmenummer |
|-------------------|------------|--------------|-----------------|
| 22222222220101    | 2222222222 | 01 (V01PAK)  | 01              |
| 22222222225302    | 2222222222 | 53 (V53WPAK) | 02              |
| 22222222220703    | 2222222222 | 07 (V07PAK)  | 03              |

Die **Empfängeradresse** des Käufers kann im Abschnitt *Adressinformationen* der Bestellung bearbeitet werden. Durch Bearbeiten der Adresse wird ein Mechanismus ausgelöst, mit dem die Straße in separate Felder für Straßenname, Hausnummer und Adresszusatz aufgeteilt wird. Wenn dieser Mechanismus fehlschlägt oder nicht zum gewünschten Ergebnis führt, kann die geteilte Adresse manuell nachbearbeitet werden.

![de__address_edit](uploads/9cba9559521f2f74950a9f30cc715e39/de__address_edit.png)

Die Option _Nur leitkodierbare Versandaufträge erteilen_ (Print Only If Codeable) steuert, ob ein Versandetikett gebucht werden soll, obwohl Adressvalidierungsfehler auftreten. Wenn diese Option aktiviert ist, verhindert ein Validierungsfehler, dass das Etikett erstellt wird. Ist die Option deaktiviert, versucht der DHL-Webservice, kleinere Fehler in der Adresse zu korrigieren, sofern möglich.

**Versandoptionen** (z.B. falsches Gewicht oder ungültige Serviceauswahl bzw. -kombination) können korrigiert werden, indem eine Bestellung manuell über das Packaging-Popup verarbeitet wird.

Vor jeder Anfrage prüft die Extension die Werte gegen die Grenzen des DHL Webservice. Pflichtangaben, die DHL nicht annimmt, meldet sie mit Feld und Grenzwert (_DHL akzeptiert folgende Werte nicht. Bitte korrigieren: …_). Optionale Angaben über den Grenzen werden gekürzt oder weggelassen.

<span class="toc-anchor anchor-level-2" id="deinstallation"></span>
## Deinstallation

Ausführliche Anweisungen zur Deinstallation des Moduls finden Sie in der Datei `README.md`. 

<span class="toc-anchor anchor-level-2" id="technischer-support"></span>
## Technischer Support

Wenn Sie Fragen haben oder auf Probleme stoßen, werfen Sie bitte zuerst einen Blick in das Support-Portal (FAQ): https://dhl.support.lufox.de

Sollte sich das Problem damit nicht beheben lassen, können Sie das Support-Team über das o.g. Portal oder per Mail unter <dhl.support@lufox.de> kontaktieren.