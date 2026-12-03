# Signing Tapzy release builds

1. Create a keystore once (keep it safe, never commit it, and back it up: without it you cannot publish updates):

   ```bash
   keytool -genkeypair -v -keystore tapzy.jks -alias tapzy -keyalg RSA -keysize 2048 -validity 10000
   base64 -w0 tapzy.jks   # copy the output
   ```

2. In GitHub: Settings → Secrets and variables → Actions → New repository secret:

   | Secret | Value |
   |---|---|
   | `KEYSTORE_BASE64` | the base64 output above |
   | `RELEASE_STORE_PASSWORD` | keystore password |
   | `RELEASE_KEY_ALIAS` | `tapzy` |
   | `RELEASE_KEY_PASSWORD` | key password |

3. Run the **Build APK** workflow. The artifact `Tapzy-release-apk` is signed with your key.

Locally you can use `local.properties` instead (`RELEASE_STORE_FILE`, `RELEASE_STORE_PASSWORD`, `RELEASE_KEY_ALIAS`, `RELEASE_KEY_PASSWORD`).
