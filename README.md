# Secure Vault — Password & OTP Manager

웹사이트 로그인 정보와 TOTP를 로컬 암호화 보관함에서 관리합니다. / Manage website credentials and TOTP in a locally encrypted vault.

## 다운로드 / Download

- [최신 Windows Preview 릴리스 / Latest Windows preview release](https://github.com/kimyoungwoo1/Secure_Vault_Releases/releases/latest)
- [전체 버전 및 변경 이력 / All releases](https://github.com/kimyoungwoo1/Secure_Vault_Releases/releases)
- Chrome 웹 스토어: 공식 게시가 확인된 후 등록 링크를 제공합니다. / Store link will be added after publication is verified.
- [개인정보처리방침 / Privacy Policy](PRIVACY.md)

> Preview: use synthetic/test accounts until installation, update, multi-device sync and security validation are complete. Windows installer is not Authenticode signed. Do not bypass company policy or Windows security warnings. RSA-signed update metadata is not an OS code-signing certificate.

## 설치 / Installation (Windows 10/11)

1. 위 릴리스에서 실제 게시된 `SecureVault-Setup.exe`를 확인하고 내려받습니다. / Obtain the actual published setup asset from the release page.
2. 설치 출처와 보안 경고를 확인합니다. / Verify the source and security warnings.
3. 설치 후 열린 `chrome://extensions`에서 개발자 모드 → 압축해제된 확장 프로그램 로드 → 안내된 경로를 선택합니다. / Enable Developer mode, Load unpacked, choose the setup's displayed path (`%LOCALAPPDATA%\SecureVault\extension-sync`).
4. 확장 프로그램을 열고 마스터 비밀번호를 설정하거나 기존 암호화 백업을 복원합니다. / Create your master password or restore an encrypted backup.
5. 가져오기, 동기화, 자동 채우기 권한은 필요한 경우에만 설정합니다. / Import, sync and site permissions are optional.

## 업데이트 및 데이터 이전 / Updating and migration

- Preview and Web Store builds are distinct extension identities. Export an encrypted backup in the source build, restore in the target build and verify account count and test OTPs before removing the source.
- The Windows updater checks signed release metadata and the archive digest. The Web Store build uses Chrome updates and does not include the native updater.
- Successful reload requires unlocking again. Keep a separate encrypted backup. A lost master password cannot be recovered by the developer.
- Chrome sync is optional; do not assume that switching it off deletes copies on other devices. Disable sync on other devices before deleting remote data.
- Never send credentials, OTP secrets, master passwords or backups in public issues or support messages.

## 문의 / Contact

Use the publisher contact shown in the official Web Store listing when available. Report security issues privately through GitHub's repository security reporting feature if enabled; do not post exploit details or vault contents publicly.
