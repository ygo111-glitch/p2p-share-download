# P2P Share 개인정보처리방침 (Privacy Policy)

시행일: 2026-12-21

P2P Share(이하 "앱")는 기기와 기기 사이에 파일과 텍스트를 직접 주고받는 앱입니다. 앱은 사용자를 식별하는 개인정보를 수집하거나 보관하지 않습니다.

## 1. 수집하는 정보
- 앱은 회원가입이 없고, 이름·이메일·전화번호·위치·연락처를 수집하지 않습니다.
- 광고, 분석(통계), 추적 도구를 사용하지 않습니다.

## 2. 주고받는 파일과 텍스트
- 파일과 텍스트는 사용자가 연결한 상대 기기로만 전송되며, 개발자 서버에 저장되지 않습니다.
- 전송 내용은 항상 암호화됩니다 (인터넷 연결: WebRTC DTLS / 같은 네트워크: TLS).
- 받은 파일은 사용자의 기기(Android: Download/P2PShare, Windows: 다운로드\P2PShare 또는 사용자가 정한 폴더)에만 저장됩니다.

## 3. 연결 중개 서버 (인터넷 연결 방식)
- 두 기기를 6자리 코드로 이어 주기 위해 Cloudflare에서 운영되는 중개 서버를 사용합니다.
- 연결하는 동안 서버는 연결 코드, 사용자가 정한 기기 이름, 그리고 연결에 필요한 네트워크 정보(IP 주소 등)를 처리합니다. 이 정보는 연결을 맺는 데에만 쓰이고, 연결이 끝나면 보관하지 않습니다.
- 기기끼리 직접 연결이 되지 않는 네트워크에서는 Cloudflare에 있는 중계 서버를 거칩니다. 이때 파일과 텍스트는 두 기기만 풀 수 있게 암호화(X25519 키 교환 + ChaCha20-Poly1305)되어 있어 중계 서버는 내용을 볼 수 없고, 아무것도 저장하지 않습니다.
- Cloudflare의 개인정보 처리는 https://www.cloudflare.com/privacypolicy/ 를 따릅니다.
- "상대에게 내 IP 숨기기" 설정을 켜면 항상 중계 서버를 거쳐 상대 기기에 IP 주소가 드러나지 않습니다.

## 4. 같은 네트워크 방식
- 코드를 만든 기기가 같은 Wi-Fi(또는 핫스팟) 안에서만 접속을 받습니다. 인터넷 쪽에서의 접속은 거절합니다.
- 기기마다 만들어지는 보안 인증서는 기기 안에만 저장되며 백업 대상에서 제외됩니다.

## 5. 권한
- 카메라: 상대 기기의 QR 코드를 찍을 때만 사용합니다. 사진을 저장하거나 전송하지 않습니다.
- 인터넷·네트워크 상태: 기기 간 연결에 사용합니다.

## 6. 아동
- 앱은 아동을 대상으로 하지 않으며, 아동의 개인정보를 수집하지 않습니다.

## 7. 문의
- 이메일: (개발자 이메일을 적어 주세요)

---

# Privacy Policy (English)

P2P Share transfers files and text directly between devices. The app does not collect or store personal information.

- No account, no ads, no analytics, no tracking. We do not collect names, emails, phone numbers, location or contacts.
- Files and text go only to the device you connect to, always encrypted (WebRTC DTLS or TLS), and are never stored on our servers.
- To pair devices with a 6-digit code, the app uses a relay service hosted on Cloudflare. While connecting, it processes the code, the device name you chose and network information (such as IP addresses) needed to establish the connection. This information is not retained after the connection. If a direct connection is not possible, data passes through a relay hosted on Cloudflare. It is end-to-end encrypted between the two devices (X25519 key exchange + ChaCha20-Poly1305), so the relay cannot read it, and nothing is stored.
- Camera is used only to scan QR codes; images are not stored or sent.
- Contact: (developer email)
