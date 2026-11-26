ALOK AI - FRESH GITHUB PAGES PACKAGE
====================================

ZIP ke andar ye sab files hain:
- index.html, style.css, app.js
- manifest.json, sw.js
- icons/icon-192.png aur icons/icon-512.png

MOBILE SE GITHUB PAR UPLOAD KARNE KA TARIKA
-------------------------------------------
1. ZIP ko phone mein download karke Extract karo.
2. GitHub par apni repository kholo (ya nayi Public repository banao).
3. Purani files ko delete/unpublish karne ki zaroorat nahi. Is ZIP ki files se update karna hai.
4. Add file > Upload files kholo.
5. ZIP ke andar ke files upload karo: index.html, style.css, app.js, manifest.json, sw.js.
6. icons folder ko bhi upload karo, jiske andar dono PNG files hain. Folder structure bilkul aisa rahe:
   index.html
   style.css
   app.js
   manifest.json
   sw.js
   icons/icon-192.png
   icons/icon-512.png
7. Commit changes dabao.
8. Settings > Pages > Deploy from a branch > main > /(root) rakho.
9. Pages par website live hone ka message aane ke baad Visit site dabao.
10. 1-2 minute baad Chrome mein website refresh karo.

IMPORTANT
---------
- ZIP ko extract karke uske andar ki files upload karni hain; ZIP file ko seedha repository mein upload mat karna.
- index.html aur manifest.json repository ke root mein hone chahiye. icons folder bhi root ke andar hona chahiye.
- Is package mein 192x192 aur 512x512 PNG app icons included hain.
- Package ko PWA basics ke liye set kiya gaya hai, lekin PWABuilder/Play Store ki final approval guarantee nahi ki ja sakti; unke checks aur policies alag ho sakte hain.
- ALOK abhi demo chat prototype hai, real ChatGPT-level AI backend nahi. Voice controls phone/browser ke supported text-to-speech par depend karte hain.
- Mic input browser support aur permission par depend karta hai.
