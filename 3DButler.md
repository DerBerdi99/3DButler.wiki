Hier ist eigentlich immer Baustelle...

###---1. Produktionsumfang---###

##--Workflow: Produkt zum Shop hinzufügen--##
1. Kunde erstellt Projekt → Review-Prozess
2. Admin liefert Quote
3. Kunde checkt "Zum Verkauf freigeben" (IsShopReady=1)
4. Produkt landet in Admin-Backlog
5. Admin finalisiert Preis/Kategorie
6. Admin publisht → Produkt im Shop sichtbar

###---2. Baustellen(in arbeit)---###
##--Known Issues--##
-  Kunden-Pagination für Shopartikel fehlt noch
-  Admin-Pagination für ProductBacklog fehlt noch
-  Email-Benachrichtigungen nur naive Implementierung, kein Marketing, keine Projektupdates (zb.STATUS-UPDATE)
-  Payment-Webhook und Tokenspeicherung von Zahlungsdienstleistern

###---3. Projekt-Architektur---###

DB-Modell:
  ...
Ordnerstruktur:
/website
  /static    → CSS, JS, Bilder
  /templates → HTML-Dateien
  views.py   → Routen für Kunden-Shop
  admin.py   → Admin-Interface
  
/managers
  product_manager.py → Produkt-Logik
  order_manager.py   → Bestellungs-Logik
    ... 

###---4. Installation---###

1. Repository klonen

2. Dependencies installieren:
   pip install -r requirements.txt
   aktuelle Python Version (3.10 oder neuer) 
   .env im Hauptverzeichnis anpassen (db-Pfad, email-Adresse für Mailservice, upload-folder für kundendateien)
3. Datenbank initialisieren:
   sqlite3 benötigt 
4. Server starten:
   python main.py

