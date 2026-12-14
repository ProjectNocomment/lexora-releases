# Lexora

Aplicație de învățat limbi străine pornind din română: engleză, spaniolă,
franceză, japoneză, germană, italiană, coreeană, chineză, portugheză, rusă,
hindi, arabă, turcă, olandeză, poloneză și suedeză. Merge fără internet și
fără cont, pe Windows, macOS, Linux și Android. Interfața este în română sau
în engleză, după limba telefonului sau a calculatorului.

**In English:** Lexora teaches 15 languages (Spanish, French, Japanese, German,
Italian, Korean, Chinese, Portuguese, Russian, Hindi, Arabic, Turkish, Dutch,
Polish and Swedish) offline, without an account. The app opens in English on
any device whose language is not Romanian; Settings → App language changes it.
The download links are below, under “Assets”.

Acest repository conține doar fișierele de instalare. Codul sursă este privat.

## Descarcă și instalează

**Toate fișierele de instalare sunt aici:
<https://github.com/ProjectNocomment/lexora-releases/releases/latest>**
(secțiunea „Assets” de sub notele versiunii). Alege fișierul pentru sistemul tău:

| Sistem | Fișier |
|---|---|
| Windows 10 / 11 | `Lexora_<versiune>_x64-setup.exe` |
| macOS 11+ (Intel și Apple Silicon) | `Lexora_<versiune>_universal.dmg` |
| Ubuntu / Debian / Mint | `Lexora_<versiune>_amd64.deb` |
| Alt Linux | `Lexora_<versiune>_amd64.AppImage` |
| Android 7+ (telefon, tabletă) | `Lexora_<versiune>_android.apk` |

### Windows

1. Descarcă `Lexora_<versiune>_x64-setup.exe` și deschide-l.
2. Dacă apare „Windows protected your PC”: „More info”, apoi „Run anyway”.
   Aplicația nu e semnată cu un certificat plătit, de aceea avertismentul.
3. Instalarea nu cere drepturi de administrator. Lexora apare în meniul Start.

### macOS

1. Descarcă `Lexora_<versiune>_universal.dmg`, deschide-l și trage Lexora în
   „Applications”.
2. La prima pornire macOS o blochează. Deschide System Settings, Privacy &
   Security, apasă „Open Anyway” și confirmă.

### Linux

- **Ubuntu, Debian, Mint**: descarcă `.deb`, apoi în terminal, în folderul cu
  fișierul: `sudo apt install ./Lexora_*.deb`. Lexora apare în meniul de aplicații.
- **Orice altă distribuție**: descarcă `.AppImage`, apoi
  `chmod +x Lexora_*.AppImage` și pornește fișierul. Pe Ubuntu 24.04 poate fi
  nevoie de `sudo apt install libfuse2t64`.

### Android (telefon și tabletă)

1. Deschide link-ul de mai sus pe telefon și descarcă `Lexora_<versiune>_android.apk`.
2. Deschide fișierul descărcat (din notificare sau din aplicația Fișiere).
3. Android cere o singură dată „Permite din această sursă” pentru browser sau
   Fișiere. Permite, apoi apasă „Instalează”.

`.apk` este formatul pe care îl instalezi direct pe Android; `.aab` se folosește
doar pentru Google Play.

## Actualizare

Nu dezinstala aplicația ca să pui o versiune nouă. Lexora verifică singură, o
dată pe zi la pornire, și îți arată un mesaj când apare o versiune nouă. Poți
verifica și oricând din **Setări → Actualizări → „Caută actualizări”**.

- **Windows, macOS, Linux**: „Actualizează acum” descarcă versiunea nouă, o
  instalează peste cea veche și repornește aplicația. Pe Linux, pachetul `.deb`
  cere parola o dată.
- **Android** (de la 1.0.2): „Actualizează acum” descarcă versiunea nouă în
  aplicație și deschide fereastra Android de instalare; apeși „Actualizează” și
  gata. Prima dată Android cere „Permite din această sursă” pentru Lexora.
  Progresul rămâne; dezinstalarea l-ar șterge, actualizarea nu.

Aplicația se conectează la internet doar ca să citească lista de versiuni de pe
GitHub: o dată pe zi la pornire și când apeși „Caută actualizări”. Fără internet
merge la fel, doar că nu află de versiunile noi. Fiecare actualizare de pe calculator
este semnată, iar Lexora o refuză dacă semnătura nu se potrivește.
