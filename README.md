# पिग्मी ॲप – सेटअप (मराठी)

## १) Apps Script बाजू
1. जुन्या कोडच्या शेवटी `Api.gs` मधील संपूर्ण भाग पेस्ट करा (`doGet` बदलू नका).
2. Deploy > Manage deployments > Edit > New version > Deploy.
   (Execute as = Me, Who has access = Anyone)
3. `/exec` ने संपणारी Web App URL कॉपी करा.

## २) `index.html` मध्ये URL टाका
`window.API_URL = "PASTE_YOUR_APPS_SCRIPT_EXEC_URL_HERE";` ही ओळ तुमच्या URL ने बदला.

## ३) होस्टिंग (HTTPS आवश्यक, फुकट)
`pigmy-app` फोल्डरमधील सर्व ५ फाईल्स GitHub Pages / Netlify Drop / Firebase Hosting वर अपलोड करा.
मोबाईलवर Chrome मध्ये उघडून लॉगिन, कलेक्शन, फोटो, लोकेशन तपासा.

## ४) APK बनवा (Android Studio नको)
1. pwabuilder.com वर तुमची साईट URL टाका > Package for stores > Android.
2. APK/AAB डाउनलोड करा. APK थेट स्टाफला शेअर करा.
(iPhone साठी Safari > Share > Add to Home Screen.)

## सूचना
- कोड बदलल्यास Apps Script ला नवीन version deploy करा; URL तीच राहते.
- फ्रंटएंड बदलल्यास `sw.js` मधील `pigmy-v1` चा नंबर वाढवा.
