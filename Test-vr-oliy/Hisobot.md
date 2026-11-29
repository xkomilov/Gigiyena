# Hisobot — Gigiyena (oliy toifali shifokor) mavzulari uchun testlar

**Manba:** `Mavzu-Gig-vr-oliy.zip` (001–179 mavzu, `NNN.docx`)
**Natija papkasi:** `Test-vr-oliy/xlsx/` (179 ta `NNN.xlsx`)
**Savollar fayllari (JSON):** `Test-vr-oliy/_build/questions/`
**Shablon:** `shablon.xlsx` — `Question | A | B | C | D | Correct | Comment` (4 javob: 1 to'g'ri, 3 xato)
**Rol:** Test tuzuvchi, Gigiyena bo'yicha oliygoh o'qituvchisi

## Natija
- Mavzular: 179 / 179 (har biri uchun alohida `.xlsx`).
- Savollar: 1798 ta (har mavzuda 10–11 ta).
- QA (`build_tests.js`, qat'iy rejim): xato 0.
- To'g'ri javob harflari: A 454, B 447, C 445, D 452 (bir tekis).
- Ogohlantirish: to'g'ri javob eng uzun xato javobdan >10% uzun — 218 ta (12,1%), bu xato emas.
- Tekshiruv: `.xlsx` fayllari jszip bilan qayta o'qildi, har faylda 10–11 savol, jami 1798.

## Qoidalar
- Savol, to'g'ri javob va xato javoblar faqat mavzu matnidagi tushunchalardan tuzilgan.
- Izoh (Comment) — faqat mavzu matnidan aniq iqtibos.
- Raqamli javoblar yo'ldosh so'zlar bilan berilgan (masalan, «Kamida 25 m»).
- Kitob, qo'llanma yoki manba nomi savol va javoblarda aytilmagan.

## Eslatma
- Normativ hujjat raqamlari, me'yorlar va sanalar mavzu matnidagi ko'rinishda olingan; ularning amaldagi tahriri tekshirilmagan (manba hujjatlari bilan solishtirish o'qituvchi tomonidan tavsiya etiladi).
- Mavzu matnida «qoidalarida/qoidalarda» kabi shakl farqlari uchraydi; iqtibos matndagi aniq shaklda berilgan.
