Аддон осуществляет подготовку данных для отрисовки QR кода отдельным [макросом](https://github.com/kuvbur/gdl_macro/blob/master/gdl/macro_qrcode.gsm). Вызов данного макроса можно добавить в 2д или 3д скрипты своих библиотечных элементов, либо воспользоваться готовыми объектом и выносной надписью [из этой библиотеки](https://github.com/kuvbur/gdl_bibl/tree/master/kuvbur_QRCode).

Для перевода значения свойства в QR код необходимо создать свойство с типом данных Строка, в описании указать `Sync_from{QRCode:Property:ИМЯ_СВОЙСТВА}`.

При использовании выносной надписи указать это свойство в качестве источника данных.
![Пример](https://github.com/kuvbur/AddOn_SomeStuff/blob/master/wiki/qr_vin.PNG)

Для передачи данных в объект необходимо создать IFC свойство с именем QRCode и типом ifcText и задать ему в качестве правила свойство, куда аддон вывел подготовленную строку. 
![Пример](https://github.com/kuvbur/AddOn_SomeStuff/blob/master/wiki/qr_ifc.PNG)


Код для вставки в объект (пример, выводит QR код в интерактивный каталог в случае, если в ПМВ включен показ маркеров окон и дверей):

> show=0 : n = REQUEST ("window_show_dim", "", show)
>
> if show and GLOB_PREVIEW_MODE=2 then
>
> 	CALL "macro_qrcode" parameters all
>
> 	end
>
> endif


