# SMARTDASH PRO — MASTER TASK BACKLOG v2.0

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
🔴 SPRINT 1 — الأعلى أولوية (تنفيذ فوري)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

[ TASK-01 ] COLUMN MANAGER DRAWER
─────────────────────────────────
الوصف: Drawer يتيح التحكم الكامل في أعمدة الجدول والـ Charts.

المتطلبات:
  - زر "Columns" جديد في الـ header بين "Pivot Table" و "Numeric Analysis"
  - Drawer من اليسار (width: 320px) يفتح بـ animation
  - يعرض كل الأعمدة كـ list مع:
      * Toggle (checkbox) لإخفاء/إظهار كل عمود
      * Drag Handle (⠿) لإعادة الترتيب بالماوس (mousedown/mousemove/mouseup)
      * Badge يعرض نوع العمود (numeric/cat/date/text) بلون مختلف لكل نوع
      * Badge آخر يعرض % missing بلون أحمر إذا > 10%
  - زر "Reset to Default" يعيد كل الأعمدة وترتيبها الأصلي
  - زر "Hide Empty Cols" يخفي كل الأعمدة التي nullCount = 100%
  - التغييرات تنعكس فوراً على:
      * الجدول (thead + tbody يُعاد render)
      * TableSummary row
      * يُحفظ في localStorage بـ key 'smartdash-col-prefs'

[ TASK-02 ] FORMULA COLUMN BUILDER
────────────────────────────────────
الوصف: Modal يسمح بإنشاء أعمدة مشتقة من معادلات مخصصة.

[ TASK-03 ] CHART CUSTOMIZATION (Double-click)
───────────────────────────────────────────────
الوصف: تخصيص كل Chart منفرداً دون إعادة render كاملة.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
🟡 SPRINT 2 — أولوية متوسطة
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

[ TASK-04 ] SMART TOOLTIPS في الجدول
[ TASK-05 ] ROW DETAIL SIDEBAR
[ TASK-06 ] UNDO / REDO SYSTEM
[ TASK-07 ] STREAMING AI RESPONSES

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
🟢 SPRINT 3 — تحسينات الأداء
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

[ TASK-08 ] TRUE VIRTUAL SCROLLING
[ TASK-09 ] CHART LAZY RENDERING
[ TASK-10 ] COLUMN SEARCH (للأعمدة الكثيرة)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
🔵 SPRINT 4 — Features ذكية وعالية القيمة
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

[ TASK-11 ] DATA DIFF MODAL (بعد التنظيف)
[ TASK-12 ] SMART COLUMN TYPE OVERRIDE
[ TASK-13 ] DASHBOARD SNAPSHOTS
[ TASK-14 ] CHART ANNOTATIONS
[ TASK-15 ] RESPONSIVE MOBILE OVERHAUL
