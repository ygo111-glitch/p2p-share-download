# Fast Share 개인정보처리방침 (Privacy Policy)

시행일: 2027-01-01

Fast Share(이하 "앱")는 기기와 기기 사이에 파일과 텍스트를 직접 주고받는 앱입니다. 개발자는 사용자를 식별하는 개인정보를 수집하거나 보관하지 않습니다. 다만 Android 앱은 무료로 제공하기 위해 Google AdMob 광고를 보여 주며, 이 과정에서 Google이 아래 "광고" 항목의 정보를 처리할 수 있습니다.

## 1. 수집하는 정보
- 앱은 회원가입이 없고, 이름·이메일·전화번호·위치·연락처를 수집하지 않습니다.
- 분석(통계) 도구를 사용하지 않습니다.
- Android 앱에는 광고(Google AdMob)가 있습니다. Windows 프로그램에는 광고가 없습니다.

## 2. 주고받는 파일과 텍스트
- 파일과 텍스트는 사용자가 연결한 상대 기기로만 전송되며, 개발자 서버에 저장되지 않습니다.
- 전송 내용은 항상 암호화됩니다 (인터넷 연결: WebRTC DTLS / 같은 네트워크: TLS).
- 받은 파일은 사용자의 기기(Android: Download/FastShare, Windows: 다운로드\FastShare 또는 사용자가 정한 폴더)에만 저장됩니다.

## 3. 연결 중개 서버 (인터넷 연결 방식)
- 두 기기를 6자리 코드로 이어 주기 위해 Cloudflare에서 운영되는 중개 서버를 사용합니다.
- 연결하는 동안 서버는 연결 코드, 사용자가 정한 기기 이름, 그리고 연결에 필요한 네트워크 정보(IP 주소 등)를 처리합니다. 이 정보는 연결을 맺는 데에만 쓰이고, 연결이 끝나면 보관하지 않습니다.
- 기기끼리 직접 연결이 되지 않는 네트워크에서는 Cloudflare에 있는 중계 서버를 거칩니다. 이때 파일과 텍스트는 두 기기만 풀 수 있게 암호화(X25519 키 교환 + ChaCha20-Poly1305)되어 있어 중계 서버는 내용을 볼 수 없고, 아무것도 저장하지 않습니다.
- Cloudflare의 개인정보 처리는 https://www.cloudflare.com/privacypolicy/ 를 따릅니다.
- "상대에게 내 IP 숨기기" 설정을 켜면 항상 중계 서버를 거쳐 상대 기기에 IP 주소가 드러나지 않습니다.

## 4. 같은 네트워크 방식
- 코드를 만든 기기가 같은 Wi-Fi(또는 핫스팟) 안에서만 접속을 받습니다. 인터넷 쪽에서의 접속은 거절합니다.
- 기기마다 만들어지는 보안 인증서는 기기 안에만 저장되며 백업 대상에서 제외됩니다.

## 5. 기기에만 저장하는 정보
아래 정보는 사용자의 기기 안에만 저장되며, 개발자나 서버로 보내지 않습니다. Android에서는 클라우드 백업에서도 제외됩니다.
- **전송 기록**: 주고받은 파일의 이름·크기·시간, 상대 기기 이름. 텍스트의 내용은 저장하지 않습니다. 설정의 "전송 기록 저장"을 끄거나 "기록 지우기"를 누르면 지워집니다.
- **이어 받기 기록**: 연결이 끊겼을 때 이어서 받기 위해, 받다 만 파일과 어디까지 받았는지를 보관합니다. 이어서 다 받거나 취소하면 지우고, 7일이 지나면 저절로 지웁니다.
- **내 기기**: "내 기기로 등록"한 기기의 이름과 번호, 두 기기만 아는 비밀값. 설정에서 등록을 해제하면 지워집니다. 등록한 기기를 찾을 때는 같은 네트워크 안에서만, 그 기기만 알아볼 수 있는 확인값을 보냅니다. Android에서는 다른 앱의 "공유" 화면에 등록한 기기의 이름을 보여 주기 위해 이름을 휴대폰 시스템에 알려 주며(비밀값은 알려 주지 않음), 등록을 해제하면 지웁니다.
- **기기 번호**: 앱을 설치할 때 무작위로 만드는 번호입니다. 같은 기기와 다시 연결됐는지 알아보기 위해 연결한 상대 기기에만 암호화해서 알려 주며, 광고나 분석에 쓰지 않습니다. 휴대폰의 고유 번호나 광고 ID와는 관계가 없고 앱을 지우면 없어집니다.

## 6. 광고 (Android 앱)
- 광고는 Google AdMob이 제공합니다. 광고를 보여 주고 부정 클릭을 막기 위해 Google이 광고 ID 같은 기기 식별자, 대략적인 위치(IP 주소 기준), 광고와 앱 사용 정보, 진단 정보를 수집·처리할 수 있습니다.
- 주고받는 파일과 텍스트, 기기 이름, 연결 코드는 광고에 쓰이지 않으며 Google에 전달되지 않습니다.
- 맞춤 광고는 기기 설정(설정 → Google → 광고 / 개인정보 보호 → 광고)에서 끄거나 광고 ID를 삭제할 수 있습니다. 동의가 필요한 지역(유럽 등)에서는 앱이 처음 실행될 때 동의를 묻고, 앱 설정의 "광고 개인정보 설정"에서 바꿀 수 있습니다.
- Google의 정보 처리 방식: https://policies.google.com/technologies/partner-sites

## 7. 권한
- 카메라: 상대 기기의 QR 코드를 찍을 때만 사용합니다. 사진을 저장하거나 전송하지 않습니다.
- 인터넷·네트워크 상태: 기기 간 연결에 사용합니다.
- 알림(선택), 포그라운드 서비스, 절전 방지: 다른 기기와 연결된 동안 알림을 띄우고, 다른 앱을 쓰거나 화면을 꺼도 전송을 계속하는 데에만 사용합니다. 알림을 거절해도 앱을 쓸 수 있습니다.
- 폴더 보내기: 사용자가 직접 고른 폴더의 파일만 읽습니다.

## 8. 보관과 삭제
- 개발자는 사용자의 개인정보, 파일, 텍스트를 보관하지 않으므로 삭제를 요청할 데이터가 없습니다. (사용자가 직접 보낸 의견 메일은 예외이며, 요청하면 삭제합니다)
- 받은 파일은 사용자가 기기에서 직접 지울 수 있습니다. 기기 이름 같은 앱 설정, 전송 기록, 등록한 기기 목록, 보안 인증서는 앱을 삭제하면 함께 지워집니다. (Windows에서는 프로그램을 지운 뒤에도 설정 파일이 사용자 폴더에 남을 수 있습니다)
- 연결 중개 서버가 처리한 연결 코드·기기 이름·네트워크 정보는 연결이 끝나거나 코드가 만료되면(10분) 지워집니다.
- 광고를 위해 Google이 처리한 정보는 위 "광고" 항목의 방법으로 관리할 수 있습니다.

## 9. 아동
- 앱은 아동을 대상으로 하지 않으며, 아동의 개인정보를 수집하지 않습니다.

## 10. 문의와 의견 보내기
- 이메일: ygo111@gadelab.net
- 앱 설정의 "의견 보내기"를 누르면 사용자의 메일 앱이 열리고, 문제를 확인하는 데 필요한 앱 버전과 기기 모델·운영체제 버전이 본문에 미리 적힙니다. 사용자가 내용을 보고 고치거나 지울 수 있으며, 직접 보내기를 눌러야만 전송됩니다. 받은 메일은 답변과 문제 해결에만 쓰고, 삭제를 요청하면 지웁니다.

---

# Privacy Policy (English)

Fast Share transfers files and text directly between devices. The developer does not collect or store personal information, except e-mails you choose to send us.

- No account and no analytics. We do not collect names, emails, phone numbers, location or contacts.
- The Android app shows ads from Google AdMob (the Windows app has no ads). To serve ads and prevent fraud, Google may collect and process device identifiers such as the advertising ID, approximate location (from IP address), ad and app interaction data, and diagnostics. Your files, text, device name and connection codes are never used for ads or sent to Google. You can reset or delete the advertising ID or opt out of personalized ads in your device settings; where consent is required (e.g. the EEA/UK), the app asks for it and you can change it later in Settings → "Ad privacy settings". See https://policies.google.com/technologies/partner-sites
- Files and text go only to the device you connect to, always encrypted (WebRTC DTLS or TLS), and are never stored on our servers.
- To pair devices with a 6-digit code, the app uses a relay service hosted on Cloudflare. While connecting, it processes the code, the device name you chose and network information (such as IP addresses) needed to establish the connection. This information is not retained after the connection. If a direct connection is not possible, data passes through a relay hosted on Cloudflare. It is end-to-end encrypted between the two devices (X25519 key exchange + ChaCha20-Poly1305), so the relay cannot read it, and nothing is stored.
- Stored only on your device, never sent to us (and excluded from Android cloud backup): transfer history (file names, sizes, times and device names — never the content of texts; can be turned off or cleared), partially received files for resuming (deleted when finished, canceled, or after 7 days), and devices you added to "My devices" (name, random device number and a shared secret; removable in Settings). On Android, the names of these devices (never the secret) are given to the system so they can appear in the share sheet of other apps; they are removed when you remove the device. The app creates a random device number at install time and shares it, encrypted, only with devices you connect to, so it can recognize the same device again. It is not related to hardware identifiers or the advertising ID and is not used for ads or analytics.
- Notifications (optional), foreground service and wake lock are used only to show a notification while connected and to keep transfers running when you switch apps or turn off the screen. When you send a folder, only the folder you pick is read.
- Camera is used only to scan QR codes; images are not stored or sent.
- Retention and deletion: the developer keeps no personal information, files or text, so there is nothing to request deletion of, other than feedback e-mails you sent, which we delete on request. Received files can be deleted on your device at any time, and app settings, transfer history and registered devices are removed when you uninstall the app (on Windows, a settings file may remain in your user folder). Codes, device names and network information handled by the relay service are discarded when the connection ends or the code expires (10 minutes).
- The app is not directed at children.
- Contact: ygo111@gadelab.net. "Send feedback" in Settings opens your own mail app with the app version, device model and OS version filled in; you can edit or remove them, and nothing is sent unless you send the e-mail. We use it only to reply and fix problems.
