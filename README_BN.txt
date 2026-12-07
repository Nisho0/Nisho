NISHO Firebase Hosting Preparation

এই প্যাকেজটি Firebase Hosting-এর ফাইল-গঠন প্রস্তুত করে। এটি এখনই Production-এ deploy করার অনুমতি নয়।
বর্তমান index.html-এ demo data, Table Simulator এবং browser-side table PIN validation রয়েছে। এগুলো ও backend security ঠিক না করে deploy করবেন না।

প্রজেক্ট: nisho-dc52e
ওয়েবসাইটের মূল ফাইল: public/index.html
Hosting config: firebase.json

নিরাপদ Production deploy-এর আগে অবশ্যই:
1) demo restaurant/order এবং Table Simulator সরাতে হবে।
2) Table PIN Cloud Function/server-side-এ যাচাই করতে হবে; PIN browser code বা Firestore public data-তে রাখা যাবে না।
3) Firestore-এ restaurant অনুযায়ী আলাদা data path ও কঠোর Security Rules বসাতে হবে।
4) Owner/Kitchen/Super Admin role server-verified করতে হবে।
5) বাস্তব QR, order, image upload এবং permissions পরীক্ষা করতে হবে।

প্রস্তুত ফাইল: Firebase Hosting-এর জন্য static site skeleton।
