# OpenCV ile Su Altında HSV Renk Tespiti

## Nerede karşılaştım?
2026 yazında TEKNOFEST İnsansız Su Altı Sistemleri Yarışması'nda finalist olduk ve takımda görüntü işleme kısmıyla ben ilgilendim. Görevde aracın ortası kırmızı, kenarları siyah olan bir şeridi takip etmesi, turuncu dubanın etrafından dönmesi, dört sarı dubanın ortasından geçmesi ve su altındaki bir ipucunu bulması gerekiyordu. Bunların hepsini kameradan gelen görüntüde renge göre ayırt etmemiz gerektiği için HSV renk uzayı ve filtreleme yöntemleriyle uğraşmak zorunda kaldım. Kodları önce Gazebo simülasyonunda deneyip ayarladık.

## Ne öğrendim?
OpenCV görüntüyü BGR olarak okuyor. BGR'de bir rengin değerleri ışık değiştikçe hep birlikte değiştiği için tek bir eşikle rengi yakalamak zor oluyor. HSV'de ise renk tonu (H), doygunluk (S) ve parlaklık (V) ayrı tutulduğu için ışık değişse bile ton değeri pek değişmiyor ve eşik vermek çok daha kolay oluyor. Kırmızının H değeri 0'ın ve 180'in yakınında olduğu için şeritte iki ayrı aralıkla (0-10 ve 170-180) maske alıp bunları birleştirmek gerektiğini de burada öğrendim.

Eşik değerlerini dubanın renginden hesaplayınca işe yaramadığını gördüm, çünkü ışıklandırma yüzünden renk kamerada daha koyu ve farklı bir tonda görünüyordu. Bu yüzden değerleri kameradan gelen görüntü üzerinde ölçerek ayarladım. Su altında kontrast da düşük olduğu için gerektiğinde kontrast ve renk ayarı yaptım.

Bir diğer sorun deniz karı denen küçük parçacıklardı. Bunlar maskede küçük noktalar olarak çıkıp gürültü oluşturuyordu. Maskeye önce erode sonra dilate uygulayarak bu noktaları sildim. Ardından konturları bulup alanı küçük olanları eledim. Dubayı şeritten ve başka lekelerden ayırmak için de dairesellik (4·π·alan / çevre²) kontrolü ekledim. Bu değer daireye yaklaştıkça 1'e yaklaşıyor, biz 0.55'in altını duba saymadık.

## Örnek
```
import cv2
import numpy as np

TURUNCU_ALT = np.array([4, 35, 30])
TURUNCU_UST = np.array([22, 255, 255])

def lekeleri_bul(maske, min_alan, min_dairesel):
    konturlar, _ = cv2.findContours(maske, cv2.RETR_EXTERNAL, cv2.CHAIN_APPROX_SIMPLE)
    sonuc = []
    for c in konturlar:
        alan = cv2.contourArea(c)
        if alan < min_alan:
            continue
        cevre = cv2.arcLength(c, True)
        if cevre == 0:
            continue
        dairesellik = 4 * np.pi * alan / (cevre * cevre)
        if dairesellik < min_dairesel:
            continue
        (x, y), _ = cv2.minEnclosingCircle(c)
        sonuc.append((alan, int(x), int(y)))
    return sonuc

kare = cv2.imread("kamera_karesi.jpg")
hsv = cv2.cvtColor(kare, cv2.COLOR_BGR2HSV)

# Turuncu duba icin maske, sonra kucuk noktalari temizleme
maske = cv2.inRange(hsv, TURUNCU_ALT, TURUNCU_UST)
maske = cv2.erode(maske, None, iterations=2)
maske = cv2.dilate(maske, None, iterations=2)

lekeler = lekeleri_bul(maske, 150, 0.55)
if lekeler:
    alan, x, y = max(lekeler, key=lambda l: l[0])
    sapma = x - kare.shape[1] // 2
    print("Duba bulundu, alan:", alan, "merkezden sapma:", sapma)
```
Burada sapma pozitifse duba görüntünün sağında, negatifse solunda kalıyor. Araç bu değere göre dönerek dubayı ortada tutuyor.

## Kaynak
[OpenCV Dokümantasyonu: Changing Colorspaces](https://docs.opencv.org/4.x/df/d9d/tutorial_py_colorspaces.html)
