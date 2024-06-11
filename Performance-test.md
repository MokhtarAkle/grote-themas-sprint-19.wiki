# Lighthouse resultaat

![image](https://github.com/MokhtarAkle/grote-themas-sprint-19/assets/45001009/567fa60c-1078-4870-b1a8-65a05c269c2d)
![image](https://github.com/MokhtarAkle/grote-themas-sprint-19/assets/45001009/5eb6e322-7db8-457e-a784-6604ef41ed8f)

# Webpagetest

## Settings
![image](https://github.com/MokhtarAkle/grote-themas-sprint-19/assets/45001009/d102a834-cfde-402a-bd8f-c130ac3214cb)

## Resultaat
![image](https://github.com/MokhtarAkle/grote-themas-sprint-19/assets/45001009/ec13633b-4c98-4326-b7c9-21dfab824000)
![image](https://github.com/MokhtarAkle/grote-themas-sprint-19/assets/45001009/192606c3-e0bf-48fd-bd5a-b2af9a42ff73)
![image](https://github.com/MokhtarAkle/grote-themas-sprint-19/assets/45001009/36a82f56-cb98-41cf-b4e5-393313734efa)

# Netwerk  
![image](https://github.com/MokhtarAkle/grote-themas-sprint-19/assets/45001009/a78b0d1b-4cc9-4d75-a120-30b18ee1726e)
![image](https://github.com/MokhtarAkle/grote-themas-sprint-19/assets/45001009/9b011ea8-3951-4ba1-a6d2-38e5442c8d89)
![image](https://github.com/MokhtarAkle/grote-themas-sprint-19/assets/45001009/776daf48-38ef-4e62-950e-0bf251c212db)

# Verbeteringen

## Lighthouse   
![image](https://github.com/MokhtarAkle/grote-themas-sprint-19/assets/45001009/e601403c-642f-48e5-a5e3-6fccada589f0)
![image](https://github.com/MokhtarAkle/grote-themas-sprint-19/assets/45001009/f5424591-371b-4c38-bae1-1e387793eeda)

## Webpagetest  
![image](https://github.com/MokhtarAkle/grote-themas-sprint-19/assets/45001009/03f11d3f-a05a-4add-b731-a76147f7f4d5)
![image](https://github.com/MokhtarAkle/grote-themas-sprint-19/assets/45001009/025cc75a-9468-4a40-abc8-2e9bb828cdcf)

## Netwerk  
![image](https://github.com/MokhtarAkle/grote-themas-sprint-19/assets/45001009/acc5e32d-8282-4dac-b96b-e8798b013985)

## Conclusie verbeteringen

Na de vele verbeteringen aan de website is de performance enorm gestegen met een enorme 3 seconde sneller op de speed index. De page weight is ook enorm verlaagd van een initiele 9737kb! naar 1.158kb met geen blocking time en bijna geen layout shifts. Er zijn uiteraard nog wel verbeterpunten met name rond de LCP. Vanwege lazy loading zijn de rest van de images geen probleem meer voor performance maar elementen die zich meteen in het scherm bevinden kunnen hier geen gebruik van maken.

# Conclusie

Het grootste probleem qua performance is duidelijk de images die gebruikt worden. Deze images worden direct uit de assets geladen ipv de CMS en zorgen voor veel vertraging en data. Verder worden deze images niet geserveerd in geoptimaliseerde formaten zoals webp en avif en wordt er geen gebruik gemaakt van lazy loading. Ook hebben de foto's geen expliciete groottes gespecificeerd waardoor er veel extra data wordt gebruikt.
