#Python'da Veri Tiplerini araştırınız, her bir veri tipi için kendi cümlelerinizle açıklamalar yazınız.

#int : Tam sayıları ifade etmek için int komutunu kullanırız.
#float: Ondalıklı sayıları ifade etmek için kullanırız.
#bool:Boolen veri tipidir.
#dict: Mapping(Haritalama) veri tipidir.
#list:Listeleme veri tipidir.
#tuple:Listeleme veri tipidir.

#Kodlama.io sitesinde şart blokları kullanıldığını düşündüğünüz kısımları örneklendiriniz ve Python dilinde bu örnekleri koda dökünüz.
Kodlama.io sitesinde giriş yap, kayıt ol butonları birer şart komutudur.

        ad = {'Handan':'Al'}
        def kayit(gelen_ad,gelen_soyad):
	ad[gelen_ad] = gelen_soyad
	print((""""Adınız {} Soyadınız {} olarak kayıt oldunuz.

		""").format(gelen_ad,gelen_soyad))

	sorunuz = input("Giriş yapmak istermisiniz? y/n >>>")
	if sorunuz=='y':
		giris_kontrol(gelen_ad,gelen_soyad)
	else:
		exit()

