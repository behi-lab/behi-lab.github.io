# BEHI Lab 홈페이지 (behi.ai)

GitHub Pages가 바로 빌드하는 Jekyll 사이트입니다.
웹폰트, 자바스크립트, 외부 플러그인을 쓰지 않습니다.
기존 주소(/BEHIAN, /AWARDS 등)를 그대로 유지합니다.

## 1. GitHub에 올리기

1. GitHub에서 새 저장소를 Public으로 만듭니다. 예: `behi-lab/behi.ai`
2. 이 폴더 안의 파일과 폴더를 모두 저장소 첫 화면에 올립니다.
   웹에서는 **Add file > Upload files** 화면에 폴더 내용을 끌어다 놓으면 됩니다.
3. **Settings > Pages > Build and deployment**에서
   Source는 **Deploy from a branch**, Branch는 **main / (root)** 로 저장합니다.
4. 1~2분 뒤 `https://<계정>.github.io/<저장소>/` 에서 미리 봅니다.

## 2. behi.ai 연결하기

미리보기를 확인한 다음 진행합니다.

1. **Settings > Pages > Custom domain**에 `behi.ai`를 입력하고 저장합니다.
   GitHub가 저장소에 CNAME 파일을 자동으로 만듭니다.
2. 가비아 **My가비아 > DNS 관리**에서 behi.ai 레코드를 아래처럼 바꿉니다.

   | 호스트 | 타입 | 값 |
   |---|---|---|
   | @ | A | 185.199.108.153 |
   | @ | A | 185.199.109.153 |
   | @ | A | 185.199.110.153 |
   | @ | A | 185.199.111.153 |
   | www | CNAME | `<계정>.github.io` |

   기존 A 레코드(34.80.255.179)는 @와 www 모두 지웁니다.
3. 반영되면 **Settings > Pages**에서 **Enforce HTTPS**를 켭니다.
4. behi.ai에서 새 사이트가 뜨는 것을 확인한 다음 크리에이터링크를 해지합니다.

## 3. 내용 고치기

내용은 모두 `_data` 폴더의 yml 파일에 있습니다.
GitHub 웹에서 파일을 열고 연필 아이콘으로 고친 다음 Commit 하면 1~2분 뒤 반영됩니다.

| 페이지 | 파일 |
|---|---|
| BEHIAN (현재 구성원) | `_data/members.yml` |
| ALUMNI | `_data/alumni.yml` |
| COLLABORATOR | `_data/collaborators.yml` |
| JOURNAL AND CONFERENCE | `_data/publications.yml` (굵게 표시할 연구실 구성원 이름은 `_data/lab_authors.yml`) |
| AWARDS | `_data/awards.yml` (상장 이미지는 `assets/img/awards/`) |
| PATENT | `_data/patents.yml` |
| PROJECT | `_data/projects.yml` |
| NEWS | `_data/news.yml` |
| CONTACT | `_config.yml`의 `contact` 항목 |
| 메뉴 | `_data/navigation.yml` |

예시. 논문 추가 (`_data/publications.yml`, 해당 연도의 journal 목록 맨 위에):

```yaml
    - title: "Paper title"
      authors: "First Author✝, Jihoon Kweon*"
      venue: "Journal name"
      link: "https://doi.org/..."   # 없으면 이 줄을 지웁니다
```

link를 넣으면 논문 제목이 그 주소로 연결됩니다.
`_data/lab_authors.yml`에 있는 이름은 저자 줄에서 자동으로 굵게 표시됩니다.
새 구성원이 들어오면 논문에 쓰는 이름 표기 그대로 이 파일에 추가합니다.

새 연도는 파일 맨 위에 `- year: 2027` 블록을 하나 더 만듭니다.

PATENT, PROJECT, NEWS는 지금 비어 있어서 메뉴에 보이지 않습니다.
각 파일의 `[]` 줄을 지우고 항목을 하나 넣으면 메뉴에 자동으로 나타납니다.

yml 파일은 들여쓰기(스페이스 2칸)가 틀리면 빌드가 실패합니다.
실패하면 저장소의 **Actions** 탭에 빨간 표시가 뜨고, 기존 사이트는 그대로 유지됩니다.
