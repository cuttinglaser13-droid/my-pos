# Laser Cutting Shop POS System - Project Requirements & Guide

මේ ලේඛනය මගින් ලේසර් කටින් ව්‍යාපාරයක් සඳහා අවශ්‍ය POS (Point of Sale) පද්ධතියක තාක්ෂණික සහ ව්‍යාපාරික අවශ්‍යතා විස්තර කෙරේ.

## 1. Business Requirements (ව්‍යාපාරික අවශ්‍යතා)

### A. Item & Inventory Management
* **Item Creation:** භාණ්ඩයේ නම, මූලික පිරිවැය (Cost Price) සහ විකුණුම් මිල (Selling Price) ඇතුළත් කිරීමේ හැකියාව.
* **Cost Tracking:** යම් නිෂ්පාදනයක් සඳහා ගිය සම්පූර්ණ වියදම (Raw materials + Electricity + Labour) වෙන වෙනම ඇතුළත් කර අවසාන පිරිවැය ගණනය කිරීම.

### B. Time-Based Pricing (කාලය මත මිල තීරණය කිරීම)
* ලේසර් මැෂින් එක වැඩ කරන කාලය (Hours/Minutes) අනුව බිල සෑදීමේ හැකියාව.
* **Formula:** $Total Price = (Time \times Hourly Rate) + Material Cost$.

### C. Billing & Printing
* පාරිභෝගිකයාට ලබා දීමට රිසිට් පතක් (Invoice) HTML මගින් ජෙනරේට් කර එය Print කිරීමට ඇති හැකියාව.

### D. Profit Calculation (ලාභය ගණනය කිරීම)
* සෑම විකුණුමකින්ම ලැබෙන ශුද්ධ ලාභය (Net Profit) පෙන්විය යුතුය.
* **Formula:** $Profit = Selling Price - Total Cost$.

### E. Data Management
* සියලුම ගනුදෙනු විස්තර Excel (CSV) ගොනුවක් ලෙස Save කරගැනීමට හෝ Export කරගැනීමට ඇති හැකියාව.

---

## 2. Technical Requirements (තාක්ෂණික අවශ්‍යතා)

### A. Frontend (පෙනුම)
* **HTML5:** ව්‍යුහය සැකසීමට.
* **CSS3 (Bootstrap/Tailwind):** Responsive design එකක් ලබා ගැනීමට (Mobile එකෙන් වුණත් පාවිච්චි කරන්න පුළුවන් වෙන්න).
* **JavaScript (ES6+):** මිල ගණන් සහ කාලය calculate කරන logic එක ලිවීමට.

### B. Storage & Backend (දත්ත ගබඩා කිරීම)
* **Online Running:** පද්ධතිය Online පවත්වාගෙන යාමට නම් **Firebase** (Google) හෝ **Supabase** වැනි "Backend as a Service" එකක් පාවිච්චි කිරීම වඩාත් සුදුසුයි. (නොමිලේ ආරම්භ කළ හැක).
* **Local Storage:** තාවකාලිකව බ්‍රවුසරයේ දත්ත තබා ගැනීමට JS LocalStorage පාවිච්චි කළ හැක.

### C. Libraries (අවශ්‍ය ලේඛන)
* **SheetJS (xlsx.js):** දත්ත Excel එකකට save කරගැනීමට.
* **jsPDF:** බිල් එක PDF එකක් විදිහට save කිරීමට.

---

## 3. Database Schema (දත්ත සැකැස්ම)

පද්ධතියේ දත්ත පහත ආකාරයට ගබඩා විය යුතුය:

| Field | Description |
| :--- | :--- |
| `item_id` | අනන්‍ය අංකය |
| `item_name` | භාණ්ඩයේ නම |
| `cost_price` | නිෂ්පාදන වියදම |
| `hourly_rate` | පැයකට අය කරන මිල |
| `time_spent` | ගතවූ කාලය (Minutes) |
| `selling_price`| විකුණුම් මිල |
| `profit` | ලාභය |
| `timestamp` | දිනය සහ වේලාව |

---

## 4. Implementation Steps (සිස්ටම් එක හදන පියවර)

1.  **UI Design:** මුලින්ම Dashboard එකක් සහ Item add කරන Form එකක් සාදාගන්න.
2.  **Logic Development:** කාලය ඇතුළත් කළ විට ස්වයංක්‍රීයව මිල ගණනය වන JS Function එක ලියන්න.
3.  **Database Connection:** Firebase සමඟ සම්බන්ධ කර දත්ත Online Save වන පරිදි සකසන්න.
4.  **Print Function:** බ්‍රවුසරයේ `window.print()` පාවිච්චි කර සිම්පල් ඉන්වොයිස් එකක් සාදන්න.
5.  **Excel Export:** SheetJS පාවිච්චි කර "Download Excel Report" බටන් එකක් සාදන්න.