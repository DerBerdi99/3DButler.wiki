
## Installation

1. Repository klonen

2. Dependencies installieren:
   pip install -r requirements.txt
   aktuelle Python Version (3.10 oder neuer) 
   .env ins 
3. Datenbank initialisieren:
   sqlite3 required 
4. Server starten:
   python main.py
```

### **3. Projekt-Architektur**
- Ordnerstruktur erklären
- Welche Datei macht was?
- Datenbank-Schema (Tabellen, Relationen)

**Beispiel:**
```
/website
  /static    → CSS, JS, Bilder
  /templates → HTML-Dateien
  views.py   → Routen für Kunden-Shop
  admin.py   → Admin-Interface
  
/managers
  product_manager.py → Produkt-Logik
  order_manager.py   → Bestellungs-Logik