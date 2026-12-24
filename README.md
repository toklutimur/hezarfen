<p align="center">
  <a href="https://youtu.be/bo_RyUxBbrM"><img src="gorseller/kapak.jpg" alt="Hezarfen gün batımında Galata Kulesi'nden Üsküdar'a doğru süzülüyor (temsilî)"></a>
</p>

<p align="center">
  <b>Galata'dan Üsküdar'a uçulur mu? Yapay zekâya kanadı tasarlattım, sonra kuleden bıraktırdım.</b><br>
  <i>Bu projede hiçbir Hezarfen zarar görmedi.</i>
</p>

<p align="center">
  <a href="https://youtu.be/bo_RyUxBbrM"><b>▶ Videoyu izle</b></a> ·
  <a href="Hezarfen_Flight_Challenge/raporlar/nihai_degerlendirme.md"><b>Raporu oku</b></a> ·
  <a href="proımpt.md"><b>Verdiğim komut</b></a> ·
  <a href="#english"><b>English</b></a>
</p>

## Kısa cevap: hayır 🪶

Evliya Çelebi'ye göre Hezarfen Ahmed Çelebi, Galata Kulesi'nden kanat takıp Üsküdar'a uçmuş. Ben de Fable 5.2'ye sordum: olabilir mi? Kaynakları araştırdı, kanadı çizdi, Blender'da modelledi, hesabını yaptı ve simüle etti.

![Üç kanat Galata Kulesi'nden 245, 372 ve 613 metre gidiyor, Üsküdar 3360 metre uzakta](gorseller/menzil.png)

Rivayetteki iniş yeri Doğancılar. Oraya varmak için her 1 metre alçalırken 65 metre ilerlemek gerekiyor, en yakın kıyı için bile 36. Bugünün en iyi yelken kanatları bile 17-20 metrede kalıyor. Yani karşı kıyıya en güvenilir yol hâlâ vapur. ⛴️

## Üç kanat

![v1, v2a ve v2b kanatları ile süzülme oranları](gorseller/kanatlar.png)

- **v1:** Dönemin malzemesiyle ilk deneme.
- **v2a:** Yine dönemin malzemesi, ama tasarım bilgisi bugünün: daha uzun kanat, yatay duran pilot.
- **v2b:** Modern bir yelken kanat. Hile sayılır, o da yetmedi.

![Üç kanadın Blender'da dönen 3B modelleri](gorseller/modeller.gif)

## Peki rivayet uydurma mı?

Bilmiyoruz. Olayın bilinen tek kaynağı Seyahatnâme, kanadın ölçüsünü yazan kimse de yok. Kuleden atlayıp birkaç yüz metre süzülmek fiziksel olarak mümkün. Boğaz'ı geçmek ise bu hesaba göre mümkün görünmüyor.

## Neler var?

| | |
|---|---|
| 📜 [Araştırma](Hezarfen_Flight_Challenge/arastirma) | Rivayet, kanıtlar, dönemin teknolojisi |
| 📐 [Hesaplar](Hezarfen_Flight_Challenge/hesaplamalar) | Python kodu ve fizik raporu |
| 🧊 [Blender modelleri](Hezarfen_Flight_Challenge/tasarim_v1) | v1 burada, v2a ve v2b [şurada](Hezarfen_Flight_Challenge/tasarim_v2) |
| 🎬 [Simülasyon videoları](Hezarfen_Flight_Challenge/renderlar/animasyon) | Üç uçuş ve karşılaştırması |
| 📋 [Raporlar](Hezarfen_Flight_Challenge/raporlar) | Hüküm, karşılaştırma, sınırlamalar |

Kendin çalıştırmak istersen adımlar [burada](Hezarfen_Flight_Challenge/README.md). Ham render kareleri çok yer kapladığı için repoda yok, birleştirilmiş videolar var.

> Basit bir süzülme modeli bu, CFD ya da rüzgâr tüneli değil. Kanat ölçüleri de varsayım. [Sınırlamaların tamamı](Hezarfen_Flight_Challenge/raporlar/sinirlamalar.md)

---

<a id="english"></a>

## English

**Could a man fly from Galata Tower to Üsküdar?** Legend says Hezarfen Ahmed Çelebi strapped on wings and crossed the Bosphorus. I asked Fable 5.2 to check: it researched the sources, drew the wings, modelled them in Blender, did the maths and simulated the flight.

**Short answer: no.** Reaching Doğancılar, the landing spot in the legend, takes 65 metres forward for every metre down, and even the nearest shore takes 36. The two wings in period materials manage 4.75 and 7.20 (the second one uses modern know-how), and a modern hang glider design 11.89. In still air the best of them covers 613 of the 3360 metres. The ferry remains undefeated. ⛴️

**Is the legend made up?** Nobody knows. There is a single known source, the travel book of Evliya Çelebi, and it gives no wing dimensions. Gliding a few hundred metres from the tower is physically possible. Crossing the strait does not look possible in this model.

[▶ Video (Turkish)](https://youtu.be/bo_RyUxBbrM) · [Calculations](Hezarfen_Flight_Challenge/hesaplamalar) · [3D models](Hezarfen_Flight_Challenge/tasarim_v2) · [Simulation videos](Hezarfen_Flight_Challenge/renderlar/animasyon) · [Reports (Turkish)](Hezarfen_Flight_Challenge/raporlar)

> This is a simple glide model, not CFD, and every wing dimension is an assumption.

---

<p align="center">
  <a href="https://www.youtube.com/@toklutimur"><b>Fırat Toklutimur</b> · YouTube</a>
</p>

<sub>Fable 5.2, Claude Code ve Blender MCP ile yapıldı. Kapaktaki karakter ile kapaktaki ve "Üç kanat" görselindeki kanat çizimleri ChatGPT ile üretilmiş temsilî görsellerdir, tarihsel tasvir değildir. Grafik ve modeller bu projenin çıktısıdır. Araştırmadaki görsellerin kaynakları ve lisansları: <a href="Hezarfen_Flight_Challenge/kaynaklar/gorsel_kaynaklari.md">görsel kaynakları</a> (<code>modern_temsili_rota.svg</code>: Jelican9, CC BY-SA 4.0). · The cover character and wing drawings are AI-generated illustrations, not historical depictions.</sub>
