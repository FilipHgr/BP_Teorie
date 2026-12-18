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

 V 90. letech dvacátého století, začal největší boom internetu a původní návrh HTTP přestal být dostačující, během několika dalších let, začali vývojáří experimentovat s dalšími navrhy HTTP a ty nejužitečnější byly publikovány v roce 1996 jako RFC 1945. Jak je obecně známo RFC není považováno za povinný standart, ale spíš něco jako formalní doporučení. Drtivá většina dnešních webu je stále HTTP 1.0 kompatibilní, ale za cenu rapidního snižení výkonu jelikož každý požadavek vyžaduje navázání nového TCP spojení.

 $> telnet website.org 80

Connected to xxx.xxx.xxx.xxx


Požadavek může sestávat z několika hlavičkových polí oddělených znaky pro nový řádek.
Objekt odpovědi začíná stavovým řádkem odpovědi.
Objekt odpovědi obsahuje vlastní sadu hlavičkových polí oddělených znaky pro nový řádek.
Objekt odpovědi není omezen pouze na hypertext.
Spojení mezi serverem a klientem se po každém požadavku ukončuje.

HTTP 1.1

V následujícíh letech práce na vývojí protokolu neustále pokračovala, jelikož HTTP 1.0 měl pořád spoustu limitací, byla zde snaha o ustanoveni protokolu HTTP 1 jako jakožto oficiálního internetového standardu IETF. První oficiální verze HTTP 1.1 vznikla 6 měsíců po vydání HTTP 1.2 RFC 2068. O dva a pul roku později po ruznych vylepšeních a upravach znikl RFC 2616. HTTP 1.1 řešil hodně nejasností oproti předchozím verzím a hlavně se zaměřil na zlepšení výkonosti protokolu. Bylo představene takzvané keep alive connection, ktere bylo schopne během jednoho TCP spojení obstarad několik dotazů současně a přijmou třeba html stranku a obrazek, tím došlo k rapidnímu zvýšení rychlosti. K následnému ukončení spojení po vyřízení všechn požadavků zašle token v hlavičce a spojení se ukončí. RFC 2616 tedy stojí za masovým rozšiřením internetua možností ruznych zařizení spolu komunikovat.

HTTP 2.0
Díky masovému rozšiření HTTP 1.1 došlo k jeho použivání teméř ve všechn oblastech internetu a komunikace. Což pod tíhou jeho uspěchu přinaší i nové výzvy. S roustoucím technologickým pokrokem rostou nároky i na rychlost přenášených dat, realtime aplikace (video). Těchto požadavku nemuže být dosaženo s HTTP 1.1 bez potřebných změn a vylepšení. V roce 2012 vznikla nová iniciativa pro vývoj HTTP2. Hlavním zaměřením vývojářu byla přenosový výkon, umožňující jak nižší latenci, tak vyšší propustnost sémantika protokolu na vyšší úrovni zůstává zcela nedotčena. Koncový uživatel by si měl všimnout zlepšení výkonu bez potřeby něco přepisovat

