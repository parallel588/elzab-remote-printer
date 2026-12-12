# Полное описание ElzabRemotePrinter и связанных API

Дата анализа: 2026-12-12

Языковые версии:

- [English](/home/wiseqaa/projects/open-source/elzab/ELZAB_API_REFERENCE.en.md)
- [Polski](/home/wiseqaa/projects/open-source/elzab/ELZAB_API_REFERENCE.pl.md)

Этот документ описывает собранное по двоичным файлам и исходникам проекта:

- `ElzabRemotePrinter/ElzabRemotePrinter.exe`
- `ElzabRemotePrinter/elzabdr.dll`
- HTTP-мост `elzab-http-bridge`
- JSON/WebSocket-сервер `elzab-print-server`
- протоколный эмулятор `elzab-zeta-simulator`

Документ фиксирует наблюдаемое и проверяемое поведение. Внутренние алгоритмы native-DLL частично недоступны из-за отсутствия исходников и были описаны по P/Invoke-разоблачениям, экспортам и импортам Windows API.

---

## 1. Компоненты и архитектура

```text
HTTP или TCP-клиент
        |
        | XML или JSON/WebSocket
        v
Elzab HTTP Bridge / Elzab Print Server
        |
        | TCP/XML или ElzabSTX
        v
ElzabRemotePrinter.exe
        |
        | P/Invoke, StdCall
        v
elzabdr.dll
        |
        +--> COM/USB/serial через Win32 API
        +--> TCP/IP через библиотеку
        v
Elzab FP / Zeta printer
```

Основной путь для `ElzabRemotePrinter.exe`:

```text
Клиент:9999
  -> асинхронный TCP Socket
  -> UTF-8 чтение до "</command>"
  -> XmlDocument / Xml.Linq
  -> поиск printer_id
  -> создание или переиспользование соединения
  -> операции dll через Elzabdr
  -> XML-ответ
  -> отправка тому же TCP-клиенту
```

---

## 2. Бинарные файлы

### 2.1 ElzabRemotePrinter.exe

| Свойство | Значение |
|---|---|
| Формат | PE32, i386 |
| Тип | Windows GUI .NET/WinForms |
| Версия сборки | 1.0.5.0 |
| Версия файла | 1.0.5.0 |
| CompanyName | ZUK Elzab S.A. |
| ProductName | ElzabRemotePrinter |
| OriginalFilename | ElzabRemotePrinter.exe |
| Размер | 253440 байт |
| Runtime | Microsoft .NET Framework |
| Entry | `_CorExeMain`, mscoree.dll |
| PDB-путь сборки | `C:\Users\marcin.olejnik\source\repos\ElzabRemotePrinter\ElzabRemotePrinter\obj\x86\Release\ElzabRemotePrinter.pdb` |
| SHA-256 | `cbb919edcc42411812a6f124bcdb57d1ffdba8de7d6e9f382774504e5ac1efd9` |

Программа запрашивает имя процесса, чтобы запрещать второй экземпляр.

Основные managed-классы:

- `ElzabRemotePrinter.Executor`
- `ElzabRemotePrinter.Printers`
- `ElzabRemotePrinter.ConnectionDefinition`
- `ElzabRemotePrinter.AsynchronousSocketListener`
- `ElzabRemotePrinter.XmlParser`
- `ElzabRemotePrinter.ElzabRemotePrinter`
- `ElzabRemotePrinter.Form2`
- `ElzabRemotePrinter.NonFiscalPrintout`
- `Receipt.SingleReceipt`
- `Receipt.SingleInvoice`
- `Receipt.SalesDocument`
- `Receipt.ElzabdrModule.Elzabdr`
- `Receipt.ElzabdrModule.ImportedMethods`
- `Receipt.OperationsOnPrinter.DailyReport`
- `Receipt.ReceiptElements.*`

### 2.2 elzabdr.dll

| Свойство | Значение |
|---|---|
| Формат | PE32 i386 DLL |
| Подсистема | Windows CUI |
| Размер | 2078239 байт |
| Time/DateStamp PE | 2020-01-24 15:10:04 |
| Экспортов в PE-таблице | 1965 имён/ordinal |
| Описание строк ресурса | `Communication library for Elzab FP` |
| Автор/компания | Elzab S.A. |
| Архитектура | x86 |
| SHA-256 | `eea3856d2fbbbeefe817e1e1572c809459f2170a5a43698dad27f2364c025b96` |

DLL реализует связи с COM-портом и сетью и предоставляет большой набор экспортов для чеков, отчётов, состояния, НДС, дополнительной валюты, фармацевтических операций и нефискальной печати.

---

## 3. Входящий TCP/XML API ElzabRemotePrinter

### 3.1 Транспорт

| Параметр | Значение |
|---|---|
| Адрес прослушивания | `0.0.0.0:9999` |
| Протокол | TCP |
| Кодировка тела | UTF-8 |
| Буфер чтения | 1024 байта |
| Длина socket-read каждого callback | до 1024 байт |
| Разделитель запроса | точная закрывающая строка `</command>` |
| Ответ | XML-блок `<command>...</command>` |
| Backlog accept-соединений | 100 |
| Формат ответа | отправляется тому socket-клиенту, с которого поступила команда |

Сервер извлекает из накопленного буфера столько документов, сколько содержит закрывающих тегов `</command>`, включая символ новой строки после тега:

```text
IndexOf("</command>") + 10 байтов
```

Ответы идут через отдельную producer-очередь и асинхронно отправляются по remote endpoint исходного socket-клиента.

### 3.2 Корневая структура XML

Обязательное поле:

```xml
<command>
  <printer_id>имя-принтера</printer_id>
  <операция>...</операция>
</command>
```

Правила:

- В одном `<command>` допустима только одна основная операция.
- `<printer_id>` служит ключом для поиска конфигурации в runtime dictionary.
- Операции ищутся только по точным именам тегов.
- XML загружается через `System.Xml`/`XmlDocument`.
- Дополнительные неизвестные элементы внутри операции могут приводить к ошибкам конкретного парсера.
- Если XML не разберётся, ответ содержит `result=ERROR`.

`System.Xml/XmlDocument` извлекается непосредственно из managed EXE; это не догадка по
поведенческим признакам. В метаданных сборки указан assembly reference на `System.Xml`,
а в IL-коде присутствуют вызовы:

```text
System.Xml.XmlDocument::.ctor()
System.Xml.XmlDocument::LoadXml(string)
System.Xml.XmlNode::SelectSingleNode(string)
System.Xml.XmlNode::get_FirstChild()
System.Xml.XmlNode::get_Value()
System.Xml.XmlNode::get_ChildNodes()
System.Xml.XmlNode::SelectNodes(string)
```

Например, метод `ElzabRemotePrinter.XmlParser.GetPrinterId` сначала создаёт
`XmlDocument`, вызывает `LoadXml(string)`, затем выполняет XPath
`command/printer_id` и читает значение первого дочернего узла.

Извлечь реализацию можно через Mono disassembler:

```bash
monodis ElzabRemotePrinter/ElzabRemotePrinter.exe > elzab-full.il
rg -n "System\\.Xml|XmlDocument|LoadXml|SelectSingleNode|SelectNodes" elzab-full.il
```

Для просмотра managed-метаданных и имён типов:

```bash
monodis --assembly ElzabRemotePrinter/ElzabRemotePrinter.exe
monodis --typedef ElzabRemotePrinter/ElzabRemotePrinter.exe
monodis --method ElzabRemotePrinter/ElzabRemotePrinter.exe
monodis --strings ElzabRemotePrinter/ElzabRemotePrinter.exe
```

Основные операции:

| Тег | Назначение |
|---|---|
| `receipt` | Фискальный чек |
| `invoice` | Счёт-фактура |
| `daily_report` | Суточный отчёт |
| `non_fiscal_printout` | Нефискальная печать |
| `read_unique_number` | Уникальный номер устройства |
| `printer_id` | Резервный технический элемент; основная операция отсутствует |

Если в `<command>` две операции из списка `receipt`, `invoice`, `daily_report`, `non_fiscal_printout`, `read_unique_number`, сервер отвечает:

```text
Too many operations in one command
```

Если операция не распознана:

```text
Unknown operation "<name>"
```

Если ни одной операции нет:

```text
No operations in the command
```

### 3.3 Ответы

Успех:

```xml
<command>
  <result>OK</result>
  <!-- необязательный XElement ответа операции -->
</command>
```

Ошибка разбора XML или принтерной операции:

```xml
<command>
  <result>ERROR</result>
  <message>Текст ошибки</message>
</command>
```

Ошибки парсера и принтера различаются текстом сообщения:

```text
Error while parsing XML command
No printer with passed id
```

Для одного блока ответа из операции чтения могут добавляться собственные элементы с уникальным номером или отчётными значениями.

---

## 4. XML API операций

## 4.1 Чек: `<receipt>`

Минимальный пример:

```xml
<command>
  <printer_id>warsztat24</printer_id>
  <receipt>
    <item>
      <name>Товар</name>
      <price>10.50</price>
      <tax_rate>A</tax_rate>
      <quantity>1</quantity>
      <is_correction>false</is_correction>
      <unit>шт.</unit>
    </item>
    <payment>
      <name>Gotówka</name>
      <value>10.50</value>
    </payment>
  </receipt>
</command>
```

### `<item>`

| Поле | Тип | Обязательность | Значение |
|---|---|---|---|
| `name` | string | Да | Название товара |
| `price` | decimal string | Да | Цена с точностью максимум 2 знака |
| `tax_rate` | int или letter | Да | НДС/налоговая ставка |
| `quantity` | decimal string | Нет | Количество; по умолчанию 1 |
| `is_correction` | bool | Нет | Коррекция позиции |
| `unit` | string | Нет | Единица измерения; по умолчанию `szt.` |

Расчёт чисел:

- Цена разбирается как integer quantity plus precision.
- Для текста максимальная точность цены: 2 знака.
- Количество разбирается как строковое десятичное значение.
- НДС может быть:

```text
0, 1, 2, 3, 4, 5, 6, 7
A, B, C, D, E, F, G
```

Для букв ставка вычисляется как `ToUpper(letter) - 'A' + 1`.

Сообщения ошибок:

```text
Wrong price
```

### `<payment>`

| Поле | Тип | Обязательность | Значение |
|---|---|---|---|
| `name` | string | Да | Название способа оплаты |
| `value` | decimal string | Да | Сумма оплаты |

Нумерация платежей начинается с 1. Изменение сдачи в базовой версии парсера не задаётся.

### `<package>`

| Поле | Тип | Обязательность | Значение |
|---|---|---|---|
| `number` | int | Да | Номер товара/пакета |
| `price` | decimal string | Да | Цена; точность максимум 2 |
| `return` | bool | Нет | Признак возврата |
| `quantity` | int | Нет | Количество; по умолчанию 1 |

Если `return=false`, логический признак продажи передаётся как:

```text
isSell = true
```

Для возврата передаётся отрицательная операция продажи.

### `<additional_line>`

```xml
<additional_line>
  <text>Дополнительный текст</text>
</additional_line>
```

### `<purchaser_nip>`

```xml
<purchaser_nip>1234567890</purchaser_nip>
```

Если поля нет, исключение молча игнорируется.

---

## 4.2 Счёт-фактура: `<invoice>`

Пример структуры:

```xml
<invoice>
  <number>Номер счёта</number>

  <purchaser_signature>Подпись покупателя</purchaser_signature>
  <seller_signature>Подпись продавца</seller_signature>

  <purchaser_data>
    <line>Покупатель строка 1</line>
    <line>Покупатель строка 2</line>
  </purchaser_data>

  <seller_data>
    <line>Продавец строка 1</line>
    <line>Продавец строка 2</line>
  </seller_data>

  <type>Тип документа</type>
  <copies>1</copies>
  <payment_form>Форма оплаты</payment_form>
  <payment_date>2026-12-12</payment_date>
  <print_signature_fields>true</print_signature_fields>

  <!-- те же item, package, payment и additional_line, что и у receipt -->
</invoice>
```

Поля:

| Поле | Значение | Значение по умолчанию |
|---|---|---|
| `number` | Номер счёта | обязательное |
| `purchaser_signature` | Подпись покупателя | пусто |
| `seller_signature` | Подпись продавца | пусто |
| `purchaser_data/line` | Строки покупателя | пустой список |
| `seller_data/line` | Строки продавца | пустой список |
| `type` | Тип документа | пусто |
| `copies` | Число копий | 1 |
| `payment_form` | Форма оплаты | пусто |
| `payment_date` | Срок/дата оплаты | пусто |
| `print_signature_fields` | Печатать поля подписей | true |

---

## 4.3 Суточный отчёт: `<daily_report>`

```xml
<daily_report>
  <force>true</force>
</daily_report>
```

`force` необязателен. Если отсутствует или не парсится как bool, используется `false`.

---

## 4.4 Нефискальная печать: `<non_fiscal_printout>`

Строка текста:

```xml
<line>
  <text>Строка</text>
  <align>left</align>
  <wide>false</wide>
  <large>false</large>
</line>
```

Параметры линии:

| Поле | Значение по умолчанию |
|---|---|
| `text` | обязательное |
| `align=left` | левое выравнивание |
| `align=center` | центрирование |
| `align=right` | правое выравнивание |
| `wide=false` | обычная ширина |
| `large=false` | обычная высота |

QR-код:

```xml
<qr>
  <text>https://example.com</text>
</qr>
```

Любой другой дочерний тег возвращает:

```text
Unknown nonfiscal printout element: "<tag>"
```

---

## 4.5 Уникальный номер: `<read_unique_number>`

Пример:

```xml
<command>
  <printer_id>warsztat24</printer_id>
  <read_unique_number />
</command>
```

Операция вызывает native API чтения уникального номера и формирует XML-ответ операции через класс `ReadUniqueNumber`.

---

## 5. Конфигурация принтеров

Файл: `ElzabRemotePrinter/printers`

```xml
<?xml version="1.0" encoding="utf-8"?>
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

### Поля конфигурации

| Поле | Значение |
|---|---|
| `ConnectionType` | `TCP_IP` или `SERIAL_USB` |
| `Ip` | IP-принтера |
| `TcpPort` | TCP-порт Elzab-принтера |
| `SerialPort` | Пример: `COM1` |
| `BaudRate` | Скорость COM-порта |
| `Name` | Уникальный ключ `<printer_id>` |
| `Active` | Активна ли конфигурация |
| `StayConnected` | Не закрывать COM/TCP-соединение после операции |

### TCP соединение

```text
IP: конфигурация Ip
Port: конфигурация TcpPort
Timeout: 8 секунд
Debug: false
```

### Serial/USB

```text
COM number: SerialPort.Replace("COM", "")
Baud: конфигурация BaudRate
Timeout: 8 секунд
Debug: false
```

Примерные значения COM по умолчанию в UI:

```text
COM1
9600
TCP 192.168.0.1:1001
```

Перед каждой операцией код делает:

```text
Disconnect()
Connect()
SendToPrinter()
if !StayConnected -> Disconnect()
```

Это означает, что даже при постоянном соединении перед операцией встречается явный disconnect/connect.

---

## 6. HTTP Bridge API

Файл: `elzab-http-bridge`

Прослушивание:

```text
127.0.0.1:9000
```

TCP forwarding:

```text
127.0.0.1:9999
```

Bridge принимает только локальный Host:

```text
Host: 127.0.0.1:9000
```

### 6.1 GET `/`

Возвращает `302` с заголовком:

```text
Location: /test
X-Content-Type-Options: nosniff
```

### 6.2 GET `/test`

Возвращает встроенную HTML receipt-form.

`Content-Type`:

```text
text/html; charset=utf-8
```

### 6.3 GET `/logs`

Возвращает последние 200 событий в формате plain text. События хранятся только в памяти.

Журнал содержит:

- HTTP source/method/URL/host/origin/content-type
- полученный XML
- TCP destination
- отправленную команду
- ответ принтера
- ошибки подключения

### 6.4 OPTIONS `/print`

CORS preflight.

Требования:

```text
Origin присутствует
Access-Control-Request-Method = POST
Access-Control-Request-Headers содержит только Content-Type
```

Успех:

```text
HTTP 204
Access-Control-Allow-Origin: <origin>
```

Конфигурация CORS:

```text
--allow-origin http://localhost:5173
--allow-origin https://example.com
--allow-origin "*"
```

Wildcard нельзя совмещать с конкретными origin.

По умолчанию разрешён:

```text
http://127.0.0.1:9000
```

### 6.5 POST `/print`

Заголовок:

```text
Content-Type: application/xml
```

Допустимый вариант:

```text
Content-Type: application/xml; charset=utf-8
```

Тело:

- UTF-8
- ровно один документ `<command>...</command>`
- максимум 1 MiB
- XML может иметь окружение whitespace и CR/LF
- не допускаются DOCTYPE и дополнительный XML вне одного корня

Ответ успеха bridge:

```text
HTTP 200
Content-Type: application/xml; charset=utf-8
```

Тело — ответ от `127.0.0.1:9999`.

Коды bridge:

| Код | Причина |
|---|---|
| 400 | Неверный XML envelope или несколько `<command>` |
| 403 | Неверный host/origin |
| 404 | Неизвестный route |
| 413 | Тело больше 1 MiB |
| 415 | Неверный Content-Type |
| 502 | Не удалось установить TCP-соединение или выполнить обмен |

Пример запроса bridge:

```bash
curl -i \
  -H 'Content-Type: application/xml; charset=utf-8' \
  --data-binary '<command><printer_id>warsztat24</printer_id><read_unique_number /></command>' \
  http://127.0.0.1:9000/print
```

Таймаут подключения HTTP bridge к printer TCP:

```text
3 секунды
```

Таймаут чтения и записи HTTP bridge после подключения:

```text
30 секунд
```

Размер ответа ограничен 1 MiB.

---

## 7. JSON API Elzab Print Server

Elzab Print Server предоставляет отдельный локальный WebSocket API.

| Параметр | Значение |
|---|---|
| Host | `127.0.0.1` |
| Порт | 9788 по умолчанию |
| Протокол | WebSocket |
| Route | `/` |
| JSON | Serde, unknown fields запрещены |
| Максимум payload логов | 16 KiB |

Конфигурация порта хранится локально; сервер не слушает внешние интерфейсы.

### Входящий JSON print request

```json
{
  "kind": "print_receipt",
  "receipt": {
    "brand": "Example Sp. z o.o.",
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

### Поля `PrintRequest`

| Поле | Тип | Обязательность |
|---|---|---|
| `kind` | string | Да, используется как `print_receipt` |
| `receipt.brand` | string | Да |
| `receipt.buyer_nip` | string или null | Нет |
| `receipt.lines` | array | Необязательно, по умолчанию [] |
| `receipt.discount` | object или null | Нет |
| `receipt.advances` | array | Необязательно, по умолчанию [] |
| `receipt.payments` | array | Необязательно, по умолчанию [] |

### `Line`

| Поле | Тип |
|---|---|
| `name` | string |
| `quantity` | string |
| `unit_price_grosze` | unsigned 64-bit |
| `vat` | unsigned 8-bit |

`quantity` передаётся строкой и парсится сервером.

### `Discount`

| Поле | Тип |
|---|---|
| `vat` | unsigned 8-bit |
| `amount_grosze` | unsigned 64-bit |

### `Advance`

| Поле | Тип |
|---|---|
| `vat` | unsigned 8-bit |
| `amount_grosze` | unsigned 64-bit |

### `Payment`

```json
{
  "form": "cash",
  "amount_grosze": 9500
}
```

Допустимые способы оплаты:

```text
cash
card
transfer
mobile
credit
```

### Ответ `PrintResponse`

Успех:

```json
{
  "ok": true,
  "error": null,
  "message": null,
  "receipt_number": "123"
}
```

Ошибка:

```json
{
  "ok": false,
  "error": "PrinterUnavailable",
  "message": "Описание ошибки",
  "receipt_number": null
}
```

Возможные `error`:

| Значение | Значение |
|---|---|
| `InvalidRequest` | Неверный JSON или невалидный фискальный расчёт |
| `PrinterUnavailable` | Принтер недоступен или ошибка транспортного таймаута |
| `PrinterRefused` | Принтер отклонил действие |
| `UncertainOutcome` | Поврежден/неполный ответ; исход операции нельзя однозначно подтвердить |

Критичная гарантия print server:

- На timeout или damaged STX-response повторная команда не отправляется.
- Платёжные суммы должны совпадать с продажами минус авансы и скидка.

---

## 8. Протокол ElzabSTX эмулятора

Эмулятор реализован в `elzab-zeta-simulator`.

### 8.1 Транспорт

TCP:

```bash
./elzab-zeta-simulator --transport tcp --host 127.0.0.1 --tcp-port 9100
```

USB/serial на Linux создаёт pseudo-terminal:

```bash
./elzab-zeta-simulator --transport usb
```

Serial baud задаётся аргументом эмулятора.

### 8.2 Формат frame

```text
STX
header/body-кодировка
FS
CP1250 payload
4 hex-символа CRC16
ETX
```

Константы:

| Символ | Hex |
|---|---|
| STX | `02` |
| ETX | `03` |
| FS | `1C` |
| GS-like parameter separator observed | `1D` |
| record separator observed | `1E` |

Структура encode:

```text
02
<frame id><1D>SA<1D>1<1D>1<1D>NDT
1C
<CP1250 body>
<4 hex digits CRC16 Modbus>
03
```

Frame ID:

- максимум 9 символов
- только ASCII-цифры

CRC:

```text
полином 0xa001
начальное значение 0
начинается со всех байтов после STX и заканчивается перед checksum
```

### 8.3 Команды эмулятора

| Команда | Ответ эмулятора |
|---|---|
| `XTR` | `ELZAB ZETA ONLINE`, `C172`, версия |
| `FNR` | тестовый serial/firmware identifier |
| `YNR` | `F1234567890` |
| `XHR` | `wACP1250` |
| `ySR` | VAT slots/параметры |
| `YYR` | статусная информация |
| `yHR` | параметрический ответ или unique number |
| `FTR` | налоговые ставки и totals |
| `XCR` | clock |
| `LPC` | print condition |
| `SER` | номер чека |
| `RNR` | номер отчёта |
| `LOR` | открыть чек |
| `LNP` | новая строка платежа |
| `LIT` | добавить строку |
| `LDS` | скидка/снижение |
| `LBP` | начать оплату |
| `LCL` | закрыть чек |
| `RRP`, `RPP` | отчётные операции |
| unknown | `0` |

Протоколный эмулятор представляет собой reference implementation и не является реальным фискальным принтером.

---

## 9. Полный P/Invoke контракт, обнаруженный в ElzabRemotePrinter.exe

Все следующие методы импортируются из `elzabdr.dll` по StdCall. Все без исключения возвратный тип — `int32`, если не указано иначе.

### Соединение и общие операции

```text
CommunicationInit(int PortNo, int Speed, int Timeout)
CommunicationInit2(string IPadd, int port, int Timeout)
CommunicationEnd()
Communication library is paired with COM and TCP connection wrappers
OptimizeTransmission()
onlinePrinter()
LastError()
ReadStatus(out int S0, out int S1, out int S2, out int S3)
ReadCodePage(out int CodePage)
convertCStringFromCP1250ToCurrentCodePage(string notEncoded, StringBuilder encoded)
getMaxAmountOfCharactersInLine()
getMaxAmountOfCharactersInArticleDescription()
getMaxAmountOfCharactersInUniversalNonFiscalPrintoutLine()
calculateValue(int quantity, int precision, int price)
```

### Чек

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
```

### Оплаты

```text
pFillPayment(int Number, string Name, int Total, int Rest)
pSendPayment(int Number, string Name, int Total, int Rest)
pAdditionalCurrencyPayment(int Number, int IsChange, string Name,
                           uint PaidInForeignCurrency, int ExchangeRate,
                           int QAC, uint PaidInBaseCurrency)
pCurrencyPayment1(string a, string b, int c, int d, int e)
pCurrencyPayment2(uint a, uint b, int c, int d, int e)
ErasePayments()
```

### Отчёты и сервисные операции

```text
DailyReport(int Unconditionally)
PeriodReport(int Fiscal, int yy1, int mm1, int dd1,
             int yy2, int mm2, int dd2)
LockedArticlesReport()
MonthlyReport(int Fiscal, int Year, int Month)
NumberReport(int Fiscal, int FirstNumber, int LastNumber)
DailyReportNumber(out int Number)
PrinterStatusReport()
PrintControl(int BeforePrinting)
PrintResume()
WriteLineFeed(int Number)
OpenDrawer(int Number)
ChangeTime(int Hour, int Minute)
pControlPrintout(int Oper, string Name, int TaxRate)
```

### НДС, статус и данные устройства

```text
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
CancellationReason(out int no, StringBuilder message)
DeviceType(out int device, out int software)
isPrinterPharmacy(out int flag)
```

### Логотипы и дополнительные строки

```text
pWriteLogo(string fileName)
pFillLines(int Nr, string Linia, out int FreeLines)
pWriteFooterLines(string first, string second, string third)
fillAdditionalReceiptLinesSTX(string text, string addText,
                              int textAlignment, int generatorType,
                              int textStyle, int addTextStyle,
                              out int remainingLines)
```

### Счёт-фактура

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
```

### Нефискальная печать

```text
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
EraseLines()
```

### Аптечные/фармацевтические операции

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
setTextScreenSaver(string a, string b)
```

Native DLL содержит и множество дополнительных ordinals/экспортов, которые не были задекларированы в managed assembly. Для не задекларированных функций однозначная сигнатура на уровне C/PInvoke без исходников или документации не восстанавливается.

---

## 10. Системные импорты elzabdr.dll

### COM/serial

```text
CreateFileA
CloseHandle
ClearCommError
EscapeCommFunction
PurgeComm
ReadFile
WriteFile
FlushFileBuffers
GetCommState
SetCommState
GetCommTimeouts
SetCommTimeouts
GetCommModemStatus
SetCommMask
SetupComm
WaitForSingleObject
WaitForMultipleObjects
CreateEventA
SetEvent
ResetEvent
ReleaseSemaphore
CreateSemaphoreA
```

### Модули и память

```text
LoadLibraryA
FreeLibrary
GetProcAddress
GetModuleHandleA
VirtualProtect
VirtualQuery
GetPrivateProfileStringA
WritePrivateProfileStringA
GetTempPathA
CreateDirectoryA
GetFileAttributesA
TlsAlloc
TlsGetValue
TlsSetValue
```

Основной native runtime содержит C runtime модуля msvcrt, включая файловые операции, форматирование, malloc/free, локальное время, строковые операции и thread primitives.

---

## 11. Пример полного цикла XML печати

```xml
<command>
  <printer_id>warsztat24</printer_id>
  <receipt>
    <item>
      <name>Usługa serwisowa</name>
      <price>23.00</price>
      <tax_rate>A</tax_rate>
      <quantity>1</quantity>
      <is_correction>false</is_correction>
      <unit>usł.</unit>
    </item>
    <package>
      <number>1</number>
      <price>23.00</price>
      <return>false</return>
      <quantity>1</quantity>
    </package>
    <payment>
      <name>Karta</name>
      <value>23.00</value>
    </payment>
    <additional_line>
      <text>Dziękujemy</text>
    </additional_line>
    <purchaser_nip>1234567890</purchaser_nip>
  </receipt>
</command>
```

Последовательность обработки:

```text
1. TCP/XML получает документ.
2. XmlParser извлекает printer_id.
3. Printers находит имя в ConcurrentDictionary.
4. Параллельный executor получает printer connection.
5. ConnectionDefinition Disconnect/Connect.
6. XmlParser строит SalesDocument.
7. SalesDocument отправляет элементы в elzabdr.dll.
8. Открывается чек и печатаются позиции.
9. Печатается оплата.
10. Check/receipt завершается.
11. Соединение закрывается, если StayConnected=false.
12. Формируется XML <command><result>OK</result>...</command>.
13. Ответ отправляется исходному TCP-клиенту.
```

---

## 12. Безопасность и ограничения

- Программа работает с реальным фискальным устройством.
- XML API не содержит встроенного функционального контроля фискальной целостности.
- Корректность НДС, цен и суммы контролируется принтером и вызывающей программой.
- HTTP bridge привязан к localhost по умолчанию.
- При включённом wildcard CORS bridge разрешает все внешние origins и это нужно использовать осторожно.
- HTTP bridge не проверяет фискальную корректность суммы чека.
- Elzab Print Server не отправляет повторную ElzabSTX-команду при timeout или damaged response.
- Native DLL собрана под x86; managed exe ссылается на неё как на 32-битную native DLL.
- Необработанные ordinal exports без декларированной managed-сигнатуры не документированы как поддерживаемый публичный API.

---

## 13. Извлечённые ресурсные файлы

Ресурсы сохранены в каталоге `extracted_resources/`.

### Managed resources EXE

- `extracted_resources/exe_managed/ElzabRemotePrinter.ElzabRemotePrinter.resources`
- `extracted_resources/exe_managed/ElzabRemotePrinter.ElzabRemotePrinter.resx`
- `extracted_resources/exe_managed/ElzabRemotePrinter.Form2.resources`
- `extracted_resources/exe_managed/ElzabRemotePrinter.Properties.Resources.resources`
- `extracted_resources/exe_managed/notifyIcon1.ico`

Основной managed `.resources` содержит:

```text
notifyIcon1.Icon
```

Декодированный значок имеет 9 размеров, включая PNG-изображения в ICO-контейнере
до 256 × 256 пикселей.

Формирование managed resource-файлов выполнялось через `ikdasm`:

```bash
ikdasm ElzabRemotePrinter/ElzabRemotePrinter.exe
```

Их последующая конверсия в RESX выполнялась через `resgen`:

```bash
resgen ElzabRemotePrinter.ElzabRemotePrinter.resources \
  extracted_resources/exe_managed/ElzabRemotePrinter.ElzabRemotePrinter.resx
```

### Native PE resources EXE

- `extracted_resources/exe_native/VERSION_1_0.bin`
- `extracted_resources/exe_native/exe_version_info.bin`
- `extracted_resources/exe_native/MANIFEST_1_0.bin`
- `extracted_resources/exe_native/app.manifest`

Извлечённые данные содержат:

- Windows VS_VERSION_INFO
- Windows application manifest
- флаг запроса административных привилегий в manifest

### Native PE resources DLL

- `extracted_resources/dll_native/VERSION_1_1045.bin`
- `extracted_resources/dll_native/dll_version_info.bin`

DLL содержит Windows VS_VERSION_INFO с именем модуля `elzabdr.dll`.
