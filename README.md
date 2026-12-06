# PayProof

**Trust the bank, not the screenshot.**

PayProof helps small shopkeepers verify a customer's UPI payment by checking the bank's message instead of trusting a "payment successful" screenshot that may be fake.

- **Live prototype:** https://payproof-payment-gamma.vercel.app/
- **Demo video:** https://drive.google.com/file/d/1At_JU50xGZolSgj0Qxn5H5WNtUk8fPaS/view?usp=drivesdk

## Try it yourself
The app starts empty for every visitor, because data is stored in your own browser.

1. Open **Simulate Bank Messages** and tap the **₹500 Received** sample.
2. Go to **Check Payment**, enter **500** and tap **Verify Payment**. You get a green result.
3. Verify **500** again. You get orange: **Already Used**.
4. Verify **700**. You get red: **Not Found Yet**.

> The bank SMS feed is simulated in this prototype. Reading real SMS on Android is the planned next step.

## Tech stack
Flutter (Dart) web app, flutter_tts for Hindi/English voice alerts, shared_preferences for on-device storage, regular-expression parsing of bank messages, Git/GitHub, Vercel.