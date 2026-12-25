# Цалингийн тооцоолуур — cross-platform desktop

Нэг эх кодоос Windows, macOS, Linux-д зориулсан desktop суулгац үүсгэнэ. Electron цонхонд одоогийн цалингийн тооцоолуур ажиллана; мэдээлэл тухайн хэрэглэгчийн төхөөрөмж дээр хадгалагдана.

## Систем дээрээ ажиллуулах

Node.js 22 болон npm суулгана. Энэ хавтаснаас `npm install`, дараа нь `npm start` ажиллуул.

## Суулгац бүтээх

`npm install` хийсний дараа тухайн үйлдлийн систем дээр:

- macOS: `npm run dist:mac` — DMG болон ZIP
- Windows: `npm run dist:win` — NSIS installer болон portable EXE
- Linux: `npm run dist:linux` — AppImage болон DEB

Үүссэн файлууд `release/` хавтаст орно. Найдвартай build гаргахын тулд OS бүр дээр native build хийнэ; жишээ нь Windows installer-ийг Windows runner дээр, Mac app-ийг macOS runner дээр бүтээнэ.

## Бүх системийн суулгацыг зэрэг гаргах

Энэ хавтсыг GitHub repository-д оруулаад `Actions → Build desktop installers → Run workflow` сонго. Workflow нь macOS, Windows, Linux runner-уудаар тус тус build хийж, гурван artifact-ийг workflow run-д хавсаргана. `v1.0.0` хэлбэрийн tag push хийвэл мөн автоматаар ажиллана.

Тооцоолуурын ХХОАТ нь жилийн шатлалыг сарын орлогоор ойролцоолон тооцдог, хөнгөлөлт болон НДШ-ийн дээд хязгаарыг оруулаагүй хэвээр.
