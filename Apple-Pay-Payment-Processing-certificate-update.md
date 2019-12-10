Обновление Apple Pay Payment Processing сертификата

### 1. В панели apple developer (https://developer.apple.com/account/resources/certificates/list) создаем новый, отправляем его в p12 вместе с паролем ребятам из платежной системы. 
Подробное создание сертификата описано [здесь](https://github.com/tele2digital/tele2/wiki/Create-new-apple-certificate-(the-same-for-update-certificates))

![](https://66.media.tumblr.com/0e9fdc17a49b21f76b025a929976067d/50398ac1f0610fdc-bc/s1280x1920/48472bf285fbb2185c430c36186ce49f719d87c5.jpg)

### 2. платежная система конвертирует его определенным набором команд (разделяют сертификат и ключ). Затем, внутри команды ключ передается админам для установки

### 3. после установки в консоли apple developer активируем сертификат
![](https://66.media.tumblr.com/9bcb2c95f986d005c4b21ff95ecc760b/70f672a709599786-a4/s1280x1920/3176bd0a4bdf0a342cd313a353ff990daf96740b.jpg)