About CODE128
----
CODE128 is one of the more versatile barcodes. It has support for all 128 ASCII characters but does also encode numbers efficiently. It has three modes (A/B/C) but can switch between them at any time. CODE128 is the default barcode that useBarcode will choose if nothing else is specified. 

Supported modes
----
##### Auto (recommended)
````javascript
useBarcode("#barcode", "Example1234"); //CODE128 (auto) is the default mode
useBarcode("#barcode", "Example1234", {format: "CODE128"}); //But you can still specify it
````
##### Forced modes
If the barcode scanner only support one type of CODE128 you can force that mode.
````javascript
useBarcode("#barcode", "EXAMPLE\n1234", {format: "CODE128A"});
useBarcode("#barcode", "Example1234", {format: "CODE128B"});
useBarcode("#barcode", "12345678", {format: "CODE128C"});
````

`ean128` option for CODE128
----
Enable encoding CODE128 as GS1-128/EAN-128.
````javascript
useBarcode("#barcode", "12345678", {
  format: "CODE128C",
  ean128: true
});
````

Non printable characters
----
CODE128 supports all 128 ASCII characters. You can input them in a few ways.

Here comes examples where characters **_Newline_**, **_Horizontal tab_** and **_Carriage return_**
````javascript
useBarcode("#barcode", "\n\t\r");
useBarcode("#barcode", "\x0A\x09\x0D");
useBarcode("#barcode", String.fromCharCode(10, 9, 13));
````
For information about all ASCII character, see [ASCIItable.com](http://www.asciitable.com).