# FortiGate Network Security Lab

### 🚀 Project Overview
هذا المشروع عبارة عن بيئة معملية متكاملة (Lab) لمحاكاة شبكة مؤسسية، تم فيها إعداد **FortiGate Next-Generation Firewall (NGFW)** لتأمين الشبكة. الهدف من المشروع هو تطبيق مفاهيم حقيقية في أمن الشبكات مثل التحكم في الوصول (Access Control)، فحص الترافيك، واكتشاف التهديدات.

### 🌐 Network Topology
* **Attacker:** Kali Linux VM (للقيام بعمليات الفحص والاستطلاع).
* **Target:** Windows 10 VM.
* **Security Device:** FortiGate VM Firewall.

---

### 🛡️ Finalized Firewall Policy Configuration
هذه الصورة توضح الإعدادات النهائية لسياسات الفايروول بعد تنظيمها وتطبيق الـ Security Profiles لضمان حماية الشبكة:

<img width="1915" height="581" alt="Finalized Firewall Policy Configuration" src="https://github.com/user-attachments/assets/a0838c5a-5cd0-42de-8bed-dd65d4ac4ab6" />

---

### 🔍 Detection of Reconnaissance Activity
تم محاكاة عملية استطلاع للشبكة (Reconnaissance) باستخدام `Nmap` من جهاز الكالي، ونجح الفايروول في مراقبة وتسجيل الترافيك، مما يثبت قدرة النظام على كشف الأنشطة المشبوهة في الوقت الفعلي:

<img width="1023" height="422" alt="Detecting Reconnaissance Activity via FortiGate Traffic Logs" src="https://github.com/user-attachments/assets/3ada054b-48a0-42f7-9c3d-c99e0670a84f" />

---

### 🛠️ Key Skills Applied
* **Firewall Engineering:** إعداد الـ Firewall Policies والـ NAT بشكل احترافي.
* **Threat Defense:** تطبيق Security Profiles (مثل الـ IPS والـ Application Control) لحماية الأصول الحساسة.
* **Security Monitoring:** تحليل الـ Traffic Logs للقيام بدور الـ SOC Analyst واكتشاف الهجمات الداخلية.
