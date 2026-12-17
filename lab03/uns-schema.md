# Баг 04 — Unified Namespace схем

## 1. UNS шатлал

`cnc302/<site>/<area>/<line>/<device>/<channel>`

| Түвшин | Утга | Тайлбар |
|---|---|---|
| Prefix | cnc302 | Хичээлийн угтвар |
| Site | shutis | Шинжлэх ухаан, технологийн их сургууль |
| Area | mhts | Мэдээлэл, холбооны технологийн сургууль |
| Line | lab, line01, line02, line03 | Лаборатори болон төхөөрөмжийн бүлэг |
| Device | pi3b-team04, dev0000 гэх мэт | Төхөөрөмжийн дахин давтагдашгүй нэр (тухайн line дотор) |
| Channel | telemetry, health, status гэх мэт | Мэдээллийн төрөл |

## 2. Хүснэгт 3.7 — Багийн UNS схем

| Суваг | Чиглэл | QoS | Retained | Гүүр | Жишээ сэдэв |
|---|---|---|---|---|---|
| telemetry | Ирмэг → үүл | 1 | Үгүй | out | cnc302/shutis/mhts/lab/pi3b-team04/telemetry |
| health | Ирмэг → үүл | 1 | Үгүй | out | cnc302/shutis/mhts/lab/pi3b-team04/health |
| status | Ирмэг → үүл | 1 | Тийм | out | cnc302/shutis/mhts/lab/pi3b-team04/status |
| anomaly | Ирмэг → үүл | 1 | Үгүй | out | cnc302/shutis/mhts/lab/pi3b-team04/anomaly |
| bridge/state | Ирмэг → үүл | 1 | Тийм | out | cnc302/shutis/mhts/lab/pi3b-team04/bridge/state |
| cmd | Үүл → ирмэг | 1 | Үгүй | in | cnc302/shutis/mhts/lab/pi3b-team04/cmd |
| config | Үүл → ирмэг | 1 | Тийм | in | cnc302/shutis/mhts/lab/pi3b-team04/config |
| ota/* | Хоёр тал | 1 | Үгүй | out/in | cnc302/shutis/mhts/lab/pi3b-team04/ota/status |

## 3. Сэдвийн жишээнүүд

1. `cnc302/shutis/mhts/lab/pi3b-team04/telemetry`
2. `cnc302/shutis/mhts/lab/pi3b-team04/health`
3. `cnc302/shutis/mhts/lab/pi3b-team04/status`
4. `cnc302/shutis/mhts/lab/pi3b-team04/anomaly`
5. `cnc302/shutis/mhts/lab/pi3b-team04/bridge/state`
6. `cnc302/shutis/mhts/lab/pi3b-team04/cmd`
7. `cnc302/shutis/mhts/lab/pi3b-team04/config`
8. `cnc302/shutis/mhts/lab/pi3b-team04/ota/status`
9. `cnc302/shutis/mhts/line01/dev0000/telemetry`
10. `cnc302/shutis/mhts/line01/dev0000/status`
11. `cnc302/shutis/mhts/line02/dev0001/telemetry`
12. `cnc302/shutis/mhts/line03/dev0002/telemetry`
13. `cnc302/shutis/mhts/lab/pi3b-team04/event`

## 4. Retained тохиргоо

Status сувгийг retained болон LWT-тэй ашигласнаар төхөөрөмжийн хамгийн сүүлийн online/offline төлөвийг шинэ захиалагч шууд хүлээн авах боломжтой.

Bridge/state сувгийг retained болгосноор гүүрний сүүлийн төлөвийг хадгална. Config сувгийг retained болгосноор төхөөрөмж дахин холбогдох үед хамгийн сүүлийн тохиргоог хүлээн авна.

Telemetry, health, anomaly, cmd болон ota/status сувгуудад хуучирсан мэдээлэл дахин дамжихаас сэргийлж retained ашиглахгүй байхаар төлөвлөсөн.

## 5. Тушаал болон хариу

Үүлний давхаргаас cmd сувгаар төхөөрөмжид тушаал илгээнэ. Төхөөрөмж тушаалын гүйцэтгэлийн үр дүнг event сувгаар буцаана. Хүсэлт болон хариуг Correlation Data эсвэл хүсэлтийн ID ашиглан холбоно.

Гүүрний одоогийн дүрэм:

topic cnc302/shutis/# out 1
topic cnc302/shutis/mhts/lab/+/cmd in 1
topic cnc302/shutis/mhts/lab/+/config in 1
topic cnc302/shutis/mhts/lab/+/ota/# in 1

Эдгээр дүрэм нь lab хэсгийн төхөөрөмжид тушаал, тохиргоо болон OTA мэдээлэл дамжуулах боломжтой.

6. QoS сонголтын үндэслэл

Bridge замд QoS 1 ашиглахад p50 = 26.505 мс, p99 = 84.417 мс, мессежийн алдагдал 0%, давхардал 0 гарсан.

QoS 2 ашиглахад p99 = 123.403 мс буюу QoS 1-ээс 1.46 дахин их сааталтай байсан. Иймээс үндсэн өгөгдлийн сувгуудад QoS 1 ашиглахаар сонгосон. Тушаал болон дохиоллын давхардлыг программын түвшинд ID ашиглан хянана.

7. Нэршлийн шалгалт

UNS модыг 30 секунд ажиглахад 216 өвөрмөц сэдэв, 463 мессеж бүртгэгдсэн бөгөөд бүх сэдэв схемд нийцсэн.

Зориудаар гурван буруу нэршилтэй сэдэв илгээхэд шалгагч 219 сэдвээс гурван зөрчлийг бүрэн илрүүлсэн.

Strict горимд зөв нэршилтэй үед гарах код 0, зөрчилтэй үед гарах код 1 гарсан.

Bench сувгийг үндсэн UNS схемд нэмэхгүй. Энэ нь зөвхөн лабораторийн хэмжилтэд ашиглагддаг тул CI-ийн үндсэн нэршлийн шалгалтаас тусгаарлана.

8. Цаашдын өргөтгөл

Шинэ site, area, line болон device нэмэхэд одоогийн зургаан түвшний нэршлийн бүтэц өөрчлөгдөхгүй. Шинэ байршлыг тусдаа site нэрээр тодорхойлох боломжтой.

Ингэснээр олон жилийн дараа шинэ төхөөрөмж, лаборатори болон талбай нэмэгдсэн ч UNS схемийг хадгалан өргөтгөх боломжтой. Харин шинэ site болон line-д зориулсан гүүрний чиглүүлэлтийн дүрмийг шаардлагатай үед нэмж тохируулна.
