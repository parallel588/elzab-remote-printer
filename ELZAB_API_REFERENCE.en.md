# Complete ElzabRemotePrinter and elzabdr.dll API Reference

Analysis date: 2026-12-12

This document describes:

- `ElzabRemotePrinter/ElzabRemotePrinter.exe`
- `ElzabRemotePrinter/elzabdr.dll`
- `elzab-http-bridge`
- `elzab-print-server`
- `elzab-zeta-simulator`

The native DLL's internal algorithms are not available in source form. The DLL description below is based on PE metadata, managed P/Invoke declarations, imports, exports, strings, and disassembled IL.

---

## 1. Architecture

```text
HTTP or TCP client
        |
        | XML or JSON/WebSocket
        v
Elzab HTTP Bridge / Elzab Print Server
        |
        | TCP/XML or ElzabSTX
        v
ElzabRemotePrinter.exe
        |
        | P/Invoke, StdCall
        v
elzabdr.dll
        |
        +--> COM/USB/serial through Win32 APIs
        +--> TCP/IP through the library
        v
Elzab fiscal printer
```

Main flow:

```text
TCP client
  -> read UTF-8 data until </command>
  -> parse XML
  -> find printer_id
  -> connect or reuse printer connection
  -> call elzabdr.dll operations
  -> build XML response
  -> send it to the originating TCP socket
```

---

## 2. Binary files

### 2.1 ElzabRemotePrinter.exe

| Property | Value |
|---|---|
| Format | PE32, i386 |
| Type | Windows GUI / .NET WinForms |
| Assembly/file version | 1.0.5.0 |
| Company | ZUK Elzab S.A. |
| Product | ElzabRemotePrinter |
| Size | 253440 bytes |
| Runtime | Microsoft .NET Framework |
| Entry | `_CorExeMain` from mscoree.dll |
| SHA-256 | `cbb919edcc42411812a6f124bcdb57d1ffdba8de7d6e9f382774504e5ac1efd9` |

Relevant managed types include:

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

The XML parser uses the .NET assembly reference **System.Xml 4.0.0.0**, in particular:

```text
System.Xml.XmlDocument::.ctor()
System.Xml.XmlDocument::LoadXml(string)
System.Xml.XmlNode::SelectSingleNode(string)
System.Xml.XmlNode::SelectNodes(string)
System.Xml.XmlNode::get_FirstChild()
System.Xml.XmlNode::get_Value()
System.Xml.XmlNode::get_ChildNodes()
```

`System.Xml/XmlDocument` is not a separate file embedded in the EXE. It is a reference to the external .NET `System.Xml.dll`. Its usage is recoverable from the EXE's IL.

```bash
monodis ElzabRemotePrinter/ElzabRemotePrinter.exe > elzab-full.il
rg -n "System\.Xml|XmlDocument|LoadXml|SelectSingleNode|SelectNodes" elzab-full.il
```

### 2.2 elzabdr.dll

| Property | Value |
|---|---|
| Format | PE32 i386 DLL |
| Subsystem | Windows CUI |
| Size | 2078239 bytes |
| PE timestamp | 2020-01-24 15:10:04 |
| Exported names/ordinals | 1965 |
| Description | `Communication library for Elzab FP` |
| Author/company | Elzab S.A. |
| Architecture | x86 |
| SHA-256 | `eea3856d2fbbbeefe817e1e1572c809459f2170a5a43698dad27f2364c025b96` |

The DLL implements serial/COM and TCP communication and exposes functions for receipts, invoices, reports, VAT, additional currency, pharmacy operations, and non-fiscal printing.

---

## 3. ElzabRemotePrinter TCP/XML API

### 3.1 Transport

| Parameter | Value |
|---|---|
| Listening address | `0.0.0.0:9999` |
| Protocol | TCP |
| Body encoding | UTF-8 |
| Receive block size | 1024 bytes |
| Request terminator | exact text `</command>` |
| Accept backlog | 100 |
| Response | XML `<command>...</command>` sent to the same TCP socket |

The application builds a `StringBuilder`, appends received bytes, and extracts each complete document ending with `</command>`.

### 3.2 Root XML

```xml
<command>
  <printer_id>printer-name</printer_id>
  <operation>...</operation>
</command>
```

Rules:

- Exactly one main operation is allowed.
- `printer_id` is used as the runtime connection-key.
- XML is parsed using `System.Xml.XmlDocument`.
- Unknown operation names produce an exception.
- XML parsing failures produce `result=ERROR`.

Supported main operations:

| Tag | Purpose |
|---|---|
| `receipt` | Fiscal receipt |
| `invoice` | Invoice |
| `daily_report` | Daily report |
| `non_fiscal_printout` | Non-fiscal printout |
| `read_unique_number` | Read the unique device number |

Errors:

```text
Too many operations in one command
Unknown operation "<name>"
No operations in the command
Error while parsing XML command
No printer with passed id
```

### 3.3 XML response

Success:

```xml
<command>
  <result>OK</result>
  <!-- optional operation-specific XML -->
</command>
```

Error:

```xml
<command>
  <result>ERROR</result>
  <message>Error text</message>
</command>
```

---

## 4. XML operations

### 4.1 `<receipt>`

```xml
<command>
  <printer_id>warsztat24</printer_id>
  <receipt>
    <item>
      <name>Product</name>
      <price>10.50</price>
      <tax_rate>A</tax_rate>
      <quantity>1</quantity>
      <is_correction>false</is_correction>
      <unit>pcs.</unit>
    </item>
    <payment>
      <name>Cash</name>
      <value>10.50</value>
    </payment>
  </receipt>
</command>
```

#### `<item>`

| Field | Type | Required | Default/behavior |
|---|---|---|---|
| `name` | string | Yes | Item name |
| `price` | decimal string | Yes | Maximum two decimal places |
| `tax_rate` | integer or letter | Yes | VAT slot |
| `quantity` | decimal string | No | `1` |
| `is_correction` | boolean | No | `false` |
| `unit` | string | No | `szt.` |

VAT values may be `0` through `7`, or letters `A` through `G`. A letter is converted as `upper(letter) - 'A' + 1`.

#### `<payment>`

| Field | Type | Required |
|---|---|---|
| `name` | string | Yes |
| `value` | decimal string | Yes |

Payment numbers are assigned sequentially starting at 1.

#### `<package>`

```xml
<package>
  <number>1</number>
  <price>10.50</price>
  <return>false</return>
  <quantity>1</quantity>
</package>
```

`quantity` defaults to `1`; `return` defaults to `false`.

#### `<additional_line>`

```xml
<additional_line>
  <text>Thank you</text>
</additional_line>
```

#### `<purchaser_nip>`

```xml
<purchaser_nip>1234567890</purchaser_nip>
```

### 4.2 `<invoice>`

```xml
<invoice>
  <number>Invoice number</number>
  <purchaser_signature>Purchaser signature</purchaser_signature>
  <seller_signature>Seller signature</seller_signature>
  <purchaser_data>
    <line>Purchaser line 1</line>
  </purchaser_data>
  <seller_data>
    <line>Seller line 1</line>
  </seller_data>
  <type>Invoice type</type>
  <copies>1</copies>
  <payment_form>Bank transfer</payment_form>
  <payment_date>2026-12-12</payment_date>
  <print_signature_fields>true</print_signature_fields>
</invoice>
```

Defaults:

| Field | Default |
|---|---|
| Purchaser/seller signatures | empty |
| Purchaser/seller data | empty list |
| `type` | empty |
| `copies` | 1 |
| `payment_form` | empty |
| `payment_date` | empty |
| `print_signature_fields` | true |

The invoice also accepts `<item>`, `<package>`, `<payment>`, and `<additional_line>`.

### 4.3 `<daily_report>`

```xml
<daily_report>
  <force>true</force>
</daily_report>
```

`force` is optional and defaults to `false`.

### 4.4 `<non_fiscal_printout>`

Text line:

```xml
<line>
  <text>Line text</text>
  <align>left</align>
  <wide>false</wide>
  <large>false</large>
</line>
```

Alignment values:

```text
left
right
center
```

QR code:

```xml
<qr>
  <text>https://example.com</text>
</qr>
```

Unknown child elements return:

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

The operation calls `pReadUniqueNumber` and adds the operation-specific result XML to the response.

---

## 5. Printer configuration

File: `ElzabRemotePrinter/printers`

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

| Field | Purpose |
|---|---|
| `ConnectionType` | `TCP_IP` or `SERIAL_USB` |
| `Ip` | Printer IP address |
| `TcpPort` | Printer TCP port |
| `SerialPort` | Serial port such as `COM1` |
| `BaudRate` | Serial communication speed |
| `Name` | `<printer_id>` key |
| `Active` | Enables the printer |
| `StayConnected` | Keep the connection open after operations |

Defaults:

```text
TCP: 192.168.0.1:1001
Serial: COM1, 9600 baud
Timeout: 8 seconds
```

Before each operation the application calls:

```text
Disconnect()
Connect()
SendToPrinter()
if !StayConnected: Disconnect()
```

---

## 6. HTTP bridge API

The `elzab-http-bridge` listens only on:

```text
127.0.0.1:9000
```

It forwards XML to:

```text
127.0.0.1:9999
```

### GET `/`

Returns `302` and redirects to `/test`.

### GET `/test`

Returns the bundled receipt HTML form.

### GET `/logs`

Returns the latest 200 in-memory HTTP/TCP log entries as plain text.

### OPTIONS `/print`

Handles CORS preflight. The default allowed origin is:

```text
http://127.0.0.1:9000
```

Command-line configuration:

```powershell
elzab-http-bridge.exe --allow-origin http://localhost:5173
elzab-http-bridge.exe --allow-origin https://example.com
elzab-http-bridge.exe --allow-origin "*"
```

### POST `/print`

Required header:

```text
Content-Type: application/xml
```

The body must be UTF-8 and contain exactly one `<command>...</command>` document. Limits:

```text
Maximum request: 1 MiB
Maximum response: 1 MiB
Connect timeout: 3 seconds
Read/write timeout: 30 seconds
```

DTD and entity declarations are rejected.

Example:

```bash
curl -i \
  -H 'Content-Type: application/xml; charset=utf-8' \
  --data-binary '<command><printer_id>warsztat24</printer_id><read_unique_number /></command>' \
  http://127.0.0.1:9000/print
```

HTTP status codes:

| Status | Reason |
|---|---|
| 400 | Invalid XML envelope |
| 403 | Host/origin rejected |
| 404 | Unknown route |
| 413 | Request larger than 1 MiB |
| 415 | Invalid Content-Type |
| 502 | Printer TCP exchange failed |

---

## 7. Elzab Print Server JSON/WebSocket API

The server binds only to `127.0.0.1`. The default WebSocket port is `9788`.

Print request:

```json
{
  "kind": "print_receipt",
  "receipt": {
    "brand": "Example",
    "buyer_nip": "1234567890",
    "lines": [
      {
        "name": "Product",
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

Unknown JSON fields are rejected.

Payment forms:

```text
cash
card
transfer
mobile
credit
```

Success response:

```json
{
  "ok": true,
  "error": null,
  "message": null,
  "receipt_number": "123"
}
```

Failure response:

```json
{
  "ok": false,
  "error": "PrinterUnavailable",
  "message": "Description",
  "receipt_number": null
}
```

Error kinds:

| Kind | Meaning |
|---|---|
| `InvalidRequest` | Invalid JSON or fiscal calculation |
| `PrinterUnavailable` | Printer unavailable or timeout |
| `PrinterRefused` | Printer rejected the operation |
| `UncertainOutcome` | Response damaged or outcome cannot be confirmed |

The print server never repeats a command after timeout or a damaged STX response.

---

## 8. ElzabSTX protocol used by the simulator

Frame structure:

```text
STX
frame-id and header fields
FS
CP1250 payload
four hexadecimal CRC characters
ETX
```

Constants:

| Symbol | Hex |
|---|---|
| STX | `02` |
| ETX | `03` |
| FS | `1C` |
| Field separator | `1D` |
| Record separator | `1E` |

CRC is CRC-16 with polynomial `0xa001`; initial value is zero.

Observed commands:

| Command | Emulator response |
|---|---|
| `XTR` | Device identity |
| `FNR` | Fiscal/device identifier |
| `YNR` | Unique number |
| `XHR` | CP1250 response |
| `FTR` | VAT/total values |
| `XCR` | Clock |
| `SER` | Receipt number |
| `RNR` | Report number |
| `LOR` | Open receipt |
| `LIT` | Add receipt item |
| `LCL` | Close receipt |
| `RRP` / `RPP` | Report operation |

TCP:

```bash
./elzab-zeta-simulator --transport tcp --host 127.0.0.1 --tcp-port 9100
```

Linux USB/serial pseudo-terminal:

```bash
./elzab-zeta-simulator --transport usb
```

---

## 9. elzabdr.dll P/Invoke contract

The declarations found in `ElzabRemotePrinter.exe` use:

```text
DllName: elzabdr.dll
CallingConvention: StdCall
PreserveSig: true
```

### Connection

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

### Receipt and payment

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

### Reports and device data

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

### Invoices and non-fiscal print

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

### Pharmacy operations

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

Additional exported ordinals exist, but their C/PInvoke signatures are not declared in the managed assembly and are therefore not documented as supported public APIs.

---

## 10. Extracted resources

Location: `extracted_resources/`

### Managed EXE resources

- `extracted_resources/exe_managed/ElzabRemotePrinter.ElzabRemotePrinter.resources`
- `extracted_resources/exe_managed/ElzabRemotePrinter.ElzabRemotePrinter.resx`
- `extracted_resources/exe_managed/ElzabRemotePrinter.Form2.resources`
- `extracted_resources/exe_managed/ElzabRemotePrinter.Properties.Resources.resources`
- `extracted_resources/exe_managed/notifyIcon1.ico`

The main managed resource contains `notifyIcon1.Icon`, decoded as a 9-size Windows icon with PNG entries up to 256 × 256.

Extraction:

```bash
ikdasm ElzabRemotePrinter/ElzabRemotePrinter.exe
resgen ElzabRemotePrinter.ElzabRemotePrinter.resources \
  ElzabRemotePrinter.ElzabRemotePrinter.resx
```

### Native EXE resources

- `extracted_resources/exe_native/app.manifest`
- `extracted_resources/exe_native/exe_version_info.bin`

### Native DLL resources

- `extracted_resources/dll_native/dll_version_info.bin`

---

## 11. Safety and limitations

- This software communicates with real fiscal devices.
- The XML API does not provide complete fiscal correctness validation.
- VAT, prices, totals, and payment amounts must be validated by the client and the printer.
- The HTTP bridge is localhost-only by default.
- Wildcard CORS allows any website to call the bridge and should be used carefully.
- Native DLL is 32-bit and must match the 32-bit runtime environment.
- The STX simulator is an emulator, not a certified fiscal device.
