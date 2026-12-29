# Uluslararası Uzay İstasyonu (ISS) Konum Takibi ve Yörünge Analizi

**Kurum:** Necmettin Erbakan Üniversitesi — Havacılık ve Uzay Mühendisliği  
**Ders:** İleri Programlama (Python) — 2026-2027 Güz Dönem Projesi  
**Hazırlayan:** Fatma Yalçın (24030101008)

## Proje Amacı
Bu proje, Alçak Dünya Yörüngesi'nde (LEO) hareket eden Uluslararası Uzay İstasyonu'nun (ISS) 24 saatlik enlem, boylam, irtifa ve çizgisel hız verilerini açık kaynaklı `wheretheiss.at` REST API üzerinden toplayarak sayısal yörünge analizi yapar. Proje kapsamında:
- ISS'in Dünya üzerindeki **yer izi (ground track)** haritalandırılır,
- Ardışık ekvator geçişleri SciPy (`CubicSpline`, `brentq`) ile bulunarak **yörünge periyodu** teorik Kepler değeriyle (~92.5–93 dk) karşılaştırılır,
- Dünya'nın dönüşüne bağlı **~23° batıya boylam kayması** görselleştirilir,
- **İrtifa–hız ters korelasyonu** doğrusal regresyon ile analiz edilir,
- **Konya yer istasyonu** için kapsama ve iletişim pencereleri modellenir.

## Depo İçeriği
- `ISS_Konum_Takibi.ipynb`: Uçtan uca çalışan Google Colab proje defteri (`ISSYorunge` sınıfı, kırılmaz CSV okuyucu, Pandas/NumPy/SciPy analizleri ve grafikler)
- `iss_yolculuk.csv`: API'den 1 dakikalık aralıklarla toplanmış 24 saatlik ISS telemetri veri seti
- `grafik1_yer_izi.png`: 24 saatlik ISS yer izi ve ardışık turlarda boylam kayması
- `grafik2_irtifa_hiz.png`: Çift Y eksenli irtifa ve yörünge hızı zaman serisi
- `grafik3_analiz_ozeti.png`: İrtifa–hız regresyonu ve tur bazlı periyot doğrulama grafiği

## Çalıştırma Talimatı
### Google Colab Üzerinde (Önerilen)
1. `ISS_Konum_Takibi.ipynb` dosyasını [Google Colab](https://colab.research.google.com/) ortamında açın.
2. Hazır veri setiyle hızlıca çalıştırmak için `iss_yolculuk.csv` dosyasını Colab **Dosyalar** paneline yükleyin ve **Çalışma Zamanı → Tümünü Çalıştır (Runtime → Run all)** seçeneğine tıklayın.
3. API'den güncel 24 saatlik yeni veri çekmek isterseniz 2. hücrede `YENIDEN_CEK = True` olarak değiştirip çalıştırın.

### Yerel Bilgisayarda
```bash
pip install requests numpy pandas matplotlib scipy jupyter
jupyter notebook ISS_Konum_Takibi.ipynb
