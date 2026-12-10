# Keymodam (키모담) — Password & OTP Manager

Formerly Secure Vault / 기존 Secure Vault의 새 이름입니다. v1.0.4부터 Keymodam으로 표시됩니다. 기존 설치형 사용자는 재설치 없이 업데이트하며, 기존 웹스토어 등록 항목의 업데이트는 동일한 확장 프로그램 ID를 유지합니다.

웹사이트 로그인 정보와 TOTP를 로컬 암호화 보관함에서 관리하는 개인 개발자의 무료 도구입니다. 모든 사이트 호환성이나 완벽한 보안·복구를 보장하지 않습니다. / A free tool by an independent developer for managing website credentials and TOTP in a locally encrypted vault. Universal compatibility, complete security and recovery are not guaranteed.

## 다운로드 / Download

- [최신 Windows Preview 릴리스 / Latest Windows preview release](https://github.com/kimyoungwoo1/Secure_Vault_Releases/releases/latest)
- [전체 버전 및 변경 이력 / All releases](https://github.com/kimyoungwoo1/Secure_Vault_Releases/releases)
- Chrome 웹 스토어: 공식 게시가 확인된 후 등록 링크를 제공합니다. / Store link will be added after publication is verified.
- [개인정보처리방침 / Privacy Policy](PRIVACY.md)
- [무료 이용약관 및 안전 사용 안내 / Free Software Terms and Safe-use Guidance](TERMS.md)

> Preview: use synthetic/test accounts until installation, update, multi-device sync and security validation are complete. Windows installer is not Authenticode signed. Do not bypass company policy or Windows security warnings. RSA-signed update metadata is not an OS code-signing certificate.

## 설치 / Installation (Windows 10/11)

1. 위 릴리스에서 실제 게시된 `Keymodam-Setup.exe` (기존 `SecureVault-Setup.exe` 링크도 유지)를 확인하고 내려받습니다. / Obtain the actual published setup asset from the release page.
2. 설치 출처와 보안 경고를 확인합니다. / Verify the source and security warnings.
3. v0.1.62 이후 설치 콘솔의 1단계에서 Chrome 프로필을 선택하고 주소창에 복사된 `chrome://extensions/`를 붙여넣습니다. 관리 페이지가 열리면 콘솔에서 Enter를 눌러 등록용 폴더 경로를 복사합니다. 개발자 모드 → 압축해제된 확장 프로그램 로드 → 폴더 선택 창에서 복사된 경로를 붙여넣습니다. 이전 버전에서는 주소를 직접 입력하세요. / From v0.1.62, paste the copied management URL into the chosen Chrome profile, return to the setup console and press Enter to copy the registration folder (`%LOCALAPPDATA%\SecureVault\extension-sync`), then use Developer mode → Load unpacked. For older versions, enter the management URL manually.
4. 확장 프로그램을 열고 마스터 비밀번호를 설정하거나 기존 암호화 백업을 복원합니다. / Create your master password or restore an encrypted backup.
5. 가져오기, 동기화, 자동 채우기 권한은 필요한 경우에만 설정합니다. / Import, sync and site permissions are optional.

## 최초 자동 채우기 권한 설정 / First-run autofill permission setup (v0.1.60+)

최초 Chrome 확장 프로그램 등록 후 권한 안내 창이 열립니다. 저장된 사이트만 허용하거나, 앞으로 추가하는 사이트까지 자동 적용할 모든 HTTPS 권한을 선택할 수 있습니다. Chrome의 권한 요청에서 직접 승인해야 하며, 나중에 설정해도 됩니다. 기존 사용자는 새 버전에서 보관함을 열 때 안내를 받을 수 있습니다. 권한을 다시 설정하려면 환경설정 → 인라인 자동 채우기 → 권한 설정 다시 열기를 사용하세요. 아이콘 표시에는 저장된 HTTPS URL 일치와 잠금 해제 세션이 필요하며, 시크릿 모드는 Chrome에서 별도로 허용해야 합니다.

After first registration, select saved-site-only access or optional all-HTTPS access for future saved sites. Approve the Chrome consent prompt or skip. Reopen the permission setup in Settings. Exact HTTPS matching and session safeguards remain in effect.

## 일반 계정 CSV 일괄 등록 / Bulk account CSV import (v0.1.59+)

보관함 → CSV 등록 또는 관리 → 계정 CSV 일괄 등록에서 CSV 양식을 다운로드하거나 기존 CSV를 선택합니다. / Use Vault → Import CSV or Manage → Bulk CSV account import.

```csv
name,url,username,password,otp,folder,note,favorite
Example,https://example.test,demo,example-password,,Work,,0
```

- 한글 및 영문 헤더를 지원합니다. 예: 항목명, URL, 아이디, 비밀번호, OTP 비밀키, 폴더, 메모, 즐겨찾기.
- ID, 비밀번호, OTP 설정 키 중 하나 이상이 필요합니다. 최대 1,000개 / 5 MB. Excel에서는 CSV UTF-8로 저장하세요. / At least one ID, password or OTP setup key per row. Max 1,000 rows / 5 MB.
- 미리보기에서 선택한 항목만 등록합니다. 기존 비밀번호는 덮어쓰지 않으며 중복 항목은 제외합니다. / Only selected entries are saved. Existing passwords are not overwritten.
- CSV에는 평문 인증 정보가 있을 수 있으므로 공유하지 말고 안전하게 보관하거나 삭제하세요. / CSV may contain plaintext credentials. Keep it private.

## 업데이트 및 데이터 이전 / Updating and migration

- v1.0.4: Keymodam is a brand change, not a new vault. Keep the existing registered extension and update normally. For older path-derived installations and transfers between Windows and Web Store builds, follow the encrypted backup migration guidance below.

- Preview and Web Store builds are distinct extension identities. Export an encrypted backup in the source build, restore in the target build and verify account count and test OTPs before removing the source.
- The Windows updater checks signed release metadata and the archive digest. The Web Store build uses Chrome updates and does not include the native updater.
- Successful reload requires unlocking again. Keep a separate encrypted backup. A lost master password cannot be recovered by the developer.
- Chrome sync is optional; do not assume that switching it off deletes copies on other devices. Disable sync on other devices before deleting remote data.
- Never send credentials, OTP secrets, master passwords or backups in public issues or support messages.

## 문의 / Contact

Use the publisher contact shown in the official Web Store listing when available. Report security issues privately through GitHub's repository security reporting feature if enabled; do not post exploit details or vault contents publicly.
