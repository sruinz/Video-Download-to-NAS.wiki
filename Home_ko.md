# Video Download to NAS - 종합 위키

**한국어** | [English](Home)

> 이 문서는 VDTN(Video Download to NAS) 프로젝트의 모든 기능과 사용법을 설명하는 종합 가이드입니다.

## 📑 목차

1. [프로젝트 개요](#프로젝트-개요)
2. [핵심 기능](#핵심-기능)
3. [사용자 인증 및 권한](#사용자-인증-및-권한)
4. [비디오 다운로드](#비디오-다운로드)
5. [파일 관리](#파일-관리)
6. [파일 공유](#파일-공유)
7. [SSO 인증](#sso-인증)
8. [API 토큰 인증](#api-토큰-인증)
9. [텔레그램 봇 통합](#텔레그램-봇-통합)
10. [브라우저 확장 프로그램](#브라우저-확장-프로그램)
11. [업데이트 알림](#업데이트-알림)
12. [관리자 기능](#관리자-기능)
13. [설정 및 구성](#설정-및-구성)
14. [문제 해결](#문제-해결)
15. [API 문서](#api-문서)

---

## 프로젝트 개요

### 소개

Video Download to NAS(VDTN)는 yt-dlp 기반의 셀프 호스팅 미디어 아카이빙 도구입니다. 1000개 이상의 온라인 플랫폼에서 비디오, 오디오, 자막을 다운로드할 수 있으며, 아름다운 다크 테마 UI를 제공합니다.

### 주요 특징

- 🎥 **1000+ 사이트 지원**: YouTube, Vimeo, Twitch 등 다양한 플랫폼
- 🎨 **모던 UI**: 다크 테마 기반의 직관적인 인터페이스
- 🔐 **강력한 보안**: JWT 인증, SSO 통합, API 토큰
- 📱 **반응형 디자인**: 모바일, 태블릿, 데스크톱 지원
- 🤖 **텔레그램 봇**: 메신저에서 바로 다운로드
- 🔌 **확장 프로그램**: 브라우저에서 원클릭 다운로드
- 🌐 **다국어 지원**: 한국어, 영어
- 🐳 **Docker 배포**: 간편한 설치 및 관리

### 기술 스택

**Backend:**
- FastAPI (Python 3.9+)
- SQLAlchemy + SQLite
- yt-dlp
- JWT 인증
- WebSocket

**Frontend:**
- React 18
- Vite
- TailwindCSS
- Lucide Icons
- react-i18next

**Deployment:**
- Docker & Docker Compose
- Nginx
- 시놀로지 NAS 최적화


---

## 핵심 기능

### 1. 비디오 다운로드

#### 지원 형식
- **비디오**: best, 2160p, 1440p, 1080p, 720p, 480p, 360p, 240p, 144p
- **오디오**: M4A, MP3
- **자막**: SRT, VTT (한국어, 영어, 일본어)

#### 다운로드 방법
1. **웹 UI**: URL 입력 후 해상도 선택
2. **브라우저 확장**: 비디오 페이지에서 원클릭
3. **텔레그램 봇**: 메신저에서 URL 전송
4. **REST API**: 프로그래밍 방식 다운로드

#### 다운로드 옵션
- 해상도 선택
- 오디오 전용 추출
- 자막 다운로드 (다국어)
- 썸네일 자동 생성
- 메타데이터 저장

### 2. 실시간 진행 상황

#### WebSocket 기반 업데이트
- 다운로드 진행률 (%)
- 다운로드 속도 (MB/s)
- 예상 완료 시간 (ETA)
- 파일 크기
- 현재 상태 (대기중, 다운로드중, 완료, 실패)

#### 다운로드 큐
- 여러 다운로드 동시 진행
- 큐 순서 확인
- 개별 다운로드 취소
- 실패 시 재시도

### 3. 파일 라이브러리

#### 파일 관리
- 썸네일 그리드 뷰
- 검색 및 필터링
- 정렬 (날짜, 이름, 크기)
- 페이지네이션

#### 파일 작업
- 다운로드
- 삭제
- 공유 링크 생성
- 공개 게시판 게시
- 비디오 플레이어로 재생
- 상세 메타데이터 확인

### 4. 파일 공유

#### 공유 링크
- 고유 URL 생성
- 비밀번호 보호 (선택)
- 만료 시간 설정
- 접근 횟수 제한
- 공유 링크 관리

#### 공개 게시판
- 파일 공개 게시
- 썸네일 표시
- 다운로드 카운터


---

## 사용자 인증 및 권한

### 인증 방식

#### 1. 로컬 인증 (Username/Password)
- 전통적인 아이디/비밀번호 방식
- bcrypt 해싱으로 비밀번호 보호
- 비밀번호 변경 기능
- 표시 이름 설정 (쿨다운 30일)

#### 2. SSO (Single Sign-On)
- Google OAuth2
- Microsoft/Azure AD
- GitHub
- Synology DSM
- Authentik
- Generic OIDC

#### 3. API 토큰
- 비밀번호 없이 인증
- 브라우저 확장/텔레그램 봇용
- 사용자당 최대 10개
- 개별 관리 및 취소

### 사용자 역할

#### Super Admin (최고 관리자)
- 시스템 설정 관리
- 모든 사용자 관리
- SSO 설정
- 텔레그램 봇 관리
- 권한 부여/제거

#### Admin (관리자)
- 사용자 관리
- 파일 관리
- 공유 링크 관리
- 통계 조회

#### User (일반 사용자)
- 비디오 다운로드
- 파일 관리 (본인 파일만)
- 공유 링크 생성
- 계정 설정

#### Guest (게스트)
- 공개 게시판 조회
- 공유 링크 접근
- 제한된 다운로드

### 권한 시스템

#### 세분화된 권한
- `can_download`: 다운로드 권한
- `can_delete`: 파일 삭제 권한
- `can_share`: 공유 링크 생성 권한
- `can_use_telegram_bot`: 텔레그램 봇 사용 권한
- `can_manage_users`: 사용자 관리 권한

#### 권한 관리
- 관리자가 개별 사용자 권한 설정
- 역할 기반 기본 권한
- 권한 변경 즉시 적용


---

## 비디오 다운로드

### 웹 UI에서 다운로드

#### 기본 사용법
1. 로그인 후 메인 페이지 접속
2. URL 입력 필드에 비디오 URL 붙여넣기
3. 해상도 선택 (드롭다운)
4. "다운로드" 버튼 클릭
5. 실시간 진행 상황 확인

#### 고급 옵션
- **오디오 추출**: `audio-m4a` 또는 `audio-mp3` 선택
- **자막 다운로드**: `srt|ko`, `vtt|en` 등 선택
- **최고 화질**: `best` 선택 (자동으로 최고 화질)

### 지원 사이트

#### 주요 플랫폼
- YouTube
- Vimeo
- Twitch
- Facebook
- Instagram
- Twitter/X
- TikTok
- Dailymotion
- SoundCloud
- 그 외 1000+ 사이트

#### 확인 방법
```bash
# yt-dlp 지원 사이트 목록
yt-dlp --list-extractors
```

### 다운로드 제한

#### Rate Limiting
설정 > 다운로드 설정에서 역할별로 설정 가능:
- Super Admin: 무제한
- Admin: 설정 가능 (기본 120/분)
- User: 설정 가능 (기본 60/분)
- Guest: 설정 가능 (기본 30/분)

#### 스토리지 할당량
- 관리자가 사용자별 스토리지 할당량 설정 가능
- 다운로드 전 디스크 공간 확인
- 할당량 초과 시 다운로드 제한

### 다운로드 실패 처리

#### 일반적인 오류
1. **URL 오류**: 지원하지 않는 사이트
2. **네트워크 오류**: 연결 실패, 타임아웃
3. **권한 오류**: 비공개 비디오, 지역 제한
4. **형식 오류**: 요청한 해상도 없음

#### 해결 방법
- URL 확인
- 네트워크 연결 확인
- 다른 해상도 시도
- VPN 사용 (지역 제한)
- 로그 확인


---

## SSO 인증

### 지원 제공자

#### 1. Google OAuth2
**설정 방법:**
1. [Google Cloud Console](https://console.cloud.google.com/) 접속
2. 프로젝트 생성
3. OAuth 2.0 클라이언트 ID 생성
4. 승인된 리디렉션 URI 추가: `http://your-nas-ip:3000/api/sso/google/callback`
5. Client ID와 Client Secret 복사
6. VDTN SSO 설정에 입력

#### 2. Microsoft/Azure AD
**설정 방법:**
1. [Azure Portal](https://portal.azure.com/) 접속
2. Azure AD > 앱 등록
3. 새 등록 생성
4. 리디렉션 URI 추가: `http://your-nas-ip:3000/api/sso/microsoft/callback`
5. 클라이언트 암호 생성
6. Application (client) ID와 암호 복사
7. VDTN SSO 설정에 입력

#### 3. GitHub
**설정 방법:**
1. GitHub Settings > Developer settings > OAuth Apps
2. New OAuth App 클릭
3. Authorization callback URL: `http://your-nas-ip:3000/api/sso/github/callback`
4. Client ID와 Client Secret 복사
5. VDTN SSO 설정에 입력

#### 4. Synology DSM
**설정 방법:**
1. DSM > 제어판 > 응용 프로그램 포털 > 응용 프로그램
2. 새 응용 프로그램 생성
3. OAuth 2.0 설정
4. 리디렉션 URI 추가
5. Client ID와 Secret 복사
6. VDTN SSO 설정에 입력

#### 5. Authentik
**설정 방법:**
1. Authentik Admin 접속
2. Applications > Providers > Create
3. OAuth2/OpenID Provider 선택
4. Redirect URIs 설정
5. Client ID와 Secret 복사
6. VDTN SSO 설정에 입력

#### 6. Generic OIDC
**설정 방법:**
1. OIDC 제공자의 Discovery URL 확인
2. Client ID와 Secret 생성
3. Redirect URI 설정
4. VDTN SSO 설정에 모든 정보 입력

### SSO 사용법

#### 첫 로그인
1. 로그인 페이지에서 SSO 제공자 버튼 클릭
2. 제공자 로그인 페이지로 리디렉션
3. 인증 완료 후 VDTN으로 돌아옴
4. 자동으로 계정 생성 (이메일 기반)

#### 기존 계정 연동
1. 로컬 계정으로 로그인
2. 계정 설정 > SSO 계정 탭
3. 연동할 제공자 선택
4. 인증 완료
5. 이후 두 방식 모두 사용 가능

### 관리자 백업 로그인 (1.1.8-2)

로컬 로그인을 끈 경우 `http://192.168.0.11:3000`처럼 NAS의 내부 IP로 직접 HTTP 접속하면 관리자 복구 버튼이 표시됩니다. 최고 관리자만 이 로그인을 사용할 수 있습니다. 내부 IPv6·루프백·링크 로컬 IP도 지원하며, HTTPS·도메인 이름·역방향 프록시 접속에서는 복구 로그인을 허용하지 않습니다.

서버는 `/api/login`과 `/rest`의 비밀번호 인증에도 동일한 제한을 적용합니다. SSO와 API 토큰 인증은 유지합니다. 로컬 로그인을 켠 경우 기존 비밀번호 로그인 동작을 유지하며, 내부 접속에서는 SSO 공급자를 불러오지 못해도 복구 로그인을 사용할 수 있습니다.

백엔드와 프런트엔드를 함께 업데이트하고, 역방향 프록시에서 원래 Host와 전달 헤더를 유지해야 합니다. 설정 방법과 접근 제한은 [관리자 백업 로그인 안내](https://github.com/sruinz/Video-Download-to-NAS/blob/main/Video-Download-to-NAS/LOCAL_LOGIN_RECOVERY.ko.md)를 참고하세요.

### SSO 보안

#### 보안 기능
- State 파라미터로 CSRF 방지
- HTTPS 통신 (프로덕션)
- Client Secret 암호화 저장
- 이메일 검증
- 세션 관리

#### 주의사항
- SSO 제공자의 보안 설정 확인
- 리디렉션 URI 정확히 설정
- Client Secret 노출 금지
- 정기적인 토큰 갱신


---

## API 토큰 인증

### API 토큰이란?

API 토큰은 비밀번호 대신 사용할 수 있는 안전한 인증 방법입니다. 특히 브라우저 확장 프로그램이나 텔레그램 봇 같은 외부 애플리케이션에서 유용합니다.

### 장점

- ✅ **더 안전**: 비밀번호 노출 위험 없음
- ✅ **SSO 호환**: Google, Microsoft 계정도 사용 가능
- ✅ **개별 관리**: 앱별로 토큰 생성
- ✅ **쉬운 취소**: 비밀번호 변경 없이 토큰만 취소
- ✅ **사용 추적**: 마지막 사용 시간 확인

### 토큰 생성

#### 웹 UI에서 생성
1. 로그인 후 프로필 아이콘 클릭
2. "계정 설정" 선택
3. "API 토큰" 탭 클릭
4. "새 토큰 생성" 버튼 클릭
5. 토큰 이름 입력 (예: "Chrome 확장", "텔레그램 봇")
6. 생성된 토큰 복사 (한 번만 표시됨!)

#### 토큰 형식
```
vdtn_abc123def456ghi789jkl012mno345pqr678stu901vwx234yz
```
- 접두사: `vdtn_`
- 길이: 32자 이상
- 문자: 영숫자 랜덤

### 토큰 사용

#### Config URL (가장 쉬움)
```
http://your-nas-ip:3000#vdtn_abc123...
```
브라우저 확장이나 텔레그램 봇 설정에 이 URL을 붙여넣기만 하면 됩니다.

#### Authorization 헤더
```http
GET /api/files
Authorization: Bearer vdtn_abc123...
```

#### Request Body
```json
{
  "url": "https://example.com/video/...",
  "token": "vdtn_abc123..."
}
```

### 토큰 관리

#### 토큰 목록 확인
- 계정 설정 > API 토큰 탭
- 각 토큰의 이름, 생성일, 마지막 사용일 표시
- 마스킹된 토큰 값 표시 (예: `vdtn_abc...xyz`)

#### 토큰 취소
1. 토큰 목록에서 삭제할 토큰 찾기
2. "삭제" 버튼 클릭
3. 확인
4. 즉시 무효화됨

#### 토큰 제한
- 사용자당 최대 10개
- 만료 없음 (수동 취소 필요)
- Rate limiting 적용

### 보안 모범 사례

#### DO ✅
- 토큰을 비밀번호처럼 안전하게 보관
- 앱별로 다른 토큰 사용
- 사용하지 않는 토큰 즉시 삭제
- 정기적으로 토큰 교체 (3-6개월)
- 설명적인 이름 사용

#### DON'T ❌
- 토큰을 공개 저장소에 커밋
- 토큰을 다른 사람과 공유
- 모든 앱에 같은 토큰 사용
- 토큰을 평문으로 저장
- 의심스러운 활동 시 토큰 방치


---

## 텔레그램 봇 통합

### 개요

VDTN은 개인 텔레그램 봇을 통합하여 메신저에서 바로 비디오를 다운로드할 수 있습니다. 각 사용자가 자신의 봇을 설정하고 관리할 수 있습니다.

### 봇 생성

#### BotFather로 봇 생성
1. 텔레그램에서 [@BotFather](https://t.me/botfather) 검색
2. `/newbot` 명령어 입력
3. 봇 이름 입력 (예: "My VDTN Bot")
4. 봇 사용자명 입력 (예: "my_vdtn_bot")
5. 봇 토큰 복사 (예: `123456:ABC-DEF1234ghIkl-zyx57W2v1u123ew11`)

### 봇 설정

#### VDTN에서 봇 설정
1. 로그인 후 계정 설정 열기
2. "텔레그램 봇" 탭 클릭
3. 봇 토큰 붙여넣기
4. 봇 모드 선택:
   - **Button Mode**: 해상도 선택 버튼 표시
   - **Best Mode**: 자동으로 최고 화질 다운로드
   - **MP3 Mode**: 자동으로 MP3 오디오 추출
5. 알림 설정:
   - 다운로드 완료 알림
   - 진행 상황 알림 (25%, 50%, 75%)
6. "저장 및 시작" 버튼 클릭

#### 봇 테스트
1. "테스트" 버튼 클릭
2. 봇 연결 확인
3. 텔레그램에서 봇과 대화 시작 (`/start`)

### 봇 사용법

#### Button Mode
1. 텔레그램에서 봇에게 비디오 URL 전송
2. 봇이 해상도 선택 버튼 표시
3. 원하는 해상도 버튼 클릭
4. 다운로드 시작
5. 완료 알림 수신

#### Best Mode
1. 텔레그램에서 봇에게 비디오 URL 전송
2. 자동으로 최고 화질 다운로드 시작
3. 완료 알림 수신

#### MP3 Mode
1. 텔레그램에서 봇에게 비디오 URL 전송
2. 자동으로 MP3 오디오 추출 시작
3. 완료 알림 수신

### 봇 관리

#### 봇 상태 확인
- 실행 중 / 중지됨 / 에러
- 마지막 활동 시간
- 총 다운로드 수
- 총 메시지 수

#### 봇 제어
- **시작**: 봇 실행
- **중지**: 봇 중지
- **재시작**: 봇 재시작
- **삭제**: 봇 설정 삭제

#### 봇 모드 변경
1. 계정 설정 > 텔레그램 봇
2. 새 모드 선택
3. "저장" 클릭
4. 봇 자동 재시작

### 알림 설정

#### 다운로드 완료 알림
```
✅ 다운로드 완료!

파일: video_title.mp4
크기: 125.3 MB
해상도: 1080p
```

#### 진행 상황 알림
```
⏳ 다운로드 중... 25%

파일: video_title.mp4
속도: 5.2 MB/s
남은 시간: 2분 30초
```

#### 다운로드 실패 알림
```
❌ 다운로드 실패

오류: 비디오를 찾을 수 없습니다
URL을 확인해주세요
```

### 관리자 기능

#### 모든 봇 관리 (Super Admin)
1. 설정 > 텔레그램 봇 관리
2. 모든 사용자의 봇 목록 확인
3. 개별 봇 중지 (관리자는 중지만 가능)
4. 봇 통계 확인

**참고:** 관리자는 봇을 중지만 할 수 있습니다. 봇 시작/재시작/삭제는 각 사용자가 자신의 계정 설정에서만 가능합니다.

#### 권한 부여
1. 사용자 관리 > 사용자 선택
2. 권한 편집
3. "텔레그램 봇 사용" 권한 부여/제거

### 문제 해결

#### 봇이 응답하지 않음
- 봇 상태 확인 (실행 중인지)
- 봇 토큰 확인
- 봇 재시작
- 로그 확인

#### 다운로드 실패
- URL 확인
- 네트워크 연결 확인
- API 토큰 확인
- 권한 확인

#### 알림이 오지 않음
- 알림 설정 확인
- 텔레그램 알림 설정 확인
- 봇과 대화 시작 (`/start`)


---

## 브라우저 확장 프로그램

### 설치

#### Chrome/Edge
1. 스토어에서 설치:
   - [Chrome 웹 스토어](https://chromewebstore.google.com/detail/video-download-to-nas/fchehlladkkanoekpjffcfffpfbdaalj)
   - [Edge 추가 기능](https://microsoftedge.microsoft.com/addons/detail/video-download-to-nas/idefjkbcbhgokgenjingeleopmficace)
2. 또는 브라우저 확장 스토어에서 "Video Download to NAS" 검색
3. "추가" 버튼 클릭
4. 설치 완료

### 설정

#### 방법 1: Config URL (권장)
1. VDTN 웹 UI에서 API 토큰 생성
2. "Config URL" 복사
3. 확장 프로그램 아이콘 우클릭 > 옵션
4. Config URL 붙여넣기
5. 저장

#### 방법 2: API 토큰
1. VDTN 웹 UI에서 API 토큰 생성
2. 확장 프로그램 옵션 열기
3. 설정:
   - **인증 방식**: API 토큰
   - **REST API URL**: `http://your-nas-ip:8000/rest`
   - **API 토큰**: 생성한 토큰 붙여넣기
4. 저장

#### 방법 3: Username/Password (레거시)
1. 확장 프로그램 옵션 열기
2. 설정:
   - **인증 방식**: Username/Password
   - **REST API URL**: `http://your-nas-ip:8000/rest`
   - **Username**: 사용자명
   - **Password**: 비밀번호
3. 저장

### 사용법

#### 비디오 다운로드
1. YouTube 등 지원 사이트에서 비디오 재생
2. 확장 프로그램 아이콘 클릭
3. 해상도 선택
4. "다운로드" 버튼 클릭
5. NAS에 다운로드 시작

#### 빠른 다운로드
- 확장 프로그램 아이콘 우클릭
- "최고 화질로 다운로드" 선택
- 즉시 다운로드 시작

### 지원 사이트

확장 프로그램은 yt-dlp가 지원하는 모든 사이트에서 작동합니다:
- YouTube
- Vimeo
- Twitch
- Facebook
- Instagram
- Twitter/X
- TikTok
- 그 외 1000+ 사이트

### 문제 해결

#### 확장 프로그램이 작동하지 않음
- 설정 확인 (REST API URL, 인증 정보)
- NAS 접근 가능 여부 확인
- 브라우저 콘솔 확인 (F12)
- 확장 프로그램 재설치

#### 다운로드 실패
- 로그인 상태 확인
- 권한 확인
- 네트워크 연결 확인
- CORS 설정 확인


---

## 파일 관리

### 라이브러리 보기

#### 정렬
- 날짜 (최신순/오래된순)
- 이름 (가나다순/역순)
- 크기 (큰순/작은순)

#### 필터링
- 비디오만
- 오디오만
- 자막만
- 날짜 범위

#### 검색
- 파일명 검색
- 실시간 검색
- 대소문자 구분 없음

#### 소수점 길이 자동 복구 (1.1.9)
일부 다운로드 원본은 동영상 길이를 소수점 초로 반환합니다. 1.1.9부터 새 파일은 정수 초로 저장하고, 서버 시작 시 기존 소수점 길이 레코드도 자동 보정합니다. 이 문제로 라이브러리가 비어 보였던 경우 백엔드를 재시작하면 되며, 파일을 다시 내려받거나 라이브러리를 동기화할 필요가 없습니다.

### 파일 작업

#### 이름 변경
1. 파일 선택
2. "이름 변경" 버튼 클릭 (연필 아이콘)
3. 새 파일 이름 입력
4. 파일 확장자는 자동으로 보존됨
5. 확인
6. 디스크와 데이터베이스에서 파일 이름 변경

**보안 기능:**
- 경로 탐색 공격 방지
- 잘못된 문자 필터링
- 중복 파일명 감지
- 사용자 권한 확인

#### 다운로드
1. 파일 선택
2. "다운로드" 버튼 클릭
3. 브라우저 다운로드 시작

#### 삭제
1. 파일 선택
2. "삭제" 버튼 클릭
3. 확인
4. 파일 및 썸네일 삭제

#### 공유
1. 파일 선택
2. "공유" 버튼 클릭
3. 공유 설정:
   - 비밀번호 (선택)
   - 만료 시간 (선택)
   - 접근 제한 (선택)
4. 공유 링크 생성
5. 링크 복사

#### 공개 게시
1. 파일 선택
2. "공개 게시" 버튼 클릭
3. 확인
4. 공개 게시판에 표시

#### 메타데이터 확인
1. 파일 선택
2. "정보" 버튼 클릭 (ℹ️ 아이콘)
3. 상세 메타데이터 모달 확인:
   - 해상도 (예: 1080p, 720p)
   - 비디오 코덱 (예: H.264, VP9)
   - 오디오 코덱 (예: AAC, Opus)
   - 비트레이트 (예: 2.5 Mbps)
   - 프레임레이트 (예: 30 fps, 60 fps)
   - 파일 크기
   - 재생 시간
   - 다운로드 날짜

**참고:** 메타데이터는 다운로드 중 자동으로 추출되어 데이터베이스에 저장됩니다. 세로형 영상(예: 1080x1920)의 경우 해상도는 작은 쪽 치수로 표시됩니다(1080p).

### 비디오 플레이어

#### 기능
- HTML5 비디오 플레이어
- 재생/일시정지
- 볼륨 조절
- 전체화면
- 탐색 바
- 자막 지원 (구현 예정)

#### 지원 형식
- MP4
- WebM
- MKV (브라우저 지원 시)

### 스토리지 관리

#### 스토리지 정보
- 총 사용량
- 사용자별 사용량
- 파일 개수
- 평균 파일 크기

#### 스토리지 정리
- 오래된 파일 삭제
- 중복 파일 확인
- 큰 파일 정리
- 썸네일 재생성


---

## 파일 공유

### 공유 링크 생성

#### 기본 공유
1. 파일 라이브러리에서 파일 선택
2. "공유" 버튼 클릭
3. "공유 링크 생성" 클릭
4. 링크 자동 생성
5. 링크 복사

#### 고급 설정
- **비밀번호 보호**: 접근 시 비밀번호 요구
- **만료 시간**: 24시간, 7일, 30일, 무제한
- **접근 제한**: 최대 다운로드 횟수
- **설명**: 공유 링크 설명

### 공유 링크 관리

#### 링크 목록
1. 설정 > 공유 링크 관리
2. 모든 공유 링크 확인
3. 각 링크의 정보:
   - 파일명
   - 생성일
   - 만료일
   - 접근 횟수
   - 상태 (활성/만료)

#### 링크 상세 보기
1. 링크 목록에서 선택
2. 링크 정보 확인
3. 접근 통계 확인

#### 링크 삭제
1. 링크 목록에서 선택
2. "삭제" 버튼 클릭
3. 확인
4. 즉시 무효화

### 공유 링크 사용

#### 접근 방법
```
http://your-nas-ip:3000/share/{share_id}
```

#### 비밀번호 보호 링크
1. 링크 접속
2. 비밀번호 입력
3. 확인
4. 파일 다운로드

#### 만료된 링크
- "링크가 만료되었습니다" 메시지 표시
- 파일 소유자에게 연락 필요

### 공개 게시판

#### 파일 게시
1. 파일 선택
2. "공개 게시" 버튼 클릭
3. 확인
4. 공개 게시판에 표시

#### 게시판 접근
```
http://your-nas-ip:3000/public
```

#### 게시판 기능
- 썸네일 표시
- 파일 다운로드
- 검색 및 필터링
- 페이지네이션

#### 게시 취소
1. 파일 라이브러리에서 파일 선택
2. "공개 게시 취소" 버튼 클릭
3. 확인
4. 게시판에서 제거

### 공유 통계

#### 접근 로그
- 접근 시간
- IP 주소
- User Agent
- 다운로드 여부

#### 통계 확인
1. 공유 링크 관리
2. 링크 선택
3. "통계" 버튼 클릭
4. 접근 로그 확인


---

## 관리자 기능

### 사용자 관리

#### 사용자 목록
1. 설정 > 사용자 관리
2. 모든 사용자 확인
3. 각 사용자 정보:
   - 사용자명
   - 이메일
   - 역할
   - 가입일
   - 마지막 로그인
   - 상태



#### 사용자 편집
1. 사용자 선택
2. "편집" 버튼 클릭
3. 정보 수정:
   - 이메일
   - 역할
   - 권한
4. 저장

#### 사용자 삭제
1. 사용자 선택
2. "삭제" 버튼 클릭
3. 확인
4. 사용자 및 파일 삭제

#### 비밀번호 재설정
1. 사용자 선택
2. "비밀번호 변경" 버튼 클릭
3. 새 비밀번호 입력
4. 저장

### 권한 관리

#### 역할별 권한
**Super Admin:**
- 모든 권한
- 시스템 설정
- SSO 설정
- 사용자 관리

**Admin:**
- 사용자 관리
- 파일 관리
- 공유 링크 관리
- 통계 조회

**User:**
- 다운로드
- 파일 관리 (본인)
- 공유 링크 생성

**Guest:**
- 공개 게시판 조회
- 공유 링크 접근

#### 개별 권한 설정
1. 사용자 선택
2. "권한 편집" 버튼 클릭
3. 권한 체크박스 선택/해제:
   - 다운로드 권한
   - 삭제 권한
   - 공유 권한
   - 텔레그램 봇 권한
4. 저장

### 시스템 설정

#### 일반 설정
- 기본 언어
- 타임존
- 로그 레벨

#### 인증 설정
- 회원가입 허용
- 로컬 로그인 허용
- 기본 역할
- 세션 만료 시간

#### 역할 권한 설정
1. 설정 > 역할 권한
2. 각 역할(Super Admin, Admin, User, Guest)의 기본 권한 설정
3. 변경사항은 해당 역할의 모든 사용자에게 적용됨

#### 라이브러리 동기화
- 수동 동기화 기능: 사용자 폴더의 파일을 DB에 등록
- 전체 사용자 동기화 또는 개별 사용자 선택 가능

#### 다운로드 설정
1. 설정 > 다운로드 설정
2. 역할별 Rate limiting 설정:
   - Super Admin: 무제한
   - Admin: 설정 가능 (기본 120/분)
   - User: 설정 가능 (기본 60/분)
   - Guest: 설정 가능 (기본 30/분)
3. 사용자별 스토리지 할당량 설정
4. 저장 경로 설정

#### SSO 설정
1. 설정 > SSO 설정
2. 제공자 선택 (Google, Microsoft, GitHub 등)
3. 활성화 토글
4. Client ID 입력
5. Client Secret 입력
6. 저장

#### 텔레그램 봇 관리 (Super Admin)
1. 설정 > 텔레그램 봇 관리
2. 모든 사용자의 봇 확인
3. 봇 상태 및 통계 모니터링
4. 개별 봇 중지 (관리자는 중지만 가능, 시작은 사용자만 가능)
5. 봇 활동 로그 확인

### 통계 및 모니터링

#### 시스템 통계
- 총 사용자 수
- 총 다운로드 수
- 총 파일 크기
- 디스크 사용량

#### 사용자 통계
- 사용자별 다운로드 수
- 사용자별 스토리지 사용량
- 활성 사용자
- 비활성 사용자

#### 다운로드 통계
- 일별 다운로드 수
- 인기 사이트
- 평균 파일 크기
- 실패율




---

## 업데이트 알림

### 자동 업데이트 확인

#### 작동 방식
- 시스템 시작 시 Docker Hub 확인
- 24시간마다 자동 확인
- 새 이미지 digest 비교
- 업데이트 감지 시 알림

#### 확인 대상
- Docker Hub의 latest 태그
- 현재 실행 중인 이미지 digest
- 버전 정보

### 업데이트 배너

#### 표시 조건
- 새 버전 감지
- Super Admin 또는 Admin 역할
- 배너 닫지 않음

#### 배너 내용
- "새 버전이 출시되었습니다" 메시지
- 업데이트 가이드 링크
- 닫기 버튼 (X)

#### 배너 위치
- 화면 최상단 (모든 콘텐츠 위)
- 고정 위치
- 닫기 버튼으로 닫을 수 있음

### 업데이트 방법

#### Docker Compose 업데이트
```bash
# 1. 컨테이너 중지
cd /volume1/docker/video-download-to-nas
sudo docker-compose down

# 2. 최신 이미지 다운로드
sudo docker-compose pull

# 3. 컨테이너 재시작
sudo docker-compose up -d

# 4. 로그 확인
sudo docker-compose logs -f
```

#### 수동 업데이트
```bash
# 1. 이미지 다운로드
sudo docker pull your-registry/vdtn-backend:latest
sudo docker pull your-registry/vdtn-frontend:latest

# 2. 컨테이너 재생성
sudo docker-compose up -d --force-recreate

# 3. 오래된 이미지 정리
sudo docker image prune -f
```

### 버전 확인

#### 현재 버전 확인
- Footer에 버전 표시
- `VERSION` 파일 확인

#### 업데이트 가능 알림
- 24시간마다 자동 확인
- Footer에 업데이트 가능 배지 표시
- 화면 상단에 업데이트 배너 표시 (관리자용)

### 업데이트 가이드

자세한 업데이트 가이드는 다음 링크를 참조하세요:
https://svrforum.com/article_series/dispArticle_seriesView?series_id=8


---

## 설정 및 구성

### 환경 변수

#### 필수 설정
```env
# 보안 (반드시 변경!)
# JWT 토큰 생성 및 검증을 위한 비밀 키
JWT_SECRET=your-super-secret-jwt-key-change-me

# CORS (Cross-Origin Resource Sharing)
# 프로덕션에서는 도메인 지정, 개발 시 * 사용 가능
ALLOWED_ORIGINS=*
```

#### SSO 설정 (SSO 사용 시 필수)
```env
# SSO 암호화 키 - SSO Client Secret 암호화용
# 정확히 32자여야 함
SSO_ENCRYPTION_KEY=your-sso-encryption-key-32-chars
```

#### 환경 변수 설명

**JWT_SECRET**
- 용도: JWT 토큰 생성 및 검증을 위한 비밀 키
- 보안: 기본값에서 반드시 변경 필요
- 형식: 임의의 문자열 (32자 이상 권장)
- 생성 예시: `openssl rand -hex 32`

**ALLOWED_ORIGINS**
- 용도: CORS (Cross-Origin Resource Sharing) 설정
- 개발 환경: `*`로 모든 출처 허용
- 프로덕션: 특정 도메인 지정 (예: `https://vdtn.example.com`)
- 여러 출처: 쉼표로 구분 (예: `http://localhost:3000,https://vdtn.example.com`)

**SSO_ENCRYPTION_KEY**
- 용도: 데이터베이스에 저장되는 SSO 제공자 Client Secret 암호화
- 필수: SSO 인증 사용 시에만 필요
- 형식: 정확히 32자
- 생성 예시: `openssl rand -hex 16`

**참고:** 
- SSO 제공자 설정(Client ID, Secret 등)은 웹 UI의 SSO 설정 페이지에서 관리합니다
- 텔레그램 봇 설정은 각 사용자가 계정 설정에서 관리합니다
- 다운로드 설정은 docker-compose.yml의 볼륨 마운트로 관리합니다

### Docker Compose 설정

#### 기본 구성
```yaml
version: '3.8'

services:
  backend:
    image: sruinz/vdtnsvr-backend:latest
    container_name: vdtn-backend
    ports:
      - "8000:8000"
    volumes:
      - /volume1/docker/vdtnsvr/downloads:/app/downloads
      - /volume1/docker/vdtnsvr/data:/app/data
    env_file:
      - .env
    restart: unless-stopped
    networks:
      - vdtn-network

  frontend:
    image: sruinz/vdtnsvr-frontend:latest
    container_name: vdtn-frontend
    ports:
      - "3000:3000"
    depends_on:
      - backend
    environment:
      - VITE_API_URL=http://backend:8000
    restart: unless-stopped
    networks:
      - vdtn-network

networks:
  vdtn-network:
    driver: bridge
```

#### 볼륨 설정
```yaml
volumes:
  # 데이터베이스
  - ./data:/app/data
  
  # 다운로드 파일
  - ./downloads:/app/downloads
  
  # 로그 (선택)
  - ./logs:/app/logs
```

#### 리소스 제한
```yaml
services:
  backend:
    deploy:
      resources:
        limits:
          cpus: '2'
          memory: 2G
        reservations:
          cpus: '1'
          memory: 1G
```

### 네트워크 설정

#### 포트 변경
```yaml
services:
  frontend:
    ports:
      - "3001:3000"  # 외부:내부
```

#### 리버스 프록시 (Nginx)
```nginx
server {
    listen 80;
    server_name vdtn.example.com;

    location / {
        proxy_pass http://localhost:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }

    location /api {
        proxy_pass http://localhost:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }

    location /ws {
        proxy_pass http://localhost:8000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $upgrade;
        proxy_set_header Connection "upgrade";
    }
}
```

### 데이터베이스 관리

#### 백업
```bash
# SQLite DB 백업
sudo cp data/vdtn.db data/vdtn.db.backup-$(date +%Y%m%d)

# 압축 백업
sudo tar -czf vdtn-backup-$(date +%Y%m%d).tar.gz data/ downloads/
```

#### 복원
```bash
# DB 복원
sudo cp data/vdtn.db.backup-20240101 data/vdtn.db
sudo docker-compose restart
```

#### 마이그레이션
- 자동 마이그레이션: 시스템 시작 시 자동 실행
- 수동 마이그레이션: `migrations.py` 스크립트 실행

### 로그 설정

#### 로그 레벨
```env
LOG_LEVEL=INFO  # DEBUG, INFO, WARNING, ERROR, CRITICAL
```

#### 로그 로테이션
```yaml
services:
  backend:
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"
```

### 프록시 설정

VDTN은 프록시 서버나 VPN을 통한 콘텐츠 다운로드를 지원합니다.

#### 지원하는 프록시 종류
- HTTP/HTTPS 프록시
- SOCKS5 프록시
- Cloudflare WARP
- WireGuard VPN
- OpenVPN
- 기타 표준 프록시 프로토콜

#### 기본 설정

**1. 환경 변수**
```env
# .env 파일
PROXY=socks5://proxy-server:1080
```

**2. Docker Compose**
```yaml
services:
  backend:
    environment:
      - PROXY=socks5://warp:1080
```

#### Cloudflare WARP 예시

```yaml
services:
  warp:
    image: caomingjun/warp:latest
    container_name: warp
    restart: unless-stopped
    ports:
      - "1080:1080"
    networks:
      - warp-net

  backend:
    environment:
      - PROXY=socks5://warp:1080
    networks:
      - vdtn-network
      - warp-net
    depends_on:
      - warp

networks:
  warp-net:
    driver: bridge
```

#### 확인 방법

로그에서 프록시 사용 확인:
```bash
docker-compose logs -f backend
# 확인: "[Download] Using proxy: socks5://warp:1080"
```

상세한 설정 방법은 [PROXY_SETUP_GUIDE.md](PROXY_SETUP_GUIDE.md)를 참조하세요.


---

## 문제 해결

### 일반적인 문제

#### 1. 로그인 실패
**증상:** "Invalid credentials" 오류

**해결 방법:**
- 사용자명/비밀번호 확인
- Caps Lock 확인
- 브라우저 캐시 삭제
- 관리자에게 비밀번호 재설정 요청

#### 2. 다운로드 실패
**증상:** "Download failed" 오류

**해결 방법:**
- URL 확인 (지원 사이트인지)
- 네트워크 연결 확인
- 다른 해상도 시도
- yt-dlp 업데이트 확인
- 로그 확인: `docker-compose logs backend`

#### 3. 파일이 표시되지 않음
**증상:** 라이브러리가 비어있음

**해결 방법:**
- 다운로드 완료 확인
- 페이지 새로고침
- 필터 설정 확인
- 권한 확인
- 데이터베이스 확인

#### 4. 썸네일이 표시되지 않음
**증상:** 썸네일 이미지 깨짐

**해결 방법:**
- 파일 경로 확인
- 권한 확인
- 썸네일 재생성
- 브라우저 캐시 삭제

#### 5. WebSocket 연결 실패
**증상:** 실시간 업데이트 안됨

**해결 방법:**
- 네트워크 연결 확인
- 방화벽 설정 확인
- 프록시 설정 확인
- 브라우저 콘솔 확인

### Docker 관련 문제

#### 1. 컨테이너가 시작되지 않음
```bash
# 로그 확인
sudo docker-compose logs

# 컨테이너 강제 재생성
sudo docker-compose down
sudo docker-compose up -d --force-recreate

# 이미지 재빌드
sudo docker-compose build --no-cache
sudo docker-compose up -d
```

#### 2. 포트 충돌
```bash
# 사용 중인 포트 확인
sudo netstat -tulpn | grep :3000

# docker-compose.yml에서 포트 변경
ports:
  - "3001:3000"
```

#### 3. 디스크 공간 부족
```bash
# 디스크 사용량 확인
df -h

# Docker 정리
sudo docker system prune -a
sudo docker volume prune

# 오래된 다운로드 파일 정리
cd downloads
find . -type f -mtime +30 -delete
```

#### 4. 메모리 부족
```bash
# 메모리 사용량 확인
free -h

# docker-compose.yml에 메모리 제한 추가
services:
  backend:
    mem_limit: 1g
  frontend:
    mem_limit: 512m
```

### SSO 관련 문제

#### 1. SSO 로그인 실패
**증상:** "Authentication failed" 오류

**해결 방법:**
- Client ID/Secret 확인
- Redirect URI 확인
- 제공자 설정 확인
- 로그 확인

#### 2. 이메일 불일치
**증상:** "Email mismatch" 오류

**해결 방법:**
- 계정 이메일 확인
- SSO 제공자 이메일 확인
- 관리자에게 이메일 수정 요청

### 텔레그램 봇 관련 문제

#### 1. 봇이 응답하지 않음
**해결 방법:**
- 봇 상태 확인 (실행 중인지)
- 봇 토큰 확인
- 봇 재시작
- `/start` 명령어 전송
- 로그 확인

#### 2. 다운로드 알림이 오지 않음
**해결 방법:**
- 알림 설정 확인
- 텔레그램 알림 설정 확인
- 봇과 대화 시작
- API 토큰 확인

### 성능 문제

#### 1. 느린 다운로드 속도
**해결 방법:**
- 네트워크 속도 확인
- 동시 다운로드 수 줄이기
- 서버 리소스 확인
- yt-dlp 옵션 조정

#### 2. 느린 UI 응답
**해결 방법:**
- 브라우저 캐시 삭제
- 파일 수 줄이기 (페이지네이션)
- 데이터베이스 최적화
- 서버 리소스 확인

### 로그 확인

#### Backend 로그
```bash
# 실시간 로그
sudo docker-compose logs -f backend

# 최근 100줄
sudo docker-compose logs --tail=100 backend

# 특정 시간 이후
sudo docker-compose logs --since 30m backend
```

#### Frontend 로그
```bash
sudo docker-compose logs -f frontend
```

#### 브라우저 콘솔
- F12 키 누르기
- Console 탭 확인
- Network 탭 확인


---

## API 문서

### 인증

#### 로그인
```http
POST /api/login
Content-Type: application/json

{
  "id": "username",
  "pw": "password"
}
```

**응답:**
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "token_type": "bearer",
  "user": {
    "id": 1,
    "username": "username",
    "email": "user@example.com",
    "role": "user"
  }
}
```

#### 회원가입
```http
POST /api/register
Content-Type: application/json

{
  "id": "newuser",
  "pw": "password123",
  "email": "newuser@example.com"
}
```

### 다운로드

#### 다운로드 시작 (JWT)
```http
POST /api/download
Authorization: Bearer <token>
Content-Type: application/json

{
  "url": "https://example.com/video/...",
  "resolution": "1080p"
}
```

#### 다운로드 시작 (REST API)
```http
POST /rest
Content-Type: application/json

{
  "url": "https://example.com/video/...",
  "resolution": "1080p",
  "id": "username",
  "pw": "password"
}
```

또는 API 토큰 사용:
```http
POST /rest
Authorization: Bearer vdtn_abc123...
Content-Type: application/json

{
  "url": "https://example.com/video/...",
  "resolution": "1080p"
}
```

#### 다운로드 큐 조회
```http
GET /api/downloads/queue
Authorization: Bearer <token>
```

**응답:**
```json
{
  "queue": [
    {
      "id": "abc123",
      "url": "https://example.com/video/...",
      "title": "Video Title",
      "resolution": "1080p",
      "status": "downloading",
      "progress": 45.5,
      "speed": "5.2 MB/s",
      "eta": "2m 30s"
    }
  ]
}
```

### 파일 관리

#### 파일 목록 조회
```http
GET /api/files?page=1&page_size=20&search=keyword
Authorization: Bearer <token>
```

**응답:**
```json
{
  "files": [
    {
      "id": 1,
      "filename": "video.mp4",
      "title": "Video Title",
      "size": 125300000,
      "resolution": "1080p",
      "created_at": "2024-01-01T12:00:00Z",
      "thumbnail": "/thumbnails/video.jpg"
    }
  ],
  "total": 100,
  "page": 1,
  "page_size": 20
}
```

#### 파일 다운로드
```http
GET /api/files/{file_id}/download
Authorization: Bearer <token>
```

#### 파일 삭제
```http
DELETE /api/files/{file_id}
Authorization: Bearer <token>
```

### 공유 링크

#### 공유 링크 생성
```http
POST /api/share-links
Authorization: Bearer <token>
Content-Type: application/json

{
  "file_id": 1,
  "password": "optional_password",
  "expires_in_hours": 24,
  "max_downloads": 10
}
```

**응답:**
```json
{
  "share_id": "abc123def456",
  "url": "http://your-nas-ip:3000/share/abc123def456",
  "expires_at": "2024-01-02T12:00:00Z"
}
```

#### 공유 링크 목록
```http
GET /api/share-links
Authorization: Bearer <token>
```

#### 공유 링크 삭제
```http
DELETE /api/share-links/{share_id}
Authorization: Bearer <token>
```

### 사용자 관리 (Admin)

#### 사용자 목록
```http
GET /api/admin/users
Authorization: Bearer <token>
```

#### 사용자 생성
```http
POST /api/admin/users
Authorization: Bearer <token>
Content-Type: application/json

{
  "username": "newuser",
  "email": "newuser@example.com",
  "password": "password123",
  "role": "user"
}
```

#### 사용자 수정
```http
PUT /api/admin/users/{user_id}
Authorization: Bearer <token>
Content-Type: application/json

{
  "email": "newemail@example.com",
  "role": "admin"
}
```

#### 사용자 삭제
```http
DELETE /api/admin/users/{user_id}
Authorization: Bearer <token>
```

### API 토큰

#### 토큰 생성
```http
POST /api/tokens
Authorization: Bearer <token>
Content-Type: application/json

{
  "name": "My Chrome Extension"
}
```

**응답:**
```json
{
  "token": "vdtn_abc123def456...",
  "name": "My Chrome Extension",
  "created_at": "2024-01-01T12:00:00Z"
}
```

#### 토큰 목록
```http
GET /api/tokens
Authorization: Bearer <token>
```

#### 토큰 삭제
```http
DELETE /api/tokens/{token_id}
Authorization: Bearer <token>
```

### WebSocket

#### 연결
```javascript
const ws = new WebSocket(
  `ws://your-nas-ip:8000/ws?token=${jwt_token}`
);

ws.onmessage = (event) => {
  const data = JSON.parse(event.data);
  console.log('Progress:', data);
};
```

#### 메시지 형식
```json
{
  "type": "download_progress",
  "download_id": "abc123",
  "progress": 45.5,
  "speed": "5.2 MB/s",
  "eta": "2m 30s",
  "status": "downloading"
}
```

### 에러 응답

#### 형식
```json
{
  "detail": "Error message",
  "status_code": 400
}
```

#### 상태 코드
- `200`: 성공
- `201`: 생성됨
- `400`: 잘못된 요청
- `401`: 인증 실패
- `403`: 권한 없음
- `404`: 찾을 수 없음
- `429`: 요청 제한 초과
- `500`: 서버 오류


---

## 보안 및 개인정보

### 보안 기능

#### 인증 보안
- JWT 토큰 (30일 만료)
- bcrypt 비밀번호 해싱
- Rate limiting
- CSRF 보호
- 세션 관리

#### 데이터 보안
- SSO Client Secret 암호화
- 텔레그램 봇 토큰 암호화
- API 토큰 해싱
- HTTPS 지원 (프로덕션)

#### 접근 제어
- 역할 기반 권한
- 세분화된 권한 시스템
- IP 기반 제한 (선택)
- 파일 소유권 확인

### 개인정보 처리

#### 수집 정보
- 사용자명
- 이메일 (선택)
- 비밀번호 (해시)
- 다운로드 기록
- 접근 로그

#### 정보 사용
- 인증 및 권한 부여
- 서비스 제공
- 통계 및 분석
- 문제 해결

#### 정보 보관
- 사용자 계정: 삭제 시까지
- 다운로드 기록: 파일 삭제 시까지
- 로그: 30일 (설정 가능)

#### 정보 삭제
- 계정 삭제 시 모든 데이터 삭제
- 파일 삭제 시 관련 기록 삭제
- 로그 자동 삭제 (30일)

### 보안 권장사항

#### 관리자
- 강력한 JWT_SECRET 사용
- 정기적인 비밀번호 변경
- 최소 권한 원칙
- 정기적인 로그 확인
- 백업 암호화

#### 사용자
- 강력한 비밀번호 사용
- 2FA 활성화 (구현 예정)
- API 토큰 안전하게 보관
- 의심스러운 활동 보고
- 정기적인 토큰 교체

---

## 라이선스 및 법적 고지

### 라이선스

이 프로젝트는 MIT 라이선스 하에 배포됩니다.

### 법적 고지

**이 소프트웨어는 개인 미디어 아카이빙 및 백업 목적의 도구입니다.**

#### 사용자 책임
- 귀하가 다운로드할 콘텐츠를 선택합니다
- 귀하가 저작권법 준수에 책임이 있습니다
- 귀하가 플랫폼 이용약관을 존중해야 합니다
- 개발자는 귀하의 도구 사용에 대해 책임지지 않습니다

#### 합법적 사용
✅ 본인이 업로드한 콘텐츠 백업  
✅ 크리에이티브 커먼즈 라이선스 콘텐츠  
✅ 퍼블릭 도메인 자료  
✅ 교육적 공정 이용  
✅ 합법적으로 구매한 콘텐츠 백업  

#### 금지된 사용
❌ 허가 없이 저작권 콘텐츠 다운로드  
❌ 다운로드한 콘텐츠의 상업적 재배포  
❌ 플랫폼 이용약관 위반  
❌ 상업적 목적의 대량 다운로드  

---

## 기여 및 지원

### 기여

이 프로젝트는 개인 사용을 위해 유지 관리되는 개인 프로젝트입니다. Pull Request는 적극적으로 검토되지 않습니다.

기능을 추가하거나 버그를 수정하려면:
- 저장소를 포크하여 변경하세요
- 자신의 포크를 유지 관리하세요
- 다른 사람에게 도움이 될 수 있다면 포크를 공유하세요

### 버그 보고

GitHub Issues를 통한 버그 보고는 환영합니다.

### 지원

- GitHub Issues: 버그 보고 및 기능 제안
- 문서: 이 위키 및 README
- 커뮤니티: GitHub Discussions (활성화 시)

---

## 크레딧

### 사용된 오픈소스

- [yt-dlp](https://github.com/yt-dlp/yt-dlp) - 비디오 다운로드 엔진
- [FastAPI](https://fastapi.tiangolo.com/) - Python 웹 프레임워크
- [React](https://react.dev/) - UI 라이브러리
- [TailwindCSS](https://tailwindcss.com/) - CSS 프레임워크
- [Lucide Icons](https://lucide.dev/) - 아이콘 라이브러리
- [python-telegram-bot](https://python-telegram-bot.org/) - 텔레그램 봇 라이브러리

### 개발자

이 프로젝트는 개인 프로젝트로 개발 및 유지 관리됩니다.

---

## 변경 이력

### v1.2.0 (2026-12-06)

- **재생목록·YouTube 자동 믹스 3계층 독립 제어**: 관리자 전역 스위치·최대 항목 수(슈퍼 관리자만 무제한)·요청 제한 동작(`중단` 기본 / `대기 후 재개`), 역할/개별 권한(`can_download_playlist`, `can_download_mix`, 슈퍼 관리자 외 기본 OFF), 계정 `저장 설정` 개인 토글(기본 OFF)을 추가했습니다.
- **항목별 즉시 이동·DB 등록 및 용량·요청제한 강화**: 재생목록/믹스 완료 항목을 1개씩 즉시 최종 폴더로 옮기고 DB에 개별 등록(VDtN·Immich 즉시 반영)하며, `storage_quota_gb` 및 항목별 요청 제한을 적용하고 1개 단위로 락을 해제합니다.
- **다운로드 취소, WebSocket 큐 동기화 안정화, `.vdtn-tmp` 자동 정리 및 로그 97% 최적화**: `POST /api/download/{id}/cancel` 및 큐 중단 버튼, 탭 전환/새로고침 시 진행 중 다운로드 자동 동기화 및 소켓 교체 버그 수정, HLS fragment 진행률 폴백, 서버 시작 시 고아 `.vdtn-tmp` 자동 정리, 백엔드 진행률 로그 ~97% 절감 및 텔레그램 `RetryAfter` 백오프를 추가했습니다.

### v1.1.14 (2026-12-02)

- **프론트엔드 전체 보안 취약점 패치 (`npm audit` 0건)**: `vite@^6.4.6`(`6.4.6`), `@vitejs/plugin-react@^4.7.0`, `i18next@^26.7.2`, `react-i18next@^17.1.13` 업그레이드, 미사용 `react-router-dom` 제거, 전이 의존성(`follow-redirects@1.16.3`, `postcss-selector-parser@6.1.6`, `source-map-js@1.3.0`) 패치 및 `package-lock.json` 추가로 모든 프론트엔드 취약점을 해소했습니다(`node:18-alpine` 호환 유지).
- **개발 서버 바인딩 제한**: `vite.config.js`의 `server.host`를 `'0.0.0.0'`에서 `'127.0.0.1'`로 변경해 로컬 개발 시 기본 네트워크 노출을 차단했습니다.

### v1.1.13-1 (2026-11-22)

- **모바일 리스트 뷰 가로 넘침 수정**: `<main>` 컨테이너의 `w-full min-w-0` 누락으로 긴 파일명이 모바일 화면 폭을 초과해 검색창·필터 바가 잘리고 행 하단 액션 버튼이 화면 밖으로 밀리던 버그를 수정했습니다.
- **모바일 반응형 레이아웃 보강**: 모바일 리스트 뷰의 파일명 말줄임, 메타데이터 줄 분리, 하단 액션 버튼 왼쪽 정렬(`justify-start lg:justify-end`)을 적용하고 필터 바·공개 게시판·폴더 뷰의 가로 넘침을 차단했습니다.

### v1.1.13 (2026-11-22)

- **통합 영상 메모 / 설명**: `영상 정보` 모달에 편집 가능한 통합 `메모 / 설명` 영역(URL 자동 링크 클릭, 긴 글 접기/펼치기, 원클릭 복사)을 추가하고 라이브러리 검색에서 파일명과 메모 본문을 함께 검색할 수 있습니다.
- **`저장 설정` 탭 확장 및 영상 설명 자동 저장(선택)**: 기존 `폴더 구성` 탭을 `저장 설정` 탭으로 확장하고 `다운로드 시 영상 설명 자동 저장` 토글(기본 OFF)을 추가해 웹 UI·브라우저 확장·텔레그램 봇 다운로드 시 `yt-dlp` 표준 설명 메타데이터를 자동 저장하며 수동 편집한 메모는 보호합니다.
- **`i` 정보 버튼 강조**: 메모/설명이 있는 항목은 별도 아이콘 추가 없이 `i` 정보 버튼 색상만 시안(`cyan`)으로 은은하게 표시합니다.

### v1.1.12 (2026-11-21)

- **전체화면 레터박스 비율 수정**: 592p 등 저해상도 및 21:9·10:9 비표준 비율 영상에서 발생하던 상하좌우 4방향 레터박스 축소 버그를 수정하여 원본 비율을 유지하면서 화면을 꽉 채우도록 개선했습니다.
- **웹 플레이어 자막 재생**: 실시간 SRT→WebVTT 변환 스트리밍(`/api/file/{file_id}/subtitle`, `/api/public-board/files/{file_id}/subtitle`), 하단 `CC` 자막 트랙 선택 메뉴, `C` 단축키 토글 및 커스텀 자막 스타일(글자 크기·글꼴·글자 색상·배경 투명도·자막 위치)을 추가했습니다.
- **계정 설정 `자막 설정` 탭**: 웹 UI·확장 프로그램·텔레그램 봇에 공통 적용되는 영상+자막 자동 동시 다운로드(다중 언어 선택, SRT/VTT 형식, 자동 생성 자막 포함)와 플레이어 자막 표시 설정을 전용 탭으로 분리해 관리할 수 있습니다.
- **라이브러리 자막 정리 및 `CC` 뱃지**: 자막 실제 파일 크기 저장 및 썸네일 중복 제거, `모든 유형`에서 독립 자막 숨김(`자막` 탭 전용 카드 표시), 자막 보유 비디오 카드·리스트 `CC` 뱃지 표시를 적용했습니다.

### v1.1.11 (2026-11-21)

- **라이브러리·공개 게시판 멀티 뷰**: 그리드뷰, 리스트뷰(분류 헤더 클릭 정렬 지원), 폴더뷰(실제 NAS 경로 / 월별 / 사이트별 / 작성자별)를 추가하고 모든 뷰에서 기존 파일 기능을 동일하게 유지했습니다.
- **탐색 방식 전환**: 무한 스크롤과 페이지네이션(12/24/48/96개씩 표시)을 선택할 수 있으며 사용자 설정을 자동 저장합니다.
- **반복·랜덤 재생**: 미디어 플레이어에 전체 반복, 1개 반복, 랜덤(셔플) 재생을 추가하고 공개 게시판에서도 플레이리스트 연속 재생을 지원합니다.
- **커피 후원 링크**: 푸터 및 계정 설정 모달에 Buy Me a Coffee 후원 링크를 추가했습니다.

### v1.1.10 (2026-11-01)

- **다운로드 파일명 보존**: 브라우저 확장 프로그램 또는 외부 API에서 URL이나 비디오 ID가 파일명으로 전달되어도, 백엔드 유효성 검사를 통해 yt-dlp가 추출한 실제 동영상 제목을 최우선으로 보존하도록 수정했습니다.

### v1.1.9 (2026-09-21)

- **라이브러리 길이 복구**: 새 다운로드의 소수점 동영상 길이를 저장 전에 정수 초로 정리하고, 서버 시작 시 기존 소수점 길이 레코드를 자동 보정합니다.
- **라이브러리 로드 안정성**: 파일 하나의 잘못된 길이 값 때문에 해당 사용자의 라이브러리 전체를 불러오지 못하던 문제를 해결했습니다. 파일 재다운로드나 라이브러리 동기화는 필요하지 않습니다.

### v1.1.8-2 (2026-09-12)

- **관리자 백업 로그인**: 로컬 로그인을 끈 경우 내부 IP로 직접 HTTP 접속한 최고 관리자만 복구 로그인을 사용할 수 있습니다.
- **역방향 프록시 접근 제한**: 관리자 로그인 버튼을 숨기고 `/api/login`과 `/rest`의 계정·비밀번호 인증을 차단하며, SSO와 API 토큰 인증은 유지합니다.
- **로그인 화면 및 프록시 처리**: 내장 Nginx에서 외부 프록시 표시를 보존하고 설정 확인 전 비밀번호 폼을 표시하지 않습니다.

### v1.1.8-1 (2026-09-03)
- **공유 링크 Unicode 파일명**: 비회원 접근과 다운로드를 허용한 공유 링크에서 한글·Unicode·공백·특수문자가 포함된 파일명이 RFC 호환 `Content-Disposition`으로 정상 다운로드되도록 수정

### v1.1.8 (2026-08-30)
- **역할별 요청 제한**: `/rest`와 `/api/download`에 역할별 다운로드 요청 제한을 적용하고, 사용자별 제한이 설정된 경우 역할 기본값보다 우선 적용
- **서버 순차 실행**: 서버가 다운로드 요청을 순차적으로 처리하여 실행 순서와 자원 사용을 안정화
- **요청 제한 응답 헤더**: 요청 제한 HTTP 429 응답의 대기 시간을 클라이언트가 확인하고 재시도할 수 있도록 응답 헤더 제공
- **원본 서버 429 자동 재시도**: 원본 서버가 HTTP 429를 반환하면 30초 또는 60초 지연 후 서버가 자동으로 재시도
- **요청별 파일 격리 및 결과 보존**: 요청마다 작업 파일을 분리하고, 한 요청에서 생성된 여러 결과 파일을 모두 보존

### v1.1.7 (2026-01-05)
- **비디오 메타데이터 표시**: 라이브러리에서 비디오 메타데이터 확인 기능 추가
  - 해상도 배지 표시 (썸네일 우측 상단)
  - 상세 메타데이터 모달 (해상도, 코덱, 비트레이트, 프레임레이트)
  - 다운로드 시 자동 메타데이터 추출
  - 기존 파일 메타데이터 일괄 추출 (Super Admin)
  - 세로형 영상 해상도 표시 개선

### v1.1.6 (2024-12-04)
- **파일 이름 변경**: 라이브러리에서 파일 이름 변경 기능 추가
  - 보안 검증 (경로 탐색 공격 방지, 잘못된 문자 필터링)
  - 파일 확장자 자동 보존
  - 중복 파일명 감지
  - 실시간 입력 검증
  - 한국어/영어 완벽 지원
- **다운로드 폴더 구성**: 사용자별 폴더 구성 옵션 추가
  - 루트, 날짜별, 사이트별, 조합 모드 지원
  - 2단계 선택 UI
  - 텔레그램 봇 통합
- **버그 수정**: 썸네일 삭제 로직 개선 (모든 이미지 형식 지원)

### v1.1.5 (2025-11-24)
- 위키 문서 추가 (한글/영어)
- 문서 및 버전 정보 수정

### v1.1.4 (2025-11-20)
- 업데이트 알림 시스템
- 자동 버전 관리 시스템
- 타임스탬프 기반 업데이트 감지

### v1.1.3 (2025-11-19)
- 사용자 승인 시스템
- 관리자 승인 모드
- 비활성 사용자 처리 개선

### v1.1.2 (2025-11-18)
- 텔레그램 봇 통합
- 자동 화이트리스트 기능
- 봇 Chat ID 리셋 기능

### v1.1.1 (2025-11-18)
- 브라우저 확장 프로그램 지원 수정
- API 호환성 개선

### v1.1.0 (2025-11-17)
- SSO 인증 (Google, Microsoft, GitHub, Synology, Authentik, Generic OIDC)
- API 토큰 인증
- 표시 이름 기능 (30일 쿨다운)
- 로컬 로그인 활성화/비활성화 옵션
- SSO 설정 UI 개선
- 완전한 다국어 지원 (한국어, 영어)

### v1.0.0 (2025-11-15)
- 초기 릴리스
- 기본 다운로드 기능 (yt-dlp 기반)
- 사용자 인증 및 권한 관리
- 파일 라이브러리 (검색, 필터링, 페이지네이션)
- 파일 공유 및 공개 게시판
- WebSocket 실시간 진행 상황
- Docker 배포
- 다크 테마 UI

---

## FAQ

### Q: 어떤 사이트를 지원하나요?
A: yt-dlp가 지원하는 1000개 이상의 사이트를 지원합니다. YouTube, Vimeo, Twitch, Facebook, Instagram, Twitter/X, TikTok 등이 포함됩니다.

### Q: 다운로드 속도가 느려요.
A: 네트워크 속도, 서버 리소스, 동시 다운로드 수 등이 영향을 줍니다. 동시 다운로드 수를 줄이거나 서버 리소스를 확인해보세요.

### Q: SSO 로그인이 안돼요.
A: Client ID/Secret, Redirect URI 설정을 확인하세요. 자세한 내용은 [SSO 인증](#sso-인증) 섹션을 참조하세요.

### Q: 텔레그램 봇이 응답하지 않아요.
A: 봇 상태를 확인하고, `/start` 명령어를 전송해보세요. 자세한 내용은 [텔레그램 봇 통합](#텔레그램-봇-통합) 섹션을 참조하세요.

### Q: 파일을 삭제할 수 없어요.
A: 권한을 확인하세요. 본인이 다운로드한 파일만 삭제할 수 있습니다. 관리자는 모든 파일을 삭제할 수 있습니다.

### Q: 업데이트는 어떻게 하나요?
A: [업데이트 알림](#업데이트-알림) 섹션을 참조하세요. Docker Compose를 사용하면 간단히 업데이트할 수 있습니다.

### Q: 백업은 어떻게 하나요?
A: `data/` 폴더(데이터베이스)와 `downloads/` 폴더(파일)를 백업하세요. 자세한 내용은 [설정 및 구성](#설정-및-구성) 섹션을 참조하세요.

### Q: 상업적으로 사용할 수 있나요?
A: 이 프로젝트는 개인 사용을 위한 것입니다. 상업적 사용은 권장하지 않으며, 저작권법을 준수해야 합니다.

---

**마지막 업데이트:** 2026-12-06
**버전:** 1.2.0
**문서 버전:** 1.1
