### 1.1. Отправляемся в макбук и открываем приложение Keychain Access. Где выбираем пункт 
![](https://66.media.tumblr.com/0cda94b0fca7860ef79752bfa02ea44d/de5db4318cf40cb8-e9/s1280x1920/23dcfe91576493c40b601463251d46f5475e0ffa.jpg)

### 1.2. В следующем окне программы Keychain Access выбираем пункт "Сохранить на диск.
![](https://66.media.tumblr.com/20d8d805c8c70ead758fcda82308983e/0401ffa35fc4a738-c6/s1280x1920/32f7b8e0b6ea04976f2a9970c0084b8ecbe99f23.jpg)

### 1.3. Если делаем сертификат для Apple pay, дополнительно ставим галку "выбрать специфический ключ. Жмем "далее".
![](https://66.media.tumblr.com/079bffb3dd2af15775bb49c7b37d0680/c4c545e14451ea79-35/s1280x1920/7a5068dd32b39cf368324d0d2e099668147ea5aa.jpg)

### 1.4. Что именно нужно выбрать в следующем окне смотрим тут: https://help.apple.com/developer-account/#/devbfa00fef7 
Сейчас это `ECC and 256-bit key pair`
![](https://66.media.tumblr.com/02169acdd6bbc55314031595e5e66ed5/6470e174ce46407d-20/s1280x1920/240342dfa094c297c73c176361fbdd1f0a0b2516.jpg)

### 1.5. Жмем "далее" и файл сохраняется на диске компьютера в указанную вами папку


### 2.1. В https://developer.apple.com/account/resources/certificates/list жмем на "плюс" 
![](https://66.media.tumblr.com/1069032562663b2f9af0b561b2b37013/9fc004872a853e57-74/s1280x1920/3974f0999c1a19d6b0cecbf09ea528e3f268fcb9.jpg)

### 2.2. и выбираем нужный тип сертификата
![](https://66.media.tumblr.com/2799ba65235784c317409b70c1a47fde/1d3506e58a176e68-d1/s1280x1920/e85e726f19df87f286670c70f1be3decb231bf08.jpg)


### 2.3. на следующей странице выбираем нужное Ap ID (или Merchant ID, в зависимости от сертификата).
![](https://66.media.tumblr.com/b80d9b263eece4def6bcb64728d360d1/464447f8bb8fc827-4f/s1280x1920/d680a2575b26759618d85f26905b6fb0ce640034.jpg)

### 2.4. Жмем "далее" и попадаем на эту страницу
![](https://66.media.tumblr.com/0632fbc9a1154eaaeeead820c9da5285/3e415f60afcf92e8-19/s1280x1920/cbf66f515c3e516dfd2501b9cda60495f79fc81e.jpg)

### 2.5. Загружаем файл, полученый в п.1.5.  и нажимаем "далее"
![](https://66.media.tumblr.com/babd5c80f0829dcfdcdd6f8c2e74c49a/fc544e1010941a9d-d1/s1280x1920/88096ee412c4defdc9a96b63e8547f535540eb4a.jpg)

### 2.6. Должны увидеть такую страницу
![](https://66.media.tumblr.com/8cbf1c0765f59bdd15a6e68e4441a760/51075892db18175f-cd/s1280x1920/b52074c73411d7ca14202109fb08dec2a8e2a736.jpg)

### 2.7. Скачиваем сертификат по соответствующей кнопке. Находим его в папке на компьютере и дважды кликнем по нему.
![](https://66.media.tumblr.com/ca7655b74dc79af77be123295d0dbc84/2b5871ec662608a7-5a/s1280x1920/a6c349d40bff270d3c64f37ecaa00f2b0bc20252.jpg)

2.8. Сертификат добавится в Keychain Access. Ищем его там.
![](https://66.media.tumblr.com/bcfc381c2233c8de8a7e614e4b4cfe98/c13dd44cd4cb72b6-a9/s1280x1920/4b4caa7f7ba5a19e6498066c8c795067f5f3cac6.jpg)

2.9. Раскрываем спойлер, выделяем и сертификат и ключ. В контекстном меню выбираем "экспорт двух предметов".
![](https://66.media.tumblr.com/7f46084b7db788153769e977afea8ff2/e0c8a507b9c7016e-82/s1280x1920/58be729d7bd62a6bc221dcc0514013924e057130.jpg)

2.10. Выбираем формат файла p12, (если по умолчанию выбран другой формат). Назначаем имя файлу, жмем "Сохранить".
![](https://66.media.tumblr.com/f3904ad183e8711932320a38412d45e1/5a598d3a297280aa-40/s1280x1920/d3e72fb23da2c4b102f83d4921d9f0871c6e35d4.jpg)

2.11. В следующем окне задаем пароль для файла. Пароль записываем.
![](https://66.media.tumblr.com/f3904ad183e8711932320a38412d45e1/5a598d3a297280aa-40/s1280x1920/d3e72fb23da2c4b102f83d4921d9f0871c6e35d4.jpg)

2.12. Полученный .p12 файл и есть сертификат, который необходимо передать разработчикам вместе с паролем
![](https://66.media.tumblr.com/dc310c0148f0148f42e75f90ba303954/8e411b58ccd449f4-40/s1280x1920/30285e8275668b5e61cc2f9a3f7064413e5a9860.jpg)