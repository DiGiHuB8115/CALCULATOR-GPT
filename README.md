# DIGI CALCULATOR PREMIUM

GitHub Pages-ൽ പ്രസിദ്ധീകരിക്കാവുന്ന പൂർണ്ണ static web app / PWA package.

## ഉൾപ്പെടുത്തിയിട്ടുള്ള സവിശേഷതകൾ
- Calculator keypad, LCD display, calculation history/undo-redo, memory, amount-in-words.
- Bill/receipt തയ്യാറാക്കൽ, currency തിരഞ്ഞെടുക്കൽ, VAT/discount ഉൾപ്പെടെയുള്ള നിലവിലുള്ള bill controls.
- Notes, saved bill history, local backup/restore, print/share.
- Business name, receipt details, logo upload; ഒരേ logo calculator-ലും receipt-ലും കാണിക്കും.
- Calculator ബട്ടണുകൾക്ക് മൃദുവായ ഇരട്ട “ടക്-ടക്” ശബ്ദം; Business Settings-ൽ നിന്ന് ON/OFF ചെയ്യാം. തിരഞ്ഞെടുപ്പ് browser-ൽ സൂക്ഷിക്കും.
- മുകളിലെ DIGI CALCULATOR PRO പേര് മിതമായ വലിപ്പത്തിൽ ഒറ്റ വരിയിൽ; താഴെ ചെറിയ PREMIUM EDITION. ലോഗോയും സോളാർ പാനലും മറയ്ക്കില്ല. പേരിൽ തൊട്ടാൽ നീല പ്രകാശവും കാൽക്കുലേറ്ററും ഒരുമിച്ച് OFF/ON ആകും. സ്വിച്ച് ബട്ടൺ ഇല്ല; തിരഞ്ഞെടുപ്പ് ഓർമ്മിക്കും.
- OFF ആക്കുമ്പോൾ കാൽക്കുലേറ്റർ LCD-യും കീകളും ഇരുണ്ട നിലയിലാകും; വീണ്ടും പേരിൽ തൊട്ടാൽ ON ആകും. പുതിയ ഇൻസ്റ്റാളിൽ ഡിഫോൾട്ടായി ON ആണ്.
- Printer icon, reference calculator image ഉപയോഗിച്ച app icon.
- PWA manifest, service worker, favicon, Apple touch icon.

## GitHub Pages പ്രസിദ്ധീകരിക്കൽ
1. ZIP extract ചെയ്യുക.
2. ഇതിലുള്ള എല്ലാ ഫയലുകളും `icons` ഫോൾഡറും GitHub repository-യുടെ root-ലേക്ക് upload ചെയ്യുക.
3. Repository → Settings → Pages തുറക്കുക.
4. Deploy from a branch തിരഞ്ഞെടുക്കുക; Branch `main`, folder `/ (root)` ആക്കി Save ചെയ്യുക.
5. ലഭിക്കുന്ന HTTPS ലിങ്ക് മൊബൈലിലും കമ്പ്യൂട്ടറിലും തുറക്കുക.

## App install
- Android Chrome: menu → Install app / Add to Home screen.
- iPhone Safari: Share → Add to Home Screen.
- Desktop Chrome/Edge: address bar-ലെ Install option ലഭ്യമെങ്കിൽ അതുപയോഗിക്കുക.

App icon-ൽ ഉപയോക്താവ് നൽകിയ calculator reference ചിത്രം ഉപയോഗിച്ചിട്ടുണ്ട്. Browser/OS നിയന്ത്രിക്കുന്ന launch screen-ന്റെ കൃത്യമായ രൂപ ഓരോ ഉപകരണത്തിലും മാറാം.

## Logo upload
- Calculator-ലും receipt-ലും logo placeholder ഉണ്ട്.
- ഏതെങ്കിലും logo placeholder-ൽ 5 സെക്കൻഡ് അമർത്തിയാൽ Business Settings-ലുള്ള logo picker-ലേക്ക് കൊണ്ടുപോകും.
- Business Settings-ൽ നിന്ന് ചിത്രം തിരഞ്ഞെടുക്കുമ്പോൾ രണ്ടിടത്തും logo പ്രത്യക്ഷപ്പെടും.
- Logo-യുടെ അടുത്ത് സ്ഥിരമായി UPLOAD ബട്ടൺ ഇല്ല.

## ഡാറ്റയും പരിധികളും
- Bills, notes, settings എന്നിവ browser/device-ന്റെ local storage-ൽ സൂക്ഷിക്കുന്നു.
- Backend/database ഇല്ലാത്തതിനാൽ വേറൊരു ഫോണിലേക്കോ കമ്പ്യൂട്ടറിലേക്കോ സ്വയം sync ചെയ്യില്ല.
- Browser data clear ചെയ്താൽ local records നഷ്ടപ്പെടാം; Backup Data ഉപയോഗിച്ച് backup എടുക്കുക.
- Offline PWA cache ലഭ്യമാണ്; ആദ്യമായി app തുറക്കാൻ internet ആവശ്യമാണ്.


Brand header: “DIGI CALCULATOR PRO” on one line with “PREMIUM EDITION” below. Tap the brand name itself to toggle its glow. Sound settings include Soft Double Tap, Classic Click, Digital Beep, and Silent.
