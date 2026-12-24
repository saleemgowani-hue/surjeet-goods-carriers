SURJEET GOODS CARRIER  -  VOICE LR (Bolkar C/Note / Bilty Bharein)
SSG Softech Solution

LAPTOP PAR CHALANA (Windows)
1. Python 3.10+ install karein (python.org) - "Add Python to PATH" zaroor tick karein.
2. ZIP ko extract karein.
3. run.bat par double-click karein.
   - Pehli baar internet chahiye (2-5 minute).
   - Notepad khulega: GEMINI_API_KEY daalein, save karke band karein.
4. Browser mein http://localhost:8501 khulega. Pehli baar apna password banayein.
5. "Shortcut to Desktop.bat" chalane se Desktop par icon ban jaata hai.

PEHLE DIN YE CHECK KAREIN  (menu: Company Details)
- Pehla C/Note number: abhi 8768 hai. Jis number se shuru karna ho wo daalein.
- St. Charges: har LR par 50 apne aap aata hai. 0 likhne se band.
- Pehla bill number aur prefix: abhi SGC/1.
- Signature aur rubber stamp ki photo upload karein (abhi koi nahi lagi hai).
- WhatsApp number (tabhi zaroori jab WHATSAPP_SETUP.txt wala setup karein).

LR (C/NOTE)
- Mic / voice file / type -> "Form bharein" -> check karein -> "Save + PDF" ya "Save + Print".
- Bolne ka namuna: "Agra se Kolkata, consignor Sharma Castings, consignee Gupta Traders, 40 box casting,
  weight 2 ton, charged weight dhai ton, rate 1800 per ton, hamali 200, door delivery 300, to pay, truck UP80AB1234"
- Consignor, Consignee, From, To ke dropdown hain. Party ka GSTIN aur mobile ek baar daalne par yaad rehta hai.
- Freight = Weight x Rate apne aap. Charged Weight bhara ho to usi par banta hai; khaali ho to Actual par.
- TOTAL = Freight + Hamali + St. + Pickup + Door Delivery + Other + PF.
- PO No. aur Advance/Balance bharein tabhi Particulars ke neeche chhapte hain.
- LR A4 (Landscape) hai, bill/invoice A5 (Portrait) hai. Bill print karte waqt Paper size = A5, Scale = Actual size / 100% rakhein.
- 1 copy ya 4 copies (Consignee / Consignor / Driver / Transporter) chun sakte hain.
- "Saved LR" se koi bhi LR dhoondhkar edit, dobara PDF ya print karein. LR number dobara aane par chetavni milti hai.

BILL
- "Bill" page, ya LR form mein "Is LR ka Bill banayein". Ek bill mein kai LR jod sakte hain.
- Freight aur Other Charges alag column mein, dono judkar Amount.
- GST: "GST (RCM 5%)" ya "Non GST".

BAAKI PAGES
- Saved Bills, Parties, LR Register (Excel), Reports (Day-wise / Month-wise / LR Details Excel), Password.

QR CODE
- LR aur bill dono par QR chhapta hai. Offline mein scan karne par details ka text dikhta hai.
- Online app ka link "Company Details > App ka online link" mein daalne par QR se poori LR / bill khulti hai.
  secrets mein QR_SECRET bhi rakhein; baad mein badla to purane QR nahi khulenge.

BACKUP
- Saara data lr.db file mein hai. Is file ki copy samay-samay par pen drive mein rakhein.
- Update karte waqt lr.db, .streamlit\secrets.toml, signature.png aur stamp.png ko mat chhedein.

INTERNET
- Sirf pehle setup aur voice/AI ke liye. Form, save, PDF, print, bill aur reports internet ke bina chalte hain.

ONLINE (Streamlit Cloud)
- app.py, requirements.txt, logo.png, ikonkar.png (aur signature.png / stamp.png) GitHub par daalein.
- Secrets Streamlit ke Settings > Secrets mein daalein. secrets.toml aur lr.db GitHub par kabhi na daalein.
- LR surakshit rakhne ke liye SUPABASE_SETUP.txt zaroor karein.
- Company Details page ke badlav online restart par mit sakte hain, isliye wahan badlav Secrets mein likhein.
