# 素養題AI互動・班級版

國小素養題互動測驗的班級版網站（GitHub Pages + Firebase）。

- 老師：用 Google 登入，匯入在 claude.ai「素養題AI互動」出好的題組，派給班級、批改、公布成績。
- 學生：輸入班級，匿名登入作答，填座號和名字後交卷。
- 資料存在 Firebase Firestore；答案只有老師帳號讀得到（由 Firestore 安全規則把關）。
