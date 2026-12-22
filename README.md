# Klub maminek Olomučany
Node.js 22: `npm install`, `npm run dev`, `npm run build`, `npm run preview`.

Obsah: `src/data/news.json` (title, date, volitelně text, image, alt, link, linkText, endDate); `events.json` (title,date,place,color red/yellow/green, volitelně image/link/linkText); `archive.json` (slug,title,date,text, volitelně dateLabel,image,photos jako pole cest,link). Obrázky vlož do public/images, cesty zapisuj jako images/nazev.webp. Datum YYYY-MM-DD. Archiv je samostatný: po akci přidej záznam s ohlédnutím. Fotky zatím nejsou dodané. Registrace zatím není implementována.

GitHub: nahraj obsah projektu do repozitáře, Settings > Pages > Source: GitHub Actions. Workflow sestavuje při push na main a denně, aby se aktualizovala data. První nasazení ověř ručně. Pro lokální projekt není potřeba SITE_BASE. Fonty se načítají z Google Fonts.
