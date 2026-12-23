# AIPATH 2.0

[aipath.kr](https://www.aipath.kr/)의 한국어 AI 지식·활용 사이트입니다. 공개 화면은 **AI NOW**, **AI TIPS**, **PROMPT LAB** 세 섹션으로 구성됩니다. 이 저장소는 공개 **읽기 사이트**의 배포 코드이며, 콘텐츠 작성·검토·승인·게시 도구는 포함하지 않습니다.

## 현재 구현

- Python/FastAPI와 Jinja 템플릿으로 홈, 섹션별 목록·상세, 편집·출처 정책, 개인정보처리방침(`/privacy`), 타임존 미팅 플래너(`/tools/timezone-meeting-planner/`), 로컬 PDF 병합·분할(`/tools/local-pdf-tools/`), 빈 화면과 오류 화면을 제공합니다. `app.py`가 Vercel 진입점입니다. `Google AdSense` 게시자 확인용 `ads.txt`(`/ads.txt`)와 헤드 스크립트를 포함합니다.
- 서버는 기존 `aipath-korea` Supabase 프로젝트의 `aipath2_public_content` 뷰만 읽습니다. `AIPATH2_SUPABASE_PUBLISHABLE_KEY`가 없으면 목록은 비어 있고, 설정된 DB 요청이 실패하면 503을 반환합니다.
- 공개 뷰에는 `published` 글의 `approved` revision만 투영됩니다. 원본 article·revision 테이블, 비공개 초안과 검토 기록은 공개 읽기 경로에 포함되지 않습니다.
- 목록은 섹션당 12건씩 페이지를 나누고, 상세 화면에는 출처 링크와 관련 글을 표시합니다. Markdown의 원시 HTML은 이스케이프하고 이미지는 비활성화합니다. 프롬프트 복사 기능은 사이트의 JavaScript로 제공합니다.
- `/demo/`와 `/pilot/`는 공개 배포에서 제공하지 않습니다. 이 저장소에는 모의 콘텐츠, 수집기, 추천 API, 관리자 화면, 게시 API, cron, 외부 AI API, DB secret/service-role 키가 없습니다.

## 로컬 실행

Python 3.12 이상에서 실행합니다.

```sh
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/uvicorn app:app --reload --host 127.0.0.1 --port 8000
```

`http://127.0.0.1:8000/`에서 확인할 수 있습니다. 환경 변수를 설정하지 않으면 실제 기사 목록은 비어 있습니다. 운영 DB의 공개 글을 읽으려면 서버 환경에 `AIPATH2_SUPABASE_PUBLISHABLE_KEY`를 설정해야 합니다. 키를 README, 코드, 커밋에 넣지 마세요. 프로젝트 URL은 `aipath/supabase_content.py`에 고정되어 있습니다.

## 콘텐츠와 게시 정책

이 저장소는 이미 게시된 글을 표시합니다. 콘텐츠의 조사·초안 작성에는 프로젝트 로컬 `ai-social-trends`, `ai-now`, `ai-tips`, `prompt-lab` Skills를 사용합니다. `ai-social-trends`는 후보 발굴용이며 네 번째 공개 섹션이 아닙니다. Skills 자체는 DB 변경이나 실제 게시를 수행하지 않습니다.

2026-10-28부터 적용된 **예약 작업 정책**은 매일 09:00 KST에 후보를 검토하고, 80점 이상이면서 필수 게이트를 통과한 적격 글을 수량 상한 없이 게시하도록 상시 승인합니다. 점수만으로 게시하지 않습니다. 사실·이용 조건·중복·원고 무결성을 확인하고, 게시 직전 재검사와 게시 후 공개 뷰·목록·상세 확인을 수행해야 합니다. 적격 후보가 없거나 조건이 불확실하면 해당 글은 건너뜁니다. 자동 게시 기록에는 정책 ID, revision과 본문 해시, 검증 근거, 게시 시각·URL을 남기며 사용자가 개별 원고를 검토했다고 표시하지 않습니다. 예약 작업 밖의 수동 게시는 원고별 사용자 승인을 따릅니다. 이 예약 실행과 DB 게시 절차는 **이 저장소의 런타임 기능이 아닙니다**.

2026-12-02 정책에 따라 검증된 공식 1차 출처의 **확인 가능한 사실**은 독자적인 AI NOW 기사로 보도할 수 있습니다. 공식 문서의 기능·조건을 확인한 독자적인 AI TIPS와 PROMPT LAB은 실제 실험 없이도 문서 기반 안내로 게시할 수 있습니다. 이 경우 각각 `AIPATH 직접 실행 미실시`, `비교 실험 미실시`를 밝히고 예시 출력을 가상으로 표시하며, 테스트 기록은 빈 배열과 `tests_checked_at=null`로 둡니다. 실제 수행 결과나 성능 개선 주장은 확인 가능한 수행·비교 기록이 있을 때만 사용합니다. 공식 자료의 사실 확인은 원문 문장·이미지·코드·프롬프트의 복제 허가가 아닙니다.

재검토 예정일은 운영 알림이며 지난 날짜만으로 공개 글을 자동 비공개 처리하지 않습니다. 명시적인 권한 철회·허가 종료 또는 중대한 오류가 확인되면 회수합니다. 공개 사이트에는 별도 방문자 분석 도구나 추적 스크립트를 넣지 않았으며, Google AdSense 광고 스크립트만 포함합니다.

## 코드 구성

| 경로 | 역할 |
| --- | --- |
| `app.py` | Vercel용 공개 앱 진입점과 읽기 설정 |
| `aipath/supabase_content.py` | 공개 Supabase 뷰 요청과 응답 필드 검증 |
| `aipath/web.py` | 라우팅, 공개 HTML, 보안 헤더와 오류 응답 |
| `aipath/templates/` | 홈·목록·상세·정책·개인정보처리방침 화면 |
| `tools/timezone-meeting-planner/` | 타임존 미팅 플래너 도구 페이지 (자체 HTML·스크립트) |
| `tools/local-pdf-tools/` | 로컬 PDF 병합·분할 도구 페이지 (자체 HTML·인라인 스크립트 + `vendor/pdf-lib.min.js`) |
| `static/` | 스타일, 프롬프트 복사 스크립트, 브랜드 자산 |
| `settings.json` | 이 배포의 게시·수집·외부 AI·분석 기능 비활성 설정 |

콘텐츠 스키마·마이그레이션, 비공개 초안·검토 자료와 로컬 Skills는 별도 작업 공간에서 관리하며 이 배포 저장소에 포함하지 않습니다.
