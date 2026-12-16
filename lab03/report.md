# CNC302 — Лаборатори 3

## MQTT 5.0, QoS, UNS ба Sparkplug

Баг: pi-team04
Огноо: 2026.12.02

## Багийн гишүүд

| Гишүүн | Хувь нэмэр |
|---|---:|
| Номинсондор | 25% |
| Цэндмаа | 25% |
| Пүрэвсамбуу | 25% |
| Цэлмэг | 25% |

## Үндсэн үр дүн

- MQTT 5.0-ийн зургаан боломжийг туршсан.
- QoS 0, 1, 2 түвшнийг гурван замаар хэмжсэн.
- Үндсэн QoS туршилтад мессежийн алдагдал 0%.
- Topic Alias ашиглахад өгөгдлийн хэмжээ 80.1% буурсан.
- Payload 200-оос 2000 байт болоход p99 саатал 6.64% өссөн.
- UNS шалгалтаар зориудаар үүсгэсэн 3 зөрчлийг илрүүлсэн.
- Sparkplug kill -9: NDEATH 0.019 секунд.
- Sparkplug kill -STOP: NDEATH 45.129 секунд.

## Дэлгэрэнгүй тайлан

Хүснэгт 3.1–3.9, хяналтын 7 асуултын хариулт,
тооцоолол болон дүгнэлт:

[Бүрэн PDF тайлан](report.pdf)

## Туршилтын нотолгоо

- [UNS схем](uns-schema.md)
- [QoS loopback](out/qos-loopback.csv)
- [QoS LAN](out/qos-lan.csv)
- [QoS bridge](out/qos-bridge.csv)
- [QoS burst](out/qos-burst.csv)
- [QoS 2000 байт](out/qos-2000b.csv)
- [QoS shared](out/qos-shared3.csv)
- [UNS JSON](out/uns-before.json)
- [UNS зөрчил](out/uns-violations.txt)
- [Sparkplug гаралт](out/sparkplug-monitor.txt)
- [Sparkplug kill9](out/sparkplug-kill9-monitor.txt)
- [Sparkplug STOP](out/sparkplug-stop-retest-monitor.txt)
- [Бүх туршилтын файл](out/)

## Дүгнэлт

MQTT 5.0, QoS, UNS болон Sparkplug-ийн үндсэн
туршилтуудыг гүйцэтгэж, хэмжилтийн үр дүнг
40 нотолгооны файлд хадгалсан.
