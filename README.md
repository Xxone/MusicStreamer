# TvAudioPlayer (GitHub Actions build)

Eenvoudige Android TV-app die `http://192.168.10.220:8888` afspeelt en (indien aanwezig) titel/artist/album-art toont.

## Snelle start (GitHub → APK)
1. Maak een **nieuw** GitHub-repo en upload ALLE bestanden van deze map (inclusief `.github/workflows/android.yml`).
2. Ga naar **Actions** en schakel workflows in (Enable workflows).
3. Open **Actions → Android CI** en klik **Run workflow** (of push iets naar `main`).
4. Wacht tot de build klaar is en download **app-debug.apk** bij **Artifacts**.

Installeer APK via ADB:
```bash
adb install app/build/outputs/apk/debug/app-debug.apk
```
(of gewoon sideloaden op je TV-stick).

## Aanpassen
- `STREAM_URL` in `MainActivity.kt` aanpassen als je IP/poort of pad anders is.
- Voor HTTP zonder TLS is `network_security_config.xml` opgenomen.