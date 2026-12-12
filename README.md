# XV Guild Glory Bot OB55 — Termux সেটআপ গাইড

> **সতর্কতা:** এই বট একটি গেমের প্রোটোকলের সাথে যোগাযোগ করে। গেমের নিয়ম ও সার্ভারের সীমা মেনে ব্যবহার করুন। অ্যাকাউন্ট ব্যান বা অন্য ক্ষতির দায় ব্যবহারকারীর নিজের।

---

## ১. প্রয়োজনীয় জিনিস
- Android ফোন ও **Termux** (F-Droid বা GitHub থেকে সর্বশেষ সংস্করণ ইনস্টল করুন; Play Store-এর পুরোনো সংস্করণ কাজ নাও করতে পারে)।
- ইন্টারনেট সংযোগ।

## ২. Termux প্রস্তুত করা
```bash
pkg update -y && pkg upgrade -y
pkg install -y python git clang libffi openssl
termux-wake-lock
```
`termux-wake-lock` Android-কে Termux বন্ধ করতে বাধা দেয়। তবু Android কখনো কখনো ব্যাকগ্রাউন্ড অ্যাপ বন্ধ করে দিতে পারে, তাই এটি গ্যারান্টি নয়।

## ৩. প্রজেক্ট ও লাইব্রেরি ইনস্টল
```bash
cd ~
# ZIP ফাইল আনজিপ করার পর ফোল্ডারে যান (নাম আপনার অনুযায়ী বদলান)
cd ~/XV-Guild-Glory-Bot-Ob55-main
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```
যদি `pycryptodome` বা `protobuf` ইনস্টলে ত্রুটি আসে, তাহলে আবার চালান:
```bash
python -m pip install --no-cache-dir -r requirements.txt
```

## ৪. চালু করা
```bash
cd ~/XV-Guild-Glory-Bot-Ob55-main
python app.py
```
ফোনের ব্রাউজারে খুলুন: **http://localhost:20000/dashboard**

- `/` — লগইন পেজ
- `/dashboard` — অ্যাডমিন ড্যাশবোর্ড
- `/index` — লাইভ কনসোল

প্রথমবার চালালে অ্যাডমিন অ্যাকাউন্ট সেটআপ করতে বলা হবে।

## ৫. বন্ধ করা
Termux-এ `Ctrl + C` চাপুন। বট সব ওয়ার্কার বন্ধ করে সার্ভার বন্ধ করবে।

## ৬. ব্যাকগ্রাউন্ডে চালানো
Termux বন্ধ না করে কাজ চালাতে:
```bash
pkg install -y tmux
tmux new -s xv
python app.py
```
বের হতে `Ctrl + B`, তারপর `D`। ফিরে আসতে: `tmux attach -t xv`।

## ৭. ডেটা
`data/` ফোল্ডারে অ্যাকাউন্ট, টোকেন ও অ্যাডমিন তথ্য থাকে। এই ফোল্ডার কারো সাথে শেয়ার করবেন না। প্রজেক্টের ZIP-এ এই ফোল্ডার নেই; প্রথমবার চালালে নিজে থেকে তৈরি হবে।

## ৮. সমস্যা সমাধান

| সমস্যা | সমাধান |
|---|---|
| `ModuleNotFoundError` | `python -m pip install -r requirements.txt` আবার চালান |
| `pip` ইনস্টল ব্যর্থ, `clang` বা compile error | `pkg install -y clang libffi openssl` তারপর আবার pip চালান |
| ড্যাশবোর্ড খুলছে না | `python app.py` চলছে কিনা দেখুন, ব্রাউজারে `http://localhost:20000` লিখুন |
| ওয়ার্কার বারবার `OFFLINE` / `ERROR` | নেটওয়ার্ক বা সার্ভার সমস্যা হতে পারে; বট নিজে থেকে backoff করে আবার চেষ্টা করে (সর্বোচ্চ ২ মিনিট বিরতি)। অপেক্ষা করুন, বা ইন্টারনেট দেখুন |
| Termux বন্ধ হয়ে যায় | `termux-wake-lock` দিন, ব্যাটারি অপটিমাইজেশন থেকে Termux বাদ দিন, অথবা `tmux` ব্যবহার করুন |
| পোর্ট 20000 ব্যস্ত | অন্য `python app.py` প্রসেস বন্ধ করুন: `pkill -f app.py` |

## ৯. আপডেট ও রিসেট
- আপডেট করলে `data/` ফোল্ডার মুছবেন না।
- সব ডেটা রিসেট করতে চাইলে নিজ দায়িত্বে `data/` মুছুন।

---
*এই সংস্করণ Termux-এ পরীক্ষা করা হয়নি। প্রথম চালানোর পর সমস্যা হলে জানান।*
