# 런북 (Runbook) — 배포·롤백 절차

대상 프로젝트: Supabase `samtam` · 프론트엔드 정적 배포
최종 갱신: 2026-08-01 (T-001)

> **원칙**: 프로덕션 DB에 직접 DDL/DML을 실행하지 않습니다 (§3.1-1).
> 모든 스키마 변경은 `supabase/migrations/` 파일 → 로컬 검증 → 사용자 승인 → 적용 순서를 따릅니다.

---

## 1. 사전 준비 (최초 1회)

### 1.1 필수 도구

| 도구 | 확인 명령 | 현재 상태 (2026-08-01) |
|---|---|---|
| Supabase CLI | `supabase --version` | ✅ 2.101.0 → 3.5.0 (2026-12-07 확인) |
| Docker Desktop | `docker info` | ✅ 29.6.2 |
| Node.js | `node --version` | ✅ |

### 1.2 Docker Desktop

`supabase start`(로컬 Postgres)와 `supabase db diff`/`db pull`은 Docker를 사용합니다.
Docker 없이는 로컬 검증이 불가능하며, §3.1-1이 금지하는 프로덕션 직접 적용 외에 대안이 없습니다.

```bash
brew install --cask docker      # 또는 https://www.docker.com/products/docker-desktop 에서 설치
open -a Docker                   # 최초 실행 후 권한 승인 필요
docker info                      # 정상 출력되면 준비 완료
```

### 1.3 프로젝트 링크

```bash
supabase link --project-ref <PROJECT_REF>   # ref는 Supabase 대시보드에서 확인. 저장소에 하드코딩 금지
supabase projects list                       # 링크 확인
```

링크 정보는 `supabase/.temp/linked-project.json`에 저장되며 `.gitignore` 대상입니다.

### 1.3.1 원격 DB 인증 — CLI 3.x 로그인 롤 방식 (2026-12-07 확인)

CLI 3.x 는 원격 명령(`migration list --remote` 등) 실행 시 DB 비밀번호를 쓰지 않음.
`supabase login` 의 액세스 토큰으로 임시 로그인 롤을 만들어 접속함 — 출력에 `Initialising login role...` 표시

| 항목 | 내용 |
|---|---|
| 필요한 것 | `supabase login` 토큰 (macOS 키체인 «Supabase CLI» · 계정 `supabase`) + `supabase link` |
| 불필요한 것 | DB 비밀번호 — `link` 때 입력해도 키체인에 저장 안 됨, `SUPABASE_DB_PASSWORD`·`~/.pgpass` 불필요 |
| DB 비밀번호 변경 영향 | 로컬 CLI 무영향. **GitHub 시크릿 `SUPABASE_DB_URL` 만 갱신 필요** (§7) |
| 토큰 만료·로그아웃 시 | `supabase login` 재실행 후 `supabase migration list --remote` 로 확인 |

- 확인 내역 : 2026-12-07 DB 비밀번호 재설정 직후 `supabase migration list --remote` 프롬프트 없이 성공, 로컬 = 원격 70건 일치
- 확인 내역 : 2026-12-07 `supabase db push --remote --dry-run` 도 로그인 롤로 접속, 비밀번호 입력 없이 `Remote database is up to date`
- **기본 대상이 로컬로 바뀜** — CLI 3.x 의 `db push` · `migration list` · `migration repair` · `db dump` · `db diff` 는 옵션 없으면 로컬 스택(127.0.0.1:54322)이 대상. 운영 DB 는 반드시 `--remote` 명시. 출력 첫 줄 `Target: project samtam (vndbzanhoumhhuneufni) · production` 확인 후 진행
  (CLI 2.x 의 «링크된 프로젝트가 기본» 동작과 반대. 옛 문서·이력의 옵션 없는 명령을 그대로 따라 하면 로컬로 감)
- `--linked` 는 v4 에서 제거 예정 (CLI 경고) → `--remote` 사용

### 1.4 환경변수

`.env.example`을 `.env`로 복사한 뒤 실제 값을 채웁니다. **`.env`는 커밋하지 않습니다.**

| 키 | 용도 | 노출 범위 |
|---|---|---|
| `VITE_SUPABASE_URL` | 프로젝트 URL | 클라이언트 (공개 가능) |
| `VITE_SUPABASE_PUBLISHABLE_KEY` | publishable(anon) 키 | 클라이언트 (공개 가능) |

> `SUPABASE_SERVICE_ROLE_KEY`는 **절대** `.env`나 클라이언트 코드에 넣지 않습니다.
> RLS를 전면 무력화합니다. Edge Function 환경변수(`supabase secrets set`)로만 사용합니다 (§3.1-2).

---

## 2. 스키마 변경 배포

### 2.1 마이그레이션 작성

```bash
supabase migration new <설명>          # supabase/migrations/YYYYMMDDHHMMSS_설명.sql 생성
```

작성 규칙:
- **멱등하게**: `IF NOT EXISTS`, `ON CONFLICT DO UPDATE`, `CREATE OR REPLACE` (§3.2-1)
- **금지**: `DROP TABLE`, `TRUNCATE`, `ALTER TABLE ... DROP COLUMN` (§3.1-4)
- **금지**: `inspections`·`replacements` 레코드 `DELETE` — 소프트 삭제(`deleted_at`)만 (§3.1-3)

### 2.2 로컬 검증

```bash
DB=postgresql://postgres:postgres@127.0.0.1:54322/postgres
supabase start                                    # 로컬 Postgres 기동 (Docker 필요)
supabase db dump --remote -f prod_schema.sql      # 프로덕션 스키마 기준선 (커밋 금지)
psql "$DB" -c 'drop schema public cascade; create schema public;' -f prod_schema.sql
psql "$DB" -f supabase/migrations/<새 파일>.sql   # 두 번 적용해 멱등성 확인
supabase test db                                  # pgTAP 테스트 (supabase/tests/)
supabase stop                                     # 종료
```

새 파일이 두 번째 적용에서 실패하면 멱등하지 않은 것이므로 **적용하지 않습니다.**

`supabase db reset`(빈 DB 에서 전체 재생)은 `20260827201000_backfill_tread_points.sql` 에서 멈춥니다.
프로덕션 원장(엑셀 초기 적재)이 있다는 전제로 없으면 예외를 내는 데이터 백필이라 빈 DB 에서는 통과할 수
없고, 그 앞 두 파일(`035500` setval · `134000` 선행 컬럼)은 2026-09-06 에 재생되도록 손봤습니다.

### 2.3 스키마 동일성 확인

로컬이 프로덕션을 그대로 재현하는지 확인합니다. 마이그레이션을 추가하기 전 기준선 확인용입니다.

```bash
psql "postgresql://postgres:postgres@127.0.0.1:54322/postgres" -At -f docs/schema-parity.sql
# 같은 SQL 을 Supabase SQL Editor 에서 실행해 6개 해시가 모두 같은지 대조
```

`supabase db diff --remote --schema public`도 사용할 수 있으나, 함수 본문의 주석 차이만으로도
`CREATE OR REPLACE FUNCTION`을 출력하므로 그 자체로는 불일치의 근거가 되지 않습니다.

### 2.4 프로덕션 적용

**사용자 승인 후에만 실행합니다.**

```bash
supabase migration list --remote             # 먼저 로컬/원격 이력 분기 여부 확인
supabase db push --remote --dry-run          # 적용될 마이그레이션 목록 확인 (필수 선행)
supabase db push --remote                    # 실제 적용
```

CLI 3.x 는 `--remote` 가 없으면 **로컬 스택**에 적용함 (§1.3.1). 출력 첫 줄 `Target: project samtam … · production` 확인 필수.

`--dry-run`이 의도한 파일만 나열하는지 반드시 확인하고 실행합니다.
`Remote migration versions not found in local`이 뜨면 원격에만 있는 버전이 있다는 뜻이며,
CLI가 안내하는 `migration repair --remote --status reverted <version>`으로 정합화합니다 (2026-08-01 U-1 사례).
`repair`는 `supabase_migrations.schema_migrations` 메타데이터만 바꾸므로 업무 데이터에 영향이 없습니다.
다만 되돌릴 버전의 SQL이 정말 로컬 파일과 중복인지 `statements`를 먼저 대조해야 합니다.

### 2.5 롤백

Supabase CLI에는 자동 다운 마이그레이션이 없습니다. 롤백은 **역방향 마이그레이션을 새로 작성**해 적용합니다.

```bash
supabase migration new revert_<원본설명>
# 원본의 역연산을 작성 — 단, DROP COLUMN/DROP TABLE은 §3.1-4에 따라 금지.
# 컬럼 추가의 롤백은 "사용 중단 + 주석 표기"로 처리하고 컬럼 자체는 남깁니다.
```

데이터 손상 시에는 Supabase Pro의 일 백업(PITR)에서 복구하고, 복구 사실을 `docs/decisions.md`에 기록합니다.

---

## 3. Edge Function 배포

```bash
supabase functions deploy <함수명>
supabase secrets set KEY=VALUE                    # 자격증명은 여기에만
supabase functions logs <함수명>                   # 배포 후 확인
```

현재 함수: `admin-users` (`supabase/functions/admin-users/`)

---

## 4. 프론트엔드 배포

```bash
npm run typecheck
npm run lint
npm run build                          # dist/ 생성
npm run deploy                         # GitHub Pages (VITE_BASE=/samtan/)
```

> `public/_headers`(캐시·보안 헤더)와 `public/_redirects`(SPA 폴백)는 **Cloudflare Pages 에서만** 읽힙니다.
> GitHub Pages 는 두 파일을 무시하고 `dist/404.html` 복사본으로 폴백합니다.

배포 대상: `https://hungaseo-arch.github.io/samtan`

> 작업지시서 §2.1은 호스팅을 **Cloudflare Pages**로 규정하나, 현재는 GitHub Pages(`gh-pages`)로 배포 중입니다.
> 이전 여부와 시점은 미결 사항입니다.

### 4.1 롤백

```bash
git revert <commit>                    # 소스 되돌리기
npm run deploy                         # 재배포
```

---

## 5. 배포 전 체크리스트

- [ ] `.env` / 서비스 롤 키가 커밋에 포함되지 않았는가 (`git diff --staged`로 확인)
- [ ] 마이그레이션이 프로덕션 덤프 위에서 두 번 적용되는가 (멱등, §2.2)
- [ ] `supabase test db` 전체 통과하는가
- [ ] `npm run typecheck` · `npm run lint` · `npm run build` 통과하는가
- [ ] 해당 Task의 완료 조건(DoD)이 항목별로 충족되었는가 (§3.2-2)
- [ ] `docs/schema.md`가 스키마 변경을 반영해 갱신되었는가
- [ ] 브랜치가 `main`이 아닌가 (§3.2-4)

---

## 6. 장애 대응

| 증상 | 확인 | 조치 |
|---|---|---|
| 로그인 후 쓰기가 안 됨 | `auth.users.app_metadata.role` 값 | 역할 미지정 계정은 `viewer`로 취급됨 (`0010`). 대시보드에서 역할 부여 후 **재로그인** 필요 |
| 마이그레이션 push 실패 | `supabase migration list --remote` | 원격에만 있는 마이그레이션은 `supabase migration repair`로 이력 정합화 |
| CLI 원격 명령 인증 실패 (`Initialising login role` 이후 오류) | `supabase projects list` | 로그인 토큰 만료 → `supabase login` 재실행. DB 비밀번호와 무관 (§1.3.1) |
| `supabase start` 실패 | `docker info` | Docker Desktop 기동 확인 |
| 데이터 이상치 발견 | `docs/audit-report.md` | 임의 수정 금지. 사용자 확인 후 정정 마이그레이션 작성 (T-101) |
| Supabase 프로젝트 일시정지(무료 플랜 7일 비활성) | 대시보드 프로젝트 상태 · Actions `supabase-keepalive` 실행 이력 | 대시보드에서 **Resume project** (정지 후 90일 이내). 이후 keep-alive 실패 원인 확인 (§7) |
| keep-alive 워크플로 비활성화 메일 수신 | GitHub Actions 탭 | 공개 저장소 60일 무커밋 시 자동 비활성 → `supabase-keepalive` 선택 후 **Enable workflow** |

## 7. 무료 플랜 일시정지 방지 (keep-alive)

Supabase 무료 플랜은 7일간 사용자 DB 쿼리가 부족하면 프로젝트를 일시정지함. 현장 점검이 없는 주에도
활동이 남도록 `.github/workflows/supabase-keepalive.yml` 이 하루 2회(WITA 09:17 · 21:17) 읽기 전용 조회 실행

- 방식 : `psql` 로 Session pooler 접속 → `begin read only` 안에서 `vehicles` · `inspections` count. 쓰기 없음
- anon 키 REST 핑 미사용 — anon 은 public 권한 0 (t108) 이라 활동 인정 보장 없음. anon grant 추가 금지
- service_role 키 미사용

### 7.1 최초 설정 (1회)

1. Supabase 대시보드 → **Connect** → **Session pooler** 접속 문자열 복사 (IPv4. Direct connection 은 GitHub 러너에서 접속 불가)
   `postgresql://postgres.<ref>:<password>@aws-<n>-<region>.pooler.supabase.com:5432/postgres` (samtam : `aws-1-ap-southeast-1`)
   비밀번호의 `@ : / # ? %` 는 퍼센트 인코딩 필요 (`@`→`%40`). 영문·숫자만 쓰면 불필요
2. GitHub 저장소 → Settings → Secrets and variables → Actions → **New repository secret**
   이름 `SUPABASE_DB_URL`, 값 = 1의 문자열 (비밀번호 포함)
   ```bash
   gh secret set SUPABASE_DB_URL   # 프롬프트에 붙여넣기 — 셸 이력에 남지 않음
   ```
3. Actions → `supabase-keepalive` → **Run workflow** 로 수동 1회 실행, 로그에 `keepalive ok` 확인

### 7.2 운영

- 실패 시 GitHub 가 워크플로 마지막 수정자에게 메일 발송. DB 비밀번호 변경 시 시크릿도 함께 갱신 필요 (로컬 CLI 는 §1.3.1 대로 무영향)
- 비밀번호 재설정 직후 1~2분은 pooler 반영 지연으로 인증 실패 가능 — 워크플로 3회 재시도로 흡수 (2026-12-07 2회차 성공)
- 공개 저장소는 60일 무커밋 시 예약 워크플로 자동 비활성 → 메일 수신 시 §6 표대로 재활성
- 근본 해결은 Pro 플랜 (일시정지 대상 아님)
