# Keymodam (키모담) 개인정보처리방침 / Privacy Policy

기존 Secure Vault의 새 제품명입니다. / Keymodam is the new name of Secure Vault.

**시행일 / Effective date:** 2026-12-03  
**최종 개정일 / Last updated:** 2026-12-10  
**제품명 변경 안내 / Brand notice:** 2026-12-09  
**적용 대상 / Scope:** Keymodam (기존 Secure Vault) Chrome 웹 스토어 버전 v0.1.51 및 후속 버전 (아래 버전별 추가 안내 참조)  
**운영자 / Publisher:** Keymodam 개인 개발자

본 프로그램은 개인 개발자가 무료로 제공하는 도구입니다. 별도 유료 구독이나 결제 기능을 제공하지 않습니다. 이용 조건과 보안상 한계는 [이용약관 및 안전 사용 안내](TERMS.md)를 참조하십시오.

This is a free tool provided by an independent developer, without a paid subscription or payment feature. See the [Terms and safe-use guidance](TERMS.md).

## 한국어

### 1. 처리 목적 및 정보 항목

Keymodam는 웹사이트 로그인 정보 및 시간 기반 일회용 비밀번호(TOTP)를 암호화된 보관함에서 관리하는 브라우저 확장 프로그램입니다. 다음 정보는 사용자가 요청한 인증 정보 관리 기능을 제공하는 데 필요한 범위에서 처리합니다.

- 사용자가 직접 입력하거나 가져오는 계정 이름, 로그인 ID, 이메일 주소, 비밀번호, 웹사이트 URL, OTP 비밀 키 및 관련 설정, 폴더, 즐겨찾기, 메모 등 보관함 정보.
- 보관함을 보호하기 위해 사용자가 입력하는 마스터 비밀번호 및 잠금 해제에 필요한 암호화 키 자료.
- 현재 또는 열린 탭의 웹사이트 주소 및 탭 상태: 저장된 계정과 사이트를 비교하고 일치하는 계정과 배지를 표시하기 위한 용도입니다. 별도의 방문 기록 데이터베이스나 광고용 탐색 이력을 구축하지 않습니다.
- 사용자가 접근을 명시적으로 허용한 HTTPS 사이트에서 제출한 로그인·비밀번호 변경 양식의 관련 입력값: 새로운 로그인 정보 또는 변경된 비밀번호를 저장할지 검토하기 위한 용도입니다. 검토 대기 정보는 암호화하여 임시 세션 저장소에 두고, 사용자 승인 후에만 보관함에 반영합니다.
- 사용자가 선택한 백업 파일, 붙여넣은 데이터, QR 코드 이미지, 화면 캡처 및 클립보드 내용: 가져오기, OTP 등록, 복사 및 클립보드 자동 삭제 기능에 필요한 경우에만 처리합니다.

### 2. 저장 및 보호 방법

보관함 데이터는 사용자 기기에서 PBKDF2-SHA-256(600,000회 반복)으로 마스터 비밀번호에서 유도한 키와 AES-256-GCM을 사용하여 암호화한 뒤 Chrome 확장 프로그램의 로컬 저장소에 저장합니다. 마스터 비밀번호 자체를 보관함에 저장하거나 개발자 서버로 전송하지 않습니다.

잠금 해제 상태에서는 기능 제공을 위해 데이터가 기기 메모리에서 복호화됩니다. 세션 유지 기능을 사용하는 경우 잠금 해제에 필요한 키 자료를 Chrome의 확장 프로그램 세션 저장소에 임시 보관합니다. 잠금 및 세션 만료 시 세션 키 자료를 제거하는 기능을 제공합니다. 테마, 잠금 시간, 허용 사이트 목록 및 일부 운영 메타데이터 등 보관함 외부 설정은 암호화된 보관함과 별도로 저장될 수 있습니다.

### 3. Chrome 동기화 및 외부 제공

사용자가 동기화를 설정하거나 직접 동기화를 요청하면 Chrome의 확장 프로그램 동기화 저장소(chrome.storage.sync)를 이용합니다. 동기화 대상은 암호화된 보관함 스냅샷과 그 무결성 및 동기화 상태를 관리하기 위한 메타데이터(버전, 수정 시각, 리비전, 해시, 인증 태그 등)입니다. 마스터 비밀번호, 평문 비밀번호, 평문 OTP 비밀 키 및 잠금 해제 세션 키 자료는 동기화 대상으로 전송하지 않습니다.

Chrome 동기화가 활성화되어 있으면 Google이 제공하는 동기화 서비스를 통해 해당 데이터가 다른 기기로 전송·저장될 수 있습니다. Google의 서비스 운영 및 데이터 처리에는 [Google 개인정보처리방침](https://policies.google.com/privacy?hl=ko)이 적용됩니다. 동기화하지 않고 로컬 보관함만 사용할 수도 있습니다.

개발자는 별도의 인증 정보 수집 서버를 운영하지 않으며 웹 스토어 버전은 광고, 분석 추적 또는 GitHub 버전 조회 기능을 포함하지 않습니다. 보관함의 인증 정보를 개발자에게 자동 전송하지 않습니다. 로그인 자동 채우기는 사용자가 요청한 대상 웹사이트의 관련 입력란에 인증 정보를 제공하는 기능이며, 해당 웹사이트에서 제출된 정보는 그 사이트의 정책에 따릅니다. 사용자가 내보낸 백업 파일이나 복사한 값의 이후 사용 및 공유는 사용자의 선택에 따릅니다.

### 4. 권한 및 사용자 선택

- storage: 암호화 보관함, 설정, 임시 세션 및 동기화 데이터 관리.
- alarms: 자동 잠금 세션 및 인증 정보 검토 대기 상태 만료 등 관련 작업 관리.
- activeTab, tabs: 현재 사이트 확인, 계정 일치 여부 및 배지 표시, 사용자가 요청한 QR 화면 캡처.
- scripting: 로그인 및 OTP 자동 채우기, 사용자가 허용한 사이트의 로그인·비밀번호 변경 양식 감지.
- 선택적 HTTPS 사이트 접근 권한: 사용자가 허용한 사이트에서만 로그인·비밀번호 변경 감지 기능 수행.
- notifications: 인증 정보 저장 여부를 검토하도록 알림 표시.
- clipboardRead, clipboardWrite, offscreen: QR 이미지 읽기, 인증 정보 복사, 사용자가 설정한 클립보드 자동 삭제 수행. 자동 삭제는 가능한 경우 기존에 복사한 값과 동일한지 확인한 뒤 수행하며 운영체제의 클립보드 기록이나 외부 클립보드 관리 프로그램까지 삭제하지는 않습니다.

사용자는 환경설정 또는 Chrome의 확장 프로그램 설정에서 선택적 기능 및 권한을 변경하거나 해제할 수 있습니다. QR 코드 인식과 백업 가져오기는 기기에서 처리합니다.

### 5. 보유 기간, 삭제 및 사용자 권리

로컬 보관함은 사용자가 항목을 수정·삭제하거나 확장 프로그램을 제거하기 전까지 해당 Chrome 프로필에 보관됩니다. 사용자는 보관함에서 자신의 정보를 열람, 수정, 삭제하고 암호화 백업으로 내보낼 수 있습니다. 복구, 압축, 비밀번호 변경 및 동기화 충돌 해결을 위해 이전 암호화 사본 또는 체크포인트가 로컬에 남을 수 있습니다.

동기화를 끄면 자동 동기화가 중지되지만 이미 동기화된 데이터나 다른 기기의 사본까지 즉시 삭제되는 것은 아닙니다. 동기화 데이터를 완전히 제거하려는 경우 다른 기기의 동기화 상태와 Google 계정의 Chrome 동기화 데이터 관리 기능도 확인해야 합니다. 이전 버전에는 개별 확장 프로그램의 원격 동기화 데이터 전체를 삭제하는 별도 기능이 없었으나, 해당 기능이 포함된 후속 버전에서는 아래 v0.1.58 추가 안내를 참조하십시오. 전체 Chrome 동기화 데이터 삭제는 다른 Chrome 데이터에도 영향을 줄 수 있으므로 주의해야 합니다. 사용자가 직접 내보낸 백업 파일도 별도로 삭제해야 합니다.

개발자는 사용자의 마스터 비밀번호나 보관함을 별도로 보유하지 않으므로 분실한 마스터 비밀번호를 재설정하여 기존 암호화 보관함을 복호화할 수 없습니다. 보관함 관리 또는 개인정보 관련 문의는 아래 연락처를 이용할 수 있습니다.

### 6. 제한적 사용 및 제3자 판매 금지

사용자 정보는 공개된 전용 목적인 인증 정보 관리에 필요한 범위에서만 사용합니다. 사용자 데이터를 판매하거나 광고 목적, 데이터 중개, 신용도 평가 또는 대출 목적으로 이용·제공하지 않습니다. 개발자는 보관함을 임의로 열람하지 않습니다. 적용 법령상 요구되거나 Chrome 웹 스토어 정책에서 허용하는 경우를 제외하고 공개된 목적 외의 제3자 제공을 하지 않습니다.

Keymodam가 Google API로부터 받은 정보를 사용하는 방식은 [Chrome 웹 스토어 사용자 데이터 정책 및 Limited Use 요구사항](https://developer.chrome.com/docs/webstore/program-policies/limited-use)을 준수합니다.

### 7. 문의 및 방침 변경

개인정보 처리 관련 문의는 Chrome 웹 스토어 Keymodam 등록 페이지에 표시되는 게시자의 연락처 이메일로 접수할 수 있습니다. 문의 시 마스터 비밀번호, 실제 로그인 비밀번호, OTP 비밀 키 또는 보관함 백업을 보내지 마십시오.

기능이나 데이터 처리 방식이 변경되면 본 문서의 내용 및 시행일을 갱신하고, 필요한 경우 확장 프로그램 및 스토어의 공개 정보를 통해 안내합니다.

---

## English

### 1. Purpose and data handled

Keymodam is a browser extension for managing website login credentials and time-based one-time passwords (TOTP) in an encrypted vault. It processes information necessary for this purpose: user-provided account names, usernames, email addresses, passwords, website URLs, TOTP secrets and settings, folders, favorites and notes; the master password and key material needed to unlock the vault; current/open tab URLs and tab state for account matching and badges; submitted login or password-change form values on HTTPS sites explicitly authorized by the user; and user-selected backup files, pasted data, QR images, screenshots and clipboard contents when required by the requested feature.

The extension does not maintain a separate browsing-history database for advertising or tracking. Detected login/password-change candidates are temporarily stored in encrypted session storage for review and are added to the vault only after user approval.

### 2. Local storage and security

Vault data is encrypted on the user's device using AES-256-GCM with a key derived from the master password through PBKDF2-SHA-256 (600,000 iterations), then stored in Chrome extension local storage. The master password itself is not stored in the vault or sent to a developer server.

When unlocked, vault data is decrypted in device memory. If session persistence is enabled, necessary key material is temporarily held in Chrome extension session storage and removed on lock or session expiration. Settings such as theme, lock duration, approved sites and certain operational metadata may be stored separately from the encrypted vault.

### 3. Synchronization and sharing

When the user enables or requests synchronization, Keymodam uses Chrome extension sync storage (chrome.storage.sync). It stores encrypted vault snapshots and operational metadata necessary to verify integrity and synchronize revisions, including timestamps, hashes and authentication tags. Master passwords, plaintext credentials, plaintext TOTP secrets and session decryption keys are not sent to sync storage.

When Chrome synchronization is enabled, Google may store and transfer these encrypted snapshots and metadata between devices. Google's processing is subject to the [Google Privacy Policy](https://policies.google.com/privacy). Users may choose local-only operation.

The developer does not operate a separate credential collection server. The Web Store build has no advertising, analytics tracking or GitHub release-check feature. It does not automatically send vault credentials to the developer. User-requested autofill provides credentials to the intended website's fields; information submitted to that website is subject to its own policies. Users control the subsequent handling of exported backups and copied values.

### 4. Permissions and choices

Storage supports vaults, preferences, sessions and sync. Alarms support session and review expiration. ActiveTab and tabs support site matching, badges and requested QR capture. Scripting provides autofill and authorized login/password-change detection. Optional HTTPS host access is requested for user-authorized sites. Notifications allow users to review detected credentials. Clipboard and offscreen permissions support QR image reading, copying and optional clipboard clearing. Clipboard cleanup is best-effort and does not erase operating-system clipboard history or third-party clipboard managers.

Users can disable optional features or revoke permissions in extension or Chrome settings. QR recognition and backup import take place on the device.

### 5. Retention, deletion and access

The local vault remains in the Chrome profile until the user edits/deletes entries or removes the extension. Users can view, modify, delete and export their credentials. Encrypted recovery copies and synchronization checkpoints may remain locally for recovery, compression, rekeying and conflict resolution.

Disabling automatic sync does not immediately erase previously synced data or other device copies. For complete removal, users should also review other devices and their Google account's Chrome sync data controls. Earlier versions did not provide a dedicated purge of remote extension sync data; see the v0.1.58 notice below for builds that include targeted deletion. Clearing all Chrome sync data may affect other Chrome data. Exported backup files must be deleted separately by the user.

The developer does not hold a recovery copy of the master password or vault and cannot decrypt the vault after loss of its master password.

### 6. Limited Use

User data is used only for the disclosed credential-management purpose. It is not sold or used for advertising, data brokerage, credit assessment or lending. The developer does not access users' vaults. Data is not transferred for unrelated purposes except where required by applicable law or permitted under the Chrome Web Store policies.

Keymodam's use of information received from Google APIs complies with the [Chrome Web Store User Data Policy, including the Limited Use requirements](https://developer.chrome.com/docs/webstore/program-policies/limited-use).

### 7. Contact and changes

For privacy inquiries, use the publisher contact email displayed on the Keymodam Chrome Web Store listing. Never send master passwords, actual login passwords, TOTP secrets or vault backup files in support requests.

This policy and its effective date will be updated when relevant features or data handling change, with additional in-product or store disclosures as needed.


---

## v0.1.58 이후 기능에 관한 추가 안내 / Additional notice for v0.1.58 and later

아래 내용은 해당 기능이 포함된 버전을 사용하기 시작할 때 적용됩니다. 아직 심사 중이거나 설치되지 않은 버전에 이 기능이 포함되어 있다는 뜻은 아닙니다.

- 사용자가 허용한 HTTPS 사이트의 로그인·비밀번호·OTP 입력 필드를 기기 내에서 인식하여 인라인 선택 목록을 표시합니다. 계정을 직접 선택해야 인증 정보를 채웁니다. 잠금 상태에서 명시적으로 허용한 사이트에는 계정명·ID·비밀번호·OTP 없이 잠금 해제 안내만 표시할 수 있습니다. Chrome에서 시크릿 모드 접근을 허용한 경우에도 동일한 검증을 적용합니다.
- 사용자가 명시적으로 허용한 사이트의 새 비밀번호 입력창에서 확장 프로그램 생성기를 열 수 있습니다. 생성한 비밀번호를 자동으로 웹사이트나 개발자 서버로 보내지 않습니다.
- 정렬을 위해 계정 생성·수정 시각을 암호화된 보관함에 포함할 수 있습니다. 최근 사용 정렬을 위해 성공한 자동 채우기의 불투명한 내부 계정 ID 및 시각을 로컬에 최대 1,000개 기록합니다. 이 기록은 Chrome 동기화나 개발자 서버로 보내지 않으며 방문 URL 또는 인증 정보 원문을 저장하지 않습니다. 이 기록은 설정에서 비활성화하거나 삭제할 수 있습니다. 시크릿 모드에서 확장 프로그램 사용을 허용한 경우에도 기록이 남을 수 있습니다. 마지막 백업 다운로드 요청과 동기화 성공 시각, 화면 언어·정렬 등의 설정도 로컬에 저장합니다.
- 환경설정에서 마스터 비밀번호를 재확인한 후 Keymodam의 Chrome 동기화 항목만 삭제할 수 있습니다. 현재 기기의 보관함은 유지합니다. 다른 기기의 자동 동기화를 먼저 끄고 백업해야 하며, 삭제 전파·다른 기기의 사본·이전에 내보낸 파일까지 즉시 지워진다는 보장은 없습니다.
- GitHub 배포판은 Windows 업데이트 도우미와 고정 GitHub 릴리스 조회를 사용하며, 버전·서명 검증·설치 진행 상태만 전달합니다. Chrome 웹 스토어 빌드에는 이 도우미, Native Messaging 권한 및 GitHub 버전 조회가 포함되지 않습니다.

These additions apply only when the installed version includes the corresponding features.

- On authorized HTTPS pages, login/password/OTP inputs are recognized locally to display an inline account chooser. Filling requires user selection. Locked vaults may show a generic unlock hint on explicitly approved sites, with no account names, usernames, passwords or OTPs. The same protections apply to Chrome-authorized incognito browsing.
- On explicitly authorized sites, users can open the extension password generator from a new-password field. Generated passwords are not automatically sent to websites or developer servers.
- Account creation/edit timestamps may be included in the encrypted vault. Successful autofill may record up to 1,000 opaque internal account IDs and timestamps in local storage for recent-use sorting. This history does not contain visited URLs or plaintext credentials and is not synced or transmitted to the developer. Users can disable or clear this history in settings. History can also be recorded if the extension is enabled in incognito mode. Backup download-request times, last successful sync time, language and sorting preferences are also stored locally.
- After fresh master-password confirmation, users may delete only Keymodam's Chrome sync entries while retaining the local vault. Disable automatic sync on all other devices and back up first. Deletion propagation, copies on other devices and exported backup files are not guaranteed to be erased immediately.
- The GitHub distribution uses a Windows update helper and fixed GitHub release lookup; the bridge handles version, verification and install progress, not vault data. The Web Store build excludes that helper, Native Messaging permission and GitHub version checks.

The original Limited Use commitment continues to apply.


## v0.1.64 연속 자동 채우기 / Continued autofill

사용자가 인라인 목록에서 계정을 직접 선택하여 ID 채우기를 완료한 경우, 해당 선택을 같은 활성 탭과 정확히 일치하는 HTTPS 출처에 한해 최대 90초 동안 메모리에만 유지할 수 있습니다. 이후 안전한 빈 비밀번호 및 TOTP 입력 필드를 각각 한 번 채웁니다. 자동 제출은 하지 않습니다. 이 기능은 설정에서 끌 수 있으며, 잠금, 사이트 권한 취소, 탭 변경, 다른 출처로 이동 또는 수동 입력 시 연속 채우기를 종료합니다. 선택 상태에 평문 비밀번호나 OTP 값을 보관하지 않으며, 개발자 서버로 전송하거나 동기화하지 않습니다. 이 안내는 해당 기능이 포함된 버전에 한합니다.

After a user explicitly selects an account and fills its ID, the extension may retain that selection in memory for up to 90 seconds, scoped to the same active tab and exact HTTPS origin. It may fill an eligible empty password and TOTP field once each, without submitting the form. Users can disable this feature in settings. Locking, revocation, switching tabs, navigating to another origin, or manual field input ends continuation. The continuation state does not store plaintext passwords or OTP codes and is not synced or sent to the developer. This notice applies only to builds containing the feature.


## v0.1.65 연속 자동 채우기 개선 / Continued autofill improvements

사용자가 허용된 사이트의 ID 입력창에 직접 입력한 후 클릭, Tab 또는 Enter로 진행할 때, 입력된 ID를 같은 HTTPS 출처의 저장 계정과 기기 내부에서 정확히 비교할 수 있습니다. 일치하는 계정이 하나일 때만 기존 연속 자동 채우기 기능을 시작합니다. ID 비교값은 개발자 서버에 보내거나 동기화하지 않으며, 연속 채우기 상태는 메모리에만 유지됩니다. 기존 잠금, 사이트 접근 권한, 유효 시간과 자동 제출 금지 조건은 그대로 적용됩니다.

After a trusted username edit followed by a user click, Tab or Enter, the entered username may be compared locally with saved accounts for the exact HTTPS origin. Continuation starts only for one exact match. The comparison value is not sent to the developer or synced; continuation state remains in memory. Existing lock, site permission, time limit and no-submit safeguards apply.

---

## 1.0.0 및 해당 기능이 포함된 버전 / Version 1.0.0 and builds containing these features

**추가 안내일 / Notice date: 2026-12-09.** 이 안내는 아래 기능이 포함된 버전을 설치하여 사용할 때 적용됩니다. 스토어 심사 또는 공개가 완료되었다는 뜻은 아닙니다.

- 연속 자동 채우기 상태는 짧은 유효 시간 동안 확장 프로그램 메모리 및 Chrome 세션 저장소에 유지될 수 있습니다. 같은 활성 탭과 정확한 HTTPS 출처에 한정하며, 선택된 내부 계정 ID와 만료·진행 상태 등 필요한 정보만 유지합니다. 평문 비밀번호나 OTP 코드는 이 상태에 저장하지 않습니다.
- 자동 채우기 진단은 입력값을 채우거나 양식을 제출하지 않고 현재 사이트의 안전한 필드 및 실행 가능 여부를 확인할 수 있습니다. 최근 채우기 진단은 고정된 결과 코드와 시각만 최대 30건 로컬에 저장합니다. URL, 계정명, 계정 ID, 입력값, 비밀번호, OTP, 원문 오류 메시지는 이 기록에 포함하지 않습니다. 사용자는 진단 이력을 삭제하거나 진단 파일로 직접 내보낼 수 있습니다. 진단 정보는 개발자 서버 또는 Chrome 동기화 저장소로 자동 전송하지 않으며 시크릿 모드 사용 시에도 로컬 진단이 남을 수 있습니다.
- 프로그램 진단은 서비스 워커 응답, 저장소 사용량, 시크릿 모드 허용 여부, 버전, 동기화 및 로컬 백업 상태를 확인합니다. 내보낸 진단 파일에는 정해진 상태 코드와 시각 등 제한된 진단 정보만 포함합니다. 사용자가 직접 공유하는 경우를 제외하고 개발자에게 전송하지 않습니다.
- 중요 계정의 민감 작업 성공 이력은 별도의 AES-GCM 암호화 로컬 기록으로 최대 100건, 최대 30일 범위에서 관리됩니다. 비밀번호 또는 OTP 값은 기록하지 않으며 동기화하지 않습니다. 자동 로컬 복구는 사용자가 켠 경우에만 암호화된 사본을 설정한 간격 및 개수에 따라 저장합니다. 동기화 충돌을 해결하기 전 양쪽 암호화 원본을 로컬에 보존하고 사용자가 재인증한 뒤 내보낼 수 있습니다. 이전 백업이나 내보낸 파일은 별도로 관리해야 합니다.
- 웹 스토어판과 기존 설치형 배포판의 확장 프로그램 ID가 다르면 Chrome 저장소와 동기화 데이터가 별도로 관리됩니다. 사용자가 암호화 백업으로 이전할 수 있으며 기존 설치형을 삭제할 필요는 없습니다. 웹 스토어판은 Chrome의 업데이트 기능을 사용하고 개발자 업데이트 도우미 및 GitHub 버전 조회를 포함하지 않습니다.

These additions apply when a build containing the corresponding features is installed and used, not as a claim that Web Store review or publication has been completed.

- Short-lived continuation state may be retained in extension memory and Chrome session storage. It is scoped to the same active tab and exact HTTPS origin, and contains necessary state such as the opaque selected account ID, expiration and progress. Plaintext passwords and OTP codes are not stored in this state.
- Read-only autofill diagnostics inspect eligible fields and execution availability without filling or submitting values. Up to 30 recent diagnostic entries containing only fixed result codes and timestamps are stored locally. This history excludes URLs, account names and IDs, input values, passwords, OTPs and raw error messages. Users may clear this history or explicitly export a diagnostic file. It is not automatically sent to the developer or Chrome sync storage, and local diagnostics may remain when incognito access is enabled.
- Program diagnostics inspect service-worker response, storage usage, incognito permission, version, synchronization and local backup status. Exported diagnostic files contain limited diagnostic information such as allowlisted status codes and timestamps. They are not sent to the developer unless the user explicitly shares them.
- Successful sensitive actions on protected accounts may be recorded in a separate AES-GCM-encrypted local history, bounded to 100 entries and a 30-day window. Password and OTP values are excluded; the history is not synced. Optional automatic local recovery saves encrypted copies according to the user's configured interval and retention count. Conflict resolution preserves both encrypted originals locally for user-authorized export after reauthentication. Earlier backups and exported files must be managed separately.
- Different extension IDs for Web Store and standalone installations have separate Chrome storage and sync data. Users can migrate with an encrypted backup without uninstalling the standalone extension first. The Web Store build uses Chrome's update mechanism and excludes the developer update helper and GitHub version checks.

The existing Limited Use commitment continues to apply.


## 1.0.4 제품명 변경 / Version 1.0.4 brand change

Secure Vault에서 Keymodam으로 제품명과 아이콘이 변경됩니다. 기존 웹 스토어 등록 항목을 업데이트하는 경우 동일한 확장 프로그램 ID와 기존 저장소를 유지합니다. 이번 변경으로 개인정보 수집 목적, 처리 항목, 보유 기간, 암호화 방식, 동기화 범위 또는 권한이 추가되거나 변경되지 않습니다. 웹 스토어 패키지는 기존과 같이 GitHub 업데이트 코드 및 Windows Native Messaging 도우미를 포함하지 않습니다. 본 방침은 이전 Secure Vault 버전에도 계속 적용됩니다.

The product name and icon change from Secure Vault to Keymodam. Updating the existing Chrome Web Store item retains its extension ID and storage. This branding change does not add or change data collection purposes, data categories, retention, encryption, synchronization scope or permissions. The Web Store package continues to exclude GitHub update code and the Windows native messaging companion. This policy continues to apply to earlier Secure Vault versions.


---

## 1.0.13 및 해당 기능이 포함된 버전 / Version 1.0.13 and builds containing these features

**안내일 / Notice date: 2026-12-10**

- 사용자가 허용한 HTTPS 사이트의 활성 탭에서 비밀번호 변경 양식의 필드 속성, 라벨, 제출 버튼, 관련 계정 ID 및 입력값을 기기 내부에서 처리합니다. 변경 대상 계정은 동일 출처와 저장된 비밀번호 또는 식별 가능한 계정 ID를 비교하여 판단합니다. 계정 식별이 불확실한 경우 저장 제안을 하지 않을 수 있습니다.
- 사용자가 신규 비밀번호 입력란에서 저장 계정을 직접 선택하면 같은 양식의 확인 입력란도 채울 수 있습니다. 자동으로 채운 확인 입력란은 신규 비밀번호 수정에 따라 갱신될 수 있습니다. 웹사이트에 양식을 자동 제출하지 않습니다.
- 변경 성공·실패 여부를 판단하기 위해 허용된 출처의 화면 상태와 관련 메시지를 기기 내에서 검사합니다. 일부 지원 사이트에서는 성공 메시지를 인식한 뒤 확인 체크박스 없이 저장 제안을 표시하지만, 사용자가 저장 버튼을 선택해야 보관함이 변경됩니다. 메시지 인식은 서버의 실제 성공이나 계정 소유권을 독립적으로 검증하는 기능이 아닙니다.
- 변경 후보의 새 비밀번호는 암호화된 세션 저장소에 최대 5분(또는 그 이전의 잠금 세션 만료 시점) 동안 보관될 수 있습니다. 기존 비밀번호 비교와 화면 메시지 검사는 기기 내부에서 수행하며 개발자 서버로 전송하지 않습니다.
- 자동 채우기 및 변경 감지는 모든 웹사이트에서 동일하게 동작하지 않습니다. 승인된 웹사이트가 입력값을 읽을 수 있고, 악성 웹사이트·확장 프로그램·기기 침해 또는 사용자 오입력 등의 위험이 존재합니다. 사용자에게 표시된 계정, 출처 및 변경 결과를 확인한 뒤 저장하십시오.

### 개인정보 문의 및 외부 서비스에 대한 보충 안내

개발자가 별도의 보관함 수집 서버를 운영하지 않는다는 설명은 Google Chrome 동기화, 웹 스토어, GitHub 배포 서비스 또는 사용자가 선택한 웹사이트에 의한 정보 처리가 없다는 뜻이 아닙니다. 해당 외부 서비스는 자체 정책에 따라 접속 기록 등 정보를 처리할 수 있으며, Chrome 동기화 데이터가 해외에서 처리될 가능성이 있습니다. 개발자는 Google의 실제 서버 소재지나 보유 기간을 독립적으로 확인하거나 통제하지 않습니다. 동기화가 필요하지 않으면 로컬 전용 사용을 선택하십시오.

사용자가 게시자 연락처를 통해 문의하는 경우 회신에 필요한 연락처 및 문의 내용이 개발자에게 전달될 수 있습니다. 문의 처리 및 보안 문제 대응에 필요한 범위로만 이용하고, 목적 달성 후 법령상 보존 의무나 분쟁 대응에 필요한 경우를 제외하고 지체 없이 삭제하는 것을 원칙으로 합니다. 해당 정보의 열람·정정·삭제 등 적용 법령상 권리 행사는 게시자 연락처로 요청할 수 있습니다. 보관함 자체는 개발자가 직접 조회·정정·삭제할 수 없으므로 확장 프로그램의 관리 기능을 이용하십시오. 만 14세 미만 사용자는 보호자와 함께 사용 여부를 판단하고 문의 시 필요한 법정대리인 절차를 따르십시오.

### English supplemental notice

- On authorized HTTPS sites in the active tab, password-change field attributes, labels, submission controls, relevant account identifiers and entered values may be processed locally. Account matching uses the exact origin and a stored password or identifiable account ID; ambiguous cases may be declined.
- When the user selects a saved account in a new-password field, an eligible confirmation field in the same form may also be filled and kept in sync with subsequent edits. Forms are not submitted automatically.
- The extension inspects page states and relevant messages locally to infer change outcomes. On certain supported sites, a recognized success message enables a save prompt without an extra checkbox. Saving still requires user approval. A page message is not independent verification of server-side success or account ownership.
- Encrypted password-change candidates may remain in session storage for up to five minutes or until the earlier session expiration. Old-password comparison and message inspection occur on the device, without transmission to a developer server.
- Compatibility and security are not guaranteed for every site. Authorized websites may read filled values. Malicious pages, extensions, compromised devices and user mistakes remain risks. Verify the origin, account and actual change result before saving.

The absence of a developer-operated vault collection server does not exclude processing by Google Chrome Sync, the Web Store, GitHub distribution services or destination websites under their own policies. Chrome Sync data may be processed internationally; the developer does not independently verify or control Google's server locations or retention. Local-only operation is available.

If you contact the publisher, your contact details and message may be received for support and security response. They are used only as needed for those purposes and should be deleted without undue delay when no longer needed, except where retention is required by law or necessary for resolving disputes. You may request access, correction or deletion of support information and exercise applicable privacy rights using the publisher contact. Manage vault data through the extension because the developer cannot directly access or alter it. Users under 14 should consult a parent or guardian and follow applicable guardian procedures for inquiries.

The Chrome Web Store User Data Policy and Limited Use commitment above continue to apply.


## 1.0.20 적용 안내 / Notice for version 1.0.20

보관함이 잠금 해제되어 있고 인라인 자동 채우기가 켜져 있으면, 사용자가 Chrome에서 접근을 허용한 HTTPS 사이트의 로그인 입력란에 저장된 계정이 없어도 아이콘을 표시할 수 있습니다. 이 경우 아이콘 표시용 입력란 구조와 화면 배치를 기기 내에서 검사하며, 아이콘을 클릭하면 등록된 계정이 없다는 안내만 표시합니다. 이 빈 상태 기능은 입력된 ID를 수집하거나 보관함 계정 목록을 페이지에 요청하지 않으며 인증 정보를 채우지 않습니다. 사용자가 별도로 허용한 비밀번호 생성기 및 로그인 저장 제안은 각 기능의 기존 설정과 보호 조건에 따라 동작합니다. 추가 브라우저 권한을 자동으로 요청하지 않습니다. 실제 자동 채우기는 등록된 HTTPS 출처와 일치하는 계정에서만 허용됩니다.

When the vault is unlocked and inline autofill is enabled, the extension may show an icon on login fields of HTTPS sites granted by the user in Chrome, even without a saved account. In this case, field structure and layout are inspected locally; clicking the icon displays only a no-saved-account notice. This empty-state feature does not collect typed usernames, request vault account choices for the page, or fill credentials. Separately enabled password generation and login save offers retain their existing settings and safeguards. No additional browser permissions are automatically requested. Credential autofill remains limited to exact saved HTTPS origins.


## 1.0.21 적용 안내 / Notice for version 1.0.21

등록된 계정이 없는 허용된 HTTPS 사이트에서 사용자가 인라인 메뉴의 '계정 추가하기'를 직접 선택하면, 현재 보이는 동일 로그인 양식의 ID와 비밀번호를 기기 내부에서 읽어 등록 확인 팝업으로 전달할 수 있습니다. 후보는 암호화된 세션 저장소에 최대 5분(또는 더 이른 세션 만료 시점) 동안 보관하며 사용자 확인 및 저장 전에는 보관함에 추가하지 않습니다. 취소해도 자동 저장 제안 제외 목록을 변경하지 않습니다. 로그인 성공을 독립적으로 검증하지 않으며 입력란이 불명확하거나 비어 있으면 자동 등록 후보를 만들지 않습니다. 개발자 서버로 전송하지 않으며 별도 권한을 요청하지 않습니다.

On an authorized HTTPS site without a saved account, explicitly selecting Add account from the inline menu may read the currently visible username and password in the same login form locally and pass them to an extension-owned registration review. The candidate is encrypted in session storage for up to five minutes or earlier session expiry; it is not added to the vault until user confirmation and saving. Canceling does not change the automatic save-offer exclusion list. Login success is not independently verified; empty or ambiguous fields do not create a candidate. No developer-server transmission or additional permission request is involved.


## 1.0.22 적용 안내 / Notice for version 1.0.22

인라인 메뉴의 '계정 추가하기'는 로그인 성공 후 자동 저장 제안과 분리된 일반 계정 편집 팝업을 엽니다. 안전하고 명확한 동일 출처 로그인 입력란의 값은 사용자 클릭 시에만 가져오며, 확인할 수 없는 값은 빈칸으로 표시합니다. 편집 창 전달용 후보는 암호화된 세션 저장소에 최대 1분 또는 세션 만료 시점까지 보관하고, 편집 창에서 한 번 읽은 후 삭제합니다. 사용자 저장 전에는 보관함을 변경하지 않습니다. 로그인 성공을 확인하거나 자동 제출하지 않습니다.

Add account opens the ordinary editable account form independently of login-success save offers. Only on explicit user selection may clearly identified, safe same-origin form values be imported; unavailable values remain blank. The encrypted session draft expires after at most one minute or earlier session expiry, and is removed once consumed by the editor. The vault is unchanged until the user saves. No login success verification or automatic submission is performed.
