# P10 — O‘quv markazida kursga yozilish va guruh boshqaruvi

**Loyiha kodi:** P10  
**Talaba:** [Jamoliddin Baxtiyorov], [SWE25-101B]  

## Muammo
O‘quv markazi yangi o‘quvchilarni joylashtirishda dars vaqti, o‘qituvchi va bo‘sh o‘rinlarni birga hisobga oladi. O‘quvchi guruh o‘zgarganida amaldagi jadvalni aniq ko‘rishi kerak.

## Asosiy biznes qoidasi
- Har bir guruhda o‘rinlar soni cheklangan (sig‘im limiti bor).
- O‘quvchi ertalabki guruhdan kechki guruhga o‘tganda tizim yangi guruhda bo‘sh o‘rin borligini tekshiradi.
- **Qabul qilish:** Agar yangi guruhda bo‘sh o‘rin bo‘lsa, o‘quvchi o‘tkaziladi, eski guruhda o‘rin bo‘shaydi va yangisida band bo‘ladi.
- **Rad etish:** Agar yangi guruh to‘lgan bo‘lsa (bo‘sh o‘rin = 0), o‘tish so‘rovi rad etiladi.

## Ishga tushirish tartibi
1. Repozitoriyni kompyuterga yuklab oling (`git clone ...`).
2. `src/index.html` faylini istalgan brauzerda (Chrome, Edge) oching.
3. Guruhni almashtirish tugmalari orqali qabul va rad etish holatlarini sinab ko‘ring.