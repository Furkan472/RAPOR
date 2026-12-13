OpenCV ile Mavi ve Kırmızı Nesne Algılama

B) Proje Tasarımı

B.1 Genel Çalışma Mantığı
Program kameradan sürekli kare alır. Her kare HSV'ye çevrilir, mavi ve kırmızı için ayrı maskeler oluşturulur. Maskelerdeki konturlardan alanı 500 pikselden büyük olanlar nesne sayılır. Mavi nesnelerin etrafı çizilir ve merkezlerine nokta konur. Kırmızı varsa “Tehdit Algılandı”, kırmızı ve mavi yoksa “Nesne Bulunamadı” yazdırılır. Üç pencere gösterilir ve Q tuşuyla çıkılır.

B.2 Kodun Satır Satır Açıklaması

Kütüphaneler

import cv2

Görüntü işleme kütüphanesi OpenCV'yi programa dahil eder.

import numpy as np

Sayı dizileri için NumPy'ı np kısa adıyla dahil eder.

Nesne bulma fonksiyonu

def nesne_bul(maske):

Maske alan ve büyük nesneleri döndüren fonksiyonu tanımlar.

    konturlar, _ = cv2.findContours(maske, cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)
    
Beyaz bölgelerin konturlarını bulur. RETR_EXTERNAL yalnızca dış sınırları alır, CHAIN_APPROX_SIMPLE gereksiz noktaları atar. İkinci dönüş değeri (hiyerarşi) kullanılmadığı için _ ile geçilir.

    buyukler = []
Büyük konturları saklayacak boş listeyi oluşturur.

    for kontur in konturlar:
Bulunan her konturu sırayla inceler.

        if cv2.contourArea(kontur) > 500:
Alanı 500 pikselden büyük mü diye bakar; küçük parazitleri eler.
            buyukler.append(kontur)

Koşulu sağlayan konturu listeye ekler.

    return buyukler
    
Listeyi fonksiyonu çağıran yere döndürür.

Kamera ve döngü

kamera = cv2.VideoCapture(0)

Bilgisayarın ilk kamerasını açar.

onceki_mesaj = ""

Bir önceki karedeki mesajı saklar.

while True:

Kareleri sürekli işleyen döngüyü başlatır.

    ret, kare = kamera.read()
    
Kameradan bir kare okur; ret okumanın başarılı olup olmadığını belirtir.

    if not ret:
Kare alınamadıysa koşul sağlanır.

        break
Döngüden çıkar.

Renk maskeleri
    hsv = cv2.cvtColor(kare, cv2.COLOR_BGR2HSV)
    
Kareyi BGR renk uzayından HSV'ye çevirir.
    mask_blue = cv2.inRange(hsv, np.array([100, 150, 50]), np.array([130, 255, 255]))
    
Hue 100–130 aralığındaki mavi pikselleri beyaz yapar.
    kirmizi1 = cv2.inRange(hsv, np.array([0, 150, 70]), np.array([10, 255, 255]))
    
Kırmızının hue 0–10 aralığını seçer.
    kirmizi2 = cv2.inRange(hsv, np.array([170, 150, 70]), np.array([179, 255, 255]))
    
Kırmızının hue 170–179 aralığını seçer.
    mask_red = cv2.bitwise_or(kirmizi1, kirmizi2)
    
İki kırmızı maskeyi birleştirir.
    mavi_nesneler = nesne_bul(mask_blue)
    
Fonksiyonla mavi nesneleri bulur.
    kirmizi_nesneler = nesne_bul(mask_red)
    
Fonksiyonla kırmızı nesneleri bulur.

Kontur ve merkez noktası

    contour_blue = kare.copy()
Asıl kare bozulmasın diye kopyasını alır.

    for kontur in mavi_nesneler:
Her mavi nesne için aşağıdaki işlemleri ayrı ayrı yapar.

        cv2.drawContours(contour_blue, [kontur], -1, (0, 255, 0), 2)
Nesnenin etrafına 2 piksel kalınlığında yeşil kontur çizer.

        M = cv2.moments(kontur)
Şeklin momentlerini hesaplar.

        cx = int(M["m10"] / M["m00"])
Merkezin yatay (x) koordinatını bulur.

        cy = int(M["m01"] / M["m00"])
Merkezin dikey (y) koordinatını bulur.

        cv2.circle(contour_blue, (cx, cy), 7, (0, 255, 255), -1)
Merkeze yarıçapı 7 olan dolu sarı nokta çizer. Her karede yenilendiği için nokta nesneyi takip eder.

Uyarı mesajları
    if len(kirmizi_nesneler) > 0:
Önce kırmızı nesne var mı diye bakar; böylece kırmızı önceliklidir.

        mesaj = "Tehdit Algılandı"
Tehdit mesajını seçer.

    elif len(mavi_nesneler) == 0:
Kırmızı yoksa, mavinin de olmadığını kontrol eder.

        mesaj = "Nesne Bulunamadı"
Nesne yok mesajını seçer.

    else:
Yalnızca mavi nesne varsa çalışır.

        mesaj = ""
Mesaj boş bırakılır.

    if mesaj != "" and mesaj != onceki_mesaj:
Mesaj doluysa ve öncekinden farklıysa koşul sağlanır.

        print(mesaj)
Mesajı terminale yazar.

    onceki_mesaj = mesaj
Mesajı sonraki karede karşılaştırmak için saklar.
Pencereler ve çıkış

    cv2.imshow("mask_blue", mask_blue)
Mavi maskeyi gösterir.

    cv2.imshow("mask_red", mask_red)
Kırmızı maskeyi gösterir.

    cv2.imshow("contour_blue", contour_blue)
Kontur ve noktaların çizildiği görüntüyü gösterir.

    if cv2.waitKey(1) & 0xFF == ord("q"):
1 ms tuş bekler ve basılan tuşun q olup olmadığına bakar.

        break
Döngüyü sonlandırır.

kamera.release()
Kamerayı serbest bırakır.

cv2.destroyAllWindows()
Tüm pencereleri kapatır.

GitHub Repository
Repository linki:https://github.com/Furkan472/RENK-ALGILAMA-#




