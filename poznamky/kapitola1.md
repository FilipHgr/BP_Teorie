https://hpbn.co/brief-history-of-http/

Vznik HTTP

základem na kterém stoji většina moderní webové komunikace je protokol HTTP. Ten vzniknul v roce 1991 a jeho autorem je Tim Bernes-Lee. Cíl autora byl vytvořit protokol který bude velice jednoduchý na používání a snadno rozšiřitelný pro tehdy teprve vznikající myšlenky: World Wide Web. Základní cíle návrhu byly: možnost přenosu souborů, schopnost vyžádat si prohledání indexu v hypertextovém archivu, vyjednávání o formátu a možnost odkázat klienta na jiný server. Formálně tehdy vznikl HTTP 0.9.

$> telnet google.com 80

Connected to 74.125.xxx.xxx

GET /about/

(hypertext response)
(connection closed)

Požadavek klienta je řetězec znaků ASCII. 
Požadavek klienta je ukončen znakem pro návrat na začátek řádku (CRLF). 
Odpověď serveru je proud znaků ASCII. 
Odpověď serveru je v jazyce HTML (Hypertext Markup Language). 
Po dokončení přenosu dokumentu je spojení ukončeno.

HTTP 1.0

 V 90. letech dvacátého století, začal největší boom internetu a původní návrh HTTP přestal být dostačující, během několika dalších let, začali vývojáří experimentovat s dalšími navrhy HTTP a ty nejužitečnější byly publikovány v roce 1996 jako RFC 1945. Jak je obecně známo RFC není považováno za povinný standart, ale spíš něco jako formalní doporučení.

 $> telnet website.org 80

Connected to xxx.xxx.xxx.xxx

GET /rfc/rfc1945.txt HTTP/1.0 
User-Agent: CERN-LineMode/2.15 libwww/2.17b3
Accept: */*

HTTP/1.0 200 OK 
Content-Type: text/plain
Content-Length: 137582
Expires: Thu, 01 Dec 1997 16:00:00 GMT
Last-Modified: Wed, 1 May 1996 12:45:26 GMT
Server: Apache 0.84

(plain-text response)
(connection closed)

Požadavek může sestávat z několika hlavičkových polí oddělených znaky pro nový řádek.
Objekt odpovědi začíná stavovým řádkem odpovědi.
Objekt odpovědi obsahuje vlastní sadu hlavičkových polí oddělených znaky pro nový řádek.
Objekt odpovědi není omezen pouze na hypertext.
Spojení mezi serverem a klientem se po každém požadavku ukončuje.

