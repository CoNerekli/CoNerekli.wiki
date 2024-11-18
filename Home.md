**Struktura projektu:**

```
CoNerekli/
├── manifest.json
├── background.js
├── contentScript.js
├── popup.html
├── popup.css
├── popup.js
├── styles.css
└── icons/
    ├── icon16.png
    ├── icon32.png
    ├── icon48.png
    └── icon128.png
```



---

### **Pokyny pro nastavení Firebase**

1. **Vytvořte projekt ve Firebase Console**.

2. **Povolte autentizaci pomocí Google**:

   - V konzoli Firebase přejděte na **Authentication** > **Sign-in method**.
   - Povolte **Google** jako poskytovatele přihlášení.

3. **Nastavte Firestore databázi**:

   - Přejděte na **Firestore Database** a vytvořte novou databázi.
   - Nastavte bezpečnostní pravidla tak, aby umožňovala čtení a zápis pouze autentizovaným uživatelům.

   ```json
   rules_version = '2';
   service cloud.firestore {
     match /databases/{database}/documents {
       match /notes/{document=**} {
         allow read, write: if request.auth != null;
       }
     }
   }
   ```

4. **Nahradťe zástupné hodnoty ve kódu**:

   - V souborech `contentScript.js` a `popup.js` nahraďte `YOUR_API_KEY` a `YOUR_PROJECT_ID` skutečnými hodnotami z vaší Firebase konfigurace.

---

### **Důležité poznámky**

- **Firebase SDK ve service workeru**: Vzhledem k omezením v Chrome Manifest V3 není možné používat Firebase SDK přímo ve `background.js`. Proto je veškerá funkcionalita Firebase implementována v `contentScript.js` a `popup.js`.

- **Bezpečnostní pravidla**: Ujistěte se, že máte v Firebase nastavená správná bezpečnostní pravidla, aby byla data chráněna před neoprávněným přístupem.

- **Testování**: Po nahrání rozšíření do Chrome (přes `chrome://extensions/` a volbu **Načíst rozbalené rozšíření**) otestujte, zda vše funguje podle očekávání.

---
