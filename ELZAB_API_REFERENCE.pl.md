# Pełna dokumentacja API ElzabRemotePrinter i elzabdr.dll

Data analizy: 2026-12-12

Dokument opisuje:

- `ElzabRemotePrinter/ElzabRemotePrinter.exe`
- `ElzabRemotePrinter/elzabdr.dll`
- `elzab-http-bridge`
- `elzab-print-server`
- `elzab-zeta-simulator`

Wewnętrznych algorytmów DLL nie można odtworzyć z samych plików binarnych. Poniższy opis oparto o metadane PE, deklaracje P/Invoke, importy, eksporty, napisy i zdezasymblowany IL.

---

## 1. Architektura

```text
Klient HTTP lub TCP
        |
        | XML albo JSON/WebSocket
        v
Elzab HTTP Bridge / Elzab Print Server
        |
        | TCP/XML albo ElzabSTX
        v
ElzabRemotePrinter.exe
        |
        | P/Invoke, StdCall
        v
elzabdr.dll
        |
        +--> COM/USB/serial przez Win32 API
        +--> TCP/IP przez bibliotekę
        v
Drukarka fiskalna Elzab
```

Główna sekwencja:

```text
Klient TCP
  -> odczyt danych UTF-8 do końcówki </command>
  -> analiza XML
  -> odczyt printer_id
  -> połączenie lub użycie istniejącego connection
  -> wywołanie operacji elzabdr.dll
  -> budowa odpowiedzi XML
  -> wysłanie odpowiedzi do tego samego gniazda TCP
```

---

## 2. Pliki binarne

### 2.1 ElzabRemotePrinter.exe

| Właściwość | Wartość |
|---|---|
| Format | PE32, i386 |
| Typ | Windows GUI / .NET WinForms |
| Wersja assembly i pliku | 1.0.5.0 |
| Firma | ZUK Elzab S.A. |
| Produkt | ElzabRemotePrinter |
| Rozmiar | 253440 bajtów |
| Runtime | Microsoft .NET Framework |
| Entry point | `_CorExeMain` z mscoree.dll |
| SHA-256 | `cbb919edcc42411812a6f124bcdb57d1ffdba8de7d6e9f382774504e5ac1efd9` |

Ważne typy managed:

- `ElzabRemotePrinter.Executor`
- `ElzabRemotePrinter.Printers`
- `ElzabRemotePrinter.ConnectionDefinition`
- `ElzabRemotePrinter.AsynchronousSocketListener`
- `ElzabRemotePrinter.XmlParser`
- `ElzabRemotePrinter.NonFiscalPrintout`
- `Receipt.SingleReceipt`
- `Receipt.SingleInvoice`
- `Receipt.SalesDocument`
- `Receipt.ElzabdrModule.Elzabdr`
- `Receipt.ElzabdrModule.ImportedMethods`

Parser XML odwołuje się do assembly **System.Xml 4.0.0.0**:

```text
System.Xml.XmlDocument::.ctor()
System.Xml.XmlDocument::LoadXml(string)
System.Xml.XmlNode::SelectSingleNode(string)
System.Xml.XmlNode::SelectNodes(string)
System.Xml.XmlNode::get_FirstChild()
System.Xml.XmlNode::get_Value()
System.Xml.XmlNode::get_ChildNodes()
```

`System.Xml/XmlDocument` nie jest oddzielnym zasobem osadzonym w EXE. Jest to odwołanie do zewnętrznej biblioteki .NET `System.Xml.dll`. Użycie metod można odtworzyć z IL EXE:

```bash
monodis ElzabRemotePrinter/ElzabRemotePrinter.exe > elzab-full.il
rg -n "System\.Xml|XmlDocument|LoadXml|SelectSingleNode|SelectNodes" elzab-full.il
```

### 2.2 elzabdr.dll

| Właściwość | Wartość |
|---|---|
| Format | PE32 i386 DLL |
| Podsystem | Windows CUI |
| Rozmiar | 2078239 bajtów |
| Znacznik czasu PE | 2020-01-24 15:10:04 |
| Eksportowane nazwy/ordinale | 1965 |
| Opis zasobu | `Communication library for Elzab FP` |
| Autor/firma | Elzab S.A. |
| Architektura | x86 |
| SHA-256 | `eea3856d2fbbbeefe817e1e1572c809459f2170a5a43698dad27f2364c025b96` |

DLL obsługuje komunikację COM/serial i TCP oraz udostępnia funkcje dla paragonów, faktur, raportów, VAT, dodatkowej waluty, operacji aptecznych i druku nefiskalnego.

---

## 3. TCP/XML API ElzabRemotePrinter

### 3.1 Transport

| Parametr | Wartość |
|---|---|
| Adres nasłuchu | `0.0.0.0:9999` |
| Protokół | TCP |
| Kodowanie treści | UTF-8 |
| Blok odczytu | 1024 bajty |
| Końcówka żądania | dokładny tekst `</command>` |
| Backlog accept | 100 |
| Odpowiedź | XML `<command>...</command>` wysyłany tym samym gniazdem TCP |

Program umieszcza odebrane bajty w `StringBuilder` i dla każdego dokumentu kończącego się na `</command>` tworzy pojedynczą operację.

### 3.2 Główny format XML

```xml
<command>
  <printer_id>nazwa-drukarki</printer_id>
  <operacja>...</operacja>
</command>
```

Zasady:

- Dozwolona jest dokładnie jedna główna operacja.
- `printer_id` jest kluczem konfiguracji drukarki.
- XML jest parsowany przez `System.Xml.XmlDocument`.
- Nieznana nazwa operacji kończy się wyjątkiem.
- Błąd parsowania XML zwraca `result=ERROR`.

Obsługiwane operacje:

| Tag | Znaczenie |
|---|---|
| `receipt` | Paragon fiskalny |
| `invoice` | Faktura |
| `daily_report` | Raport dobowy |
| `non_fiscal_printout` | Wydruk nefiskalny |
| `read_unique_number` | Odczyt unikalnego numeru |

Komunikaty błędów:

```text
Too many operations in one command
Unknown operation "<name>"
No operations in the command
Error while parsing XML command
No printer with passed id
```

### 3.3 Odpowiedź XML

Sukces:

```xml
<command>
  <result>OK</result>
  <!-- opcjonalne elementy operacji -->
</command>
```

Błąd:

```xml
<command>
  <result>ERROR</result>
  <message>Treść błędu</message>
</command>
```

---

## 4. Operacje XML

### 4.1 `<receipt>`

```xml
<command>
  <printer_id>warsztat24</printer_id>
  <receipt>
    <item>
      <name>Produkt</name>
      <price>10.50</price>
      <tax_rate>A</tax_rate>
      <quantity>1</quantity>
      <is_correction>false</is_correction>
      <unit>szt.</unit>
    </item>
    <payment>
      <name>Gotówka</name>
      <value>10.50</value>
    </payment>
  </receipt>
</command>
```

#### `<item>`

| Pole | Typ | Wymagane | Domyślnie/zachowanie |
|---|---|---|---|
| `name` | string | Tak | Nazwa towaru |
| `price` | decimal string | Tak | Maksymalnie dwa miejsca po przecinku |
| `tax_rate` | liczba lub litera | Tak | Stawka VAT |
| `quantity` | decimal string | Nie | `1` |
| `is_correction` | boolean | Nie | `false` |
| `unit` | string | Nie | `szt.` |

Stawka może być liczbą `0`–`7` albo literą `A`–`G`. Litera jest przekształcana według wzoru `ToUpper(litera) - 'A' + 1`.

#### `<payment>`

| Pole | Typ | Wymagane |
|---|---|---|
| `name` | string | Tak |
| `value` | decimal string | Tak |

Płatności są numerowane kolejno od 1.

#### `<package>`

```xml
<package>
  <number>1</number>
  <price>10.50</price>
  <return>false</return>
  <quantity>1</quantity>
</package>
```

`quantity` domyślnie wynosi `1`, a `return` — `false`.

#### `<additional_line>`

```xml
<additional_line>
  <text>Dziękujemy</text>
</additional_line>
```

#### `<purchaser_nip>`

```xml
<purchaser_nip>1234567890</purchaser_nip>
```

### 4.2 `<invoice>`

```xml
<invoice>
  <number>Numer faktury</number>
  <purchaser_signature>Podpis nabywcy</purchaser_signature>
  <seller_signature>Podpis sprzedawcy</seller_signature>
  <purchaser_data>
    <line>Linia nabywcy 1</line>
  </purchaser_data>
  <seller_data>
    <line>Linia sprzedawcy 1</line>
  </seller_data>
  <type>Typ dokumentu</type>
  <copies>1</copies>
  <payment_form>Przelew</payment_form>
  <payment_date>2026-12-12</payment_date>
  <print_signature_fields>true</print_signature_fields>
</invoice>
```

Domyślne wartości:

| Pole | Domyślnie |
|---|---|
| Podpisy nabywcy/sprzedawcy | puste |
| Dane nabywcy/sprzedawcy | pusta lista |
| `type` | puste |
| `copies` | 1 |
| `payment_form` | puste |
| `payment_date` | puste |
| `print_signature_fields` | true |

Faktura obsługuje również `<item>`, `<package>`, `<payment>` i `<additional_line>`.

### 4.3 `<daily_report>`

```xml
<daily_report>
  <force>true</force>
</daily_report>
```

`force` jest opcjonalne i domyślnie wynosi `false`.

### 4.4 `<non_fiscal_printout>`

Linia tekstu:

```xml
<line>
  <text>Treść linii</text>
  <align>left</align>
  <wide>false</wide>
  <large>false</large>
</line>
```

Dozwolone wyrównanie:

```text
left
right
center
```

Kod QR:

```xml
<qr>
  <text>https://example.com</text>
</qr>
```

Nieznany element potomny zwraca:

```text
Unknown nonfiscal printout element: "<tag>"
```

### 4.5 `<read_unique_number>`

```xml
<command>
  <printer_id>warsztat24</printer_id>
  <read_unique_number />
</command>
```

Operacja wywołuje `pReadUniqueNumber` i dodaje wynik do odpowiedzi XML.

---

## 5. Konfiguracja drukarek

Plik: `ElzabRemotePrinter/printers`

```xml
<ArrayOfConnectionDefinition>
  <ConnectionDefinition>
    <ConnectionType>TCP_IP</ConnectionType>
    <Ip>192.168.1.23</Ip>
    <TcpPort>1001</TcpPort>
    <SerialPort>COM1</SerialPort>
    <BaudRate>9600</BaudRate>
    <Name>warsztat24</Name>
    <Active>true</Active>
    <StayConnected>true</StayConnected>
  </ConnectionDefinition>
</ArrayOfConnectionDefinition>
```

| Pole | Znaczenie |
|---|---|
| `ConnectionType` | `TCP_IP` albo `SERIAL_USB` |
| `Ip` | Adres IP drukarki |
| `TcpPort` | Port TCP drukarki |
| `SerialPort` | Port, np. `COM1` |
| `BaudRate` | Prędkość portu szeregowego |
| `Name` | Klucz `<printer_id>` |
| `Active` | Aktywuje konfigurację drukarki |
| `StayConnected` | Utrzymuje połączenie po operacji |

Domyślne wartości:

```text
TCP: 192.168.0.1:1001
Serial: COM1, 9600 baud
Timeout: 8 sekund
```

Przed operacją program wykonuje:

```text
Disconnect()
Connect()
SendToPrinter()
if !StayConnected: Disconnect()
```

---

## 6. API HTTP Bridge

`elzab-http-bridge` nasłuchuje wyłącznie na:

```text
127.0.0.1:9000
```

Przekazuje XML do:

```text
127.0.0.1:9999
```

### GET `/`

Zwraca `302` i przekierowuje do `/test`.

### GET `/test`

Zwraca osadzony formularz HTML drukowania paragonu.

### GET `/logs`

Zwraca najnowsze 200 wpisów dziennika HTTP/TCP jako plain text.

### OPTIONS `/print`

Obsługuje CORS preflight. Domyślny origin:

```text
http://127.0.0.1:9000
```

Konfiguracja CLI:

```powershell
elzab-http-bridge.exe --allow-origin http://localhost:5173
elzab-http-bridge.exe --allow-origin https://example.com
elzab-http-bridge.exe --allow-origin "*"
```

### POST `/print`

Wymagany nagłówek:

```text
Content-Type: application/xml
```

Treść musi być UTF-8 i zawierać dokładnie jeden dokument `<command>...</command>`. Limity:

```text
Maksymalne żądanie: 1 MiB
Maksymalna odpowiedź: 1 MiB
Timeout połączenia: 3 sekundy
Timeout odczytu/zapisu: 30 sekund
```

Deklaracje DTD i entity są odrzucane.

Przykład:

```bash
curl -i \
  -H 'Content-Type: application/xml; charset=utf-8' \
  --data-binary '<command><printer_id>warsztat24</printer_id><read_unique_number /></command>' \
  http://127.0.0.1:9000/print
```

Kody HTTP:

| Status | Przyczyna |
|---|---|
| 400 | Nieprawidłowa koperta XML |
| 403 | Host/origin odrzucony |
| 404 | Nieznana trasa |
| 413 | Żądanie większe niż 1 MiB |
| 415 | Nieprawidłowy Content-Type |
| 502 | Nieudana wymiana TCP z drukarką |

---

## 7. API JSON/WebSocket Elzab Print Server

Serwer nasłuchuje tylko `127.0.0.1`. Domyślny port WebSocket: `9788`.

Żądanie drukowania:

```json
{
  "kind": "print_receipt",
  "receipt": {
    "brand": "Przykład",
    "buyer_nip": "1234567890",
    "lines": [
      {
        "name": "Produkt",
        "quantity": "1",
        "unit_price_grosze": 10000,
        "vat": 0
      }
    ],
    "discount": {
      "vat": 0,
      "amount_grosze": 500
    },
    "advances": [],
    "payments": [
      {
        "form": "cash",
        "amount_grosze": 9500
      }
    ]
  }
}
```

Nieznane pola JSON są odrzucane.

Dozwolone sposoby płatności:

```text
cash
card
transfer
mobile
credit
```

Odpowiedź sukcesu:

```json
{
  "ok": true,
  "error": null,
  "message": null,
  "receipt_number": "123"
}
```

Odpowiedź błędu:

```json
{
  "ok": false,
  "error": "PrinterUnavailable",
  "message": "Opis",
  "receipt_number": null
}
```

Rodzaje błędów:

| Kod | Znaczenie |
|---|---|
| `InvalidRequest` | Niepoprawny JSON lub obliczenie fiskalne |
| `PrinterUnavailable` | Drukarka niedostępna lub timeout |
| `PrinterRefused` | Drukarka odrzuciła operację |
| `UncertainOutcome` | Odpowiedź uszkodzona lub wyniku nie można potwierdzić |

Serwer nie wysyła ponownie komendy po timeoutie albo damaged response ElzabSTX.

---

## 8. Protokół ElzabSTX symulatora

Struktura ramki:

```text
STX
identyfikator ramki i pola nagłówka
FS
ładunek CP1250
cztery szesnastkowe znaki CRC
ETX
```

Stałe:

| Symbol | Hex |
|---|---|
| STX | `02` |
| ETX | `03` |
| FS | `1C` |
| Separator pola | `1D` |
| Separator rekordu | `1E` |

CRC to CRC-16 z wielomianem `0xa001`; wartość początkowa wynosi zero.

Zaobserwowane komendy:

| Komenda | Odpowiedź emulatora |
|---|---|
| `XTR` | Tożsamość urządzenia |
| `FNR` | Identyfikator fiskalny/urządzenia |
| `YNR` | Numer unikalny |
| `XHR` | Odpowiedź CP1250 |
| `FTR` | Stawki VAT i sumy |
| `XCR` | Zegar |
| `SER` | Numer paragonu |
| `RNR` | Numer raportu |
| `LOR` | Otwarcie paragonu |
| `LIT` | Dodanie pozycji |
| `LCL` | Zamknięcie paragonu |
| `RRP` / `RPP` | Operacja raportu |

TCP:

```bash
./elzab-zeta-simulator --transport tcp --host 127.0.0.1 --tcp-port 9100
```

Linux pseudo-terminal USB/serial:

```bash
./elzab-zeta-simulator --transport usb
```

---

## 9. Kontrakt P/Invoke elzabdr.dll

Deklaracje znalezione w `ElzabRemotePrinter.exe` używają:

```text
DllName: elzabdr.dll
CallingConvention: StdCall
PreserveSig: true
```

### Połączenie

```text
CommunicationInit(int PortNo, int Speed, int Timeout)
CommunicationInit2(string IPadd, int port, int Timeout)
CommunicationEnd()
OptimizeTransmission()
ReadStatus(out int S0, out int S1, out int S2, out int S3)
ReadCodePage(out int CodePage)
convertCStringFromCP1250ToCurrentCodePage(string notEncoded, StringBuilder encoded)
getMaxAmountOfCharactersInLine()
getMaxAmountOfCharactersInArticleDescription()
getMaxAmountOfCharactersInUniversalNonFiscalPrintoutLine()
calculateValue(int quantity, int precision, int price)
```

### Paragon i płatność

```text
ReceiptConditions()
ReceiptBegin()
ReceiptToEJBegin()
ReceiptEnd(int Disc)
ReceiptEndEx(int Disc, int Type)
ReceiptEndEx2(int Disc, int Type, out int a, out int b, out int c,
             out int d, out int e, out int f, out int g)
ReceiptCancel()
ReceiptNumber(out int Number)
pReceiptItemEx(int Sprzed, string Nazwa, int Stawka, int Komunikat,
               int Ilosc, int MP, string Jedn, int Cena)
pReceiptItem(int Sprzed, string Nazwa, int Stawka, int Komunikat,
             int Ilosc, int MP, string Jedn, int Cena, out int Wartosc)
pReceiptPurchaserNIP(string NIP)
DiscountOrSurcharge(int Discount, int Value)
PercentDiscountOrSurcharge(int Discount, int Percent)
discountOrSurchargeToSubtotalSTX(int discountOrSurcharge, int amount,
                                 int addOrCancel, int valueOrPercent,
                                 int taxRate)
PrintSubtotal()
PackageItem(int Param, int Number, int Quantity, int Price)
PackageItemWithName(int Param, string Name, int Quantity, int Price)
advancePayment(int Value, int TaxRateNumber, string ArticleName)
pFillPayment(int Number, string Name, int Total, int Rest)
pSendPayment(int Number, string Name, int Total, int Rest)
pAdditionalCurrencyPayment(int Number, int IsChange, string Name,
                           uint PaidInForeignCurrency, int ExchangeRate,
                           int QAC, uint PaidInBaseCurrency)
ErasePayments()
OpenDrawer(int Number)
```

### Raporty i dane urządzenia

```text
DailyReport(int Unconditionally)
PeriodReport(int Fiscal, int yy1, int mm1, int dd1,
             int yy2, int mm2, int dd2)
LockedArticlesReport()
MonthlyReport(int Fiscal, int Year, int Month)
NumberReport(int Fiscal, int FirstNumber, int LastNumber)
DailyReportNumber(out int Number)
ReceiptNumber(out int Number)
PrinterStatusReport()
PrintControl(int BeforePrinting)
PrintResume()
WriteLineFeed(int Number)
ChangeTime(int Hour, int Minute)
SetVAT(out int Ile, int A, int B, int C, int D, int E, int F, int G)
ReadVAT(out int Ile, out int A, out int B, out int C,
        out int D, out int E, out int F, out int G)
sDeviceName(StringBuilder Name)
pDllVersion(StringBuilder Ver)
pDllAuthor(StringBuilder Auth)
pErrMessage(int Number, StringBuilder Message)
pCharsInArticleName(string Name)
pReadClock(StringBuilder Time)
pReadUniqueNumber(StringBuilder Number)
pReadTotal(StringBuilder Total)
pReadSelTotal(string Rate, StringBuilder Total)
pDisplayFP600(int Number, string Caption)
DeviceType(out int device, out int software)
CancellationReason(out int no, StringBuilder message)
isPrinterPharmacy(out int flag)
```

### Faktury i wydruk nefiskalny

```text
pInvoiceBegin(string Numer, string Nazwa1, string Nazwa2,
              string Nazwa3, string Nazwa4, string Nazwa5,
              string Nazwa6, string NIP)
pInvoiceBeginEx(string Numer, string Typ, int Kopie, int Podpis,
                string w1, string w2, string w3, string w4, string w5,
                string w6, string wPodpis,
                string o1, string o2, string o3, string o4, string o5,
                string o6, string oPodpis,
                string TerminPlatnosci, string FormaPlatnosci)
NonFiscalPrintoutBegin(int Number)
NonFiscalPrintoutEnd()
pAddNonFiscalPrintoutLine(string Text)
pNonFiscalPrintoutLine(int Nr, string Text, int IfA0)
addNonFiscalPrintoutLineSTX(string a, string b,
                            int justify, int generator,
                            int aStyle, int bStyle)
universalNonFiscalPrintoutBegin()
addUniversalNonFiscalPrintoutLine(string text, int alignment,
                                  int isWide, int isLarge)
universalNonFiscalPrintoutEnd()
addUniversalNonFiscalPrintoutQRCode(string text)
```

### Operacje apteczne

```text
medicineValuation(string name, string formAndDose, string packageContent,
                  int quantity, int decimalPoint, string unit,
                  string accepted, string prepared, string released,
                  string prescription, int price, int taxRateNumber,
                  int payment, string line1, string line2, string line3)
compoundingMedicineValuationBegin(string name, string formAndDose,
                                  string packageContent, int quantity,
                                  int decimalPoint, string unit,
                                  string accepted, string prepared,
                                  string released, string prescription)
addMedicineComponent(string name, int quantity, int decimalPoint,
                     string unit, int value)
compoundingMedicineValuationEnd(int value, int taxRateNumber, int payment,
                                string line1, string line2, string line3)
pharmacyReceiptItem(int sellOrCancel, string name, int taxRate,
                    int quantity, int decimalPoint, string unit, int price,
                    out int value, string prescriptionKind,
                    string prescriptionNumber, int itemValueAfterRefound,
                    string itemValueReduction)
prescriptionValuationBegin(string accepted, string prepared,
                           string released, string prescription)
addMedicineValuation(string name, string formAndDose, string packageContent,
                     int quantity, int decimalPoint, string unit, int price,
                     int taxRateNumber, int payment)
addCompoundingMedicineValuationBegin(string name, string formAndDose,
                                     string packageContent, int quantity,
                                     int decimalPoint, string unit)
addCompoundingMedicineValuationEnd(int value, int taxRateNumber, int payment)
prescriptionValuationEnd(int value, int payment,
                         string line1, string line2, string line3)
```

DLL zawiera dodatkowe ordinale eksportów. Ich dokładne sygnatury C/PInvoke nie są zadeklarowane w assembly managed i dlatego nie są uznawane za udokumentowane API publiczne.

---

## 10. Wyodrębnione zasoby

Lokalizacja: `extracted_resources/`

### Managed resources EXE

- `extracted_resources/exe_managed/ElzabRemotePrinter.ElzabRemotePrinter.resources`
- `extracted_resources/exe_managed/ElzabRemotePrinter.ElzabRemotePrinter.resx`
- `extracted_resources/exe_managed/ElzabRemotePrinter.Form2.resources`
- `extracted_resources/exe_managed/ElzabRemotePrinter.Properties.Resources.resources`
- `extracted_resources/exe_managed/notifyIcon1.ico`

Główny zasób managed zawiera `notifyIcon1.Icon`, odkodowany jako 9-wariantowa ikona Windows z wpisami PNG do 256 × 256.

Wyodrębnienie:

```bash
ikdasm ElzabRemotePrinter/ElzabRemotePrinter.exe
resgen ElzabRemotePrinter.ElzabRemotePrinter.resources \
  ElzabRemotePrinter.ElzabRemotePrinter.resx
```

### Natywne zasoby EXE

- `extracted_resources/exe_native/app.manifest`
- `extracted_resources/exe_native/exe_version_info.bin`

### Natywne zasoby DLL

- `extracted_resources/dll_native/dll_version_info.bin`

---

## 11. Bezpieczeństwo i ograniczenia

- Program komunikuje się z prawdziwymi urządzeniami fiskalnymi.
- API XML nie wykonuje kompletnej walidacji poprawności fiskalnej.
- Stawki VAT, ceny, sumy i płatności muszą być sprawdzane przez aplikację kliencką i drukarkę.
- HTTP Bridge domyślnie działa tylko na localhost.
- Wpisanie `*` w CORS pozwala dowolnej stronie wywoływać bridge i wymaga ostrożności.
- DLL native ma architekturę 32-bitową i musi pasować do środowiska uruchomieniowego.
- Emulator STX jest emulatorem, a nie certyfikowaną drukarką fiskalną.
