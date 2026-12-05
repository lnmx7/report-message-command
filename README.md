# Report Message Command (Message Context Menu)

> A message context menu command: a member right-clicks any message → Apps → "Report message", and a tidy report (author, reporter, message text and its link) reaches the moderators in a private channel, while the member only gets a private reply.

[🌐 Live page / صفحة المشروع](https://ahmadds.qzz.io/w/report-message-command)

**Language:** JavaScript  
`Discord` `discord.js` `Slash Commands` `Context Menu` `Moderation` `Report` `Embed` `Bot` `Code`

## 🚀 Setup
1. Put the code in a `report.js` file inside the `commands` folder
2. Change `PUT_CHANNEL_ID_HERE` to the ID of the moderators channel that receives reports (enable Developer Mode in Discord, then right-click the channel → Copy ID)
3. Make sure the bot can send in the reports channel, then start the bot with the {{Run command}}
4. Right-click any message → Apps → "Report message" to test it

```bash
# Run command
node index.js
```

## 🚀 طريقة التشغيل
1. ضع الكود في ملف `report.js` داخل مجلد `commands`
2. غيّر `PUT_CHANNEL_ID_HERE` إلى آيدي روم المشرفين اللي يستقبل البلاغات (فعّل وضع المطور في ديسكورد ثم كليك يمين على الروم ← نسخ المعرّف)
3. تأكد أن البوت يقدر يرسل في روم البلاغات، ثم شغّل البوت عن طريق {{أمر التشغيل}}
4. كليك يمين على أي رسالة ← التطبيقات ← «الإبلاغ عن الرسالة» للتجربة

## 💻 Code

See [`report.js`](report.js).

## 📝 بالعربي

**كود أمر الإبلاغ عن رسالة (قائمة الرسالة)**

أمر من قائمة الرسالة: العضو يضغط كليك يمين على أي رسالة ← التطبيقات ← «الإبلاغ عن الرسالة»، فيوصل بلاغ منظّم للمشرفين في روم خاص (صاحب الرسالة والمبلّغ ونص الرسالة ورابطها)، والعضو يستلم رد خاص فقط.

---
Made with ❤️ — more projects at https://ahmadds.qzz.io

📦 [All versions / كل الإصدارات](https://github.com/lnmx7/report-message-command/releases)
