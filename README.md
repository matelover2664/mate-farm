# 메이트팜 쉬잔드림 · Antigravity 편집 안내

## 첫 실행

1. ZIP의 압축을 풀고 Antigravity에서 **Open Folder**를 선택해 `Matefarm` 폴더 전체를 엽니다.
2. Finder나 파일 탐색기에서 `index.html`을 더블 클릭합니다. 설치나 빌드, 별도 서버가 필요 없습니다.
3. Antigravity에서 `index.html`을 열고 ‘오미자 한 잔’을 검색해 제목을 바꾸세요. `<br>`은 줄바꿈입니다.
4. 저장한 뒤 브라우저를 새로고침합니다. Mac에서는 ⌘S로 저장하고 ⌘R로 새로고침합니다.

## 무엇을 어디서 수정할까요?

| 파일 | 역할 | 검색할 항목 |
| --- | --- | --- |
| index.html | 문구, 이미지 경로, 제품, 숫자, FAQ, 구매처 | hero__title, product-card, facts__list, question, purchase |
| css/variables.css | 세 가지 색상, 글자 크기, 여백 | --ivory, --sage, --forest, --hero-size, --section-space |
| css/base.css | 기본 글꼴, 본문 행간 | @font-face, body |
| css/components.css | 버튼, 배너 전환, 상품 카드, 상세 보기 | .button, .hero__switch, .product-card |
| css/layout.css | PC 섹션 순서에 맞춘 배치 | .hero, .collection, .story, .facts |
| css/responsive.css | 태블릿과 모바일 표시 방식 | @media |
| assets/images | 원본 WebP 사진과 사이트 아이콘 | sage, warm, omija, set, jelly, family, matefarm |
| assets/fonts | Pretendard Variable과 라이선스 | OFL.txt |

## 자주 하는 작업

- **상품 변경** — `index.html`의 03번 영역에서 사진의 `src`, 대체 설명인 `alt`, 상품명과 설명을 수정하세요. 사진은 assets/images 안에 저장하세요. 세로형은 contain, 가로형은 cover로 표시합니다. 사진이 잘리면 해당 상품의 CSS에서 object-fit을 contain으로 바꾸세요.
- **상품 추가** — `article` 한 묶음을 복제하고 중복되지 않는 id를 부여하세요. PC 4열, 태블릿 2열, 모바일은 손가락으로 넘기는 가로 목록입니다.
- **배너 교체** — 02번 영역의 이미지 두 장을 교체하세요. 현재 배너는 원본의 오른쪽을 보여줍니다. 교체 후 피사체의 위치를 바꾸려면 .hero__photo의 object-position을 조절하세요. warm.webp는 브랜드 이야기에도 사용됩니다.
- **크기 조정** — 예를 들어 모바일 메인 제목만 34px로 변경하려면 variables.css 맨 아래 모바일 영역에서 `--hero-size: 34px;`로 수정하세요.
- **공식몰 연결** — 사이트에서 구매 안내를 선택하면 하단의 `#buy`로 이동합니다. 실제 주소를 받으면 index.html의 ‘공식몰주소’를 URL로 교체하고 해당 링크를 감싼 주석 기호를 제거하세요. 상품마다 구매처가 다르면 각 product-card의 링크 주소를 개별 교체할 수 있습니다.
- **연락처** — 07번 footer의 address에 상세 주소와 전화·이메일을 추가하세요.

## 확인 사항

UI의 색은 Warm Ivory #FCFAF7, Sage Green #DCE5CC, Forest Green #173E2B입니다. 제품 사진과 로고는 원본 색을 유지합니다. 숫자는 전달받은 표기를 사용했습니다. 공개 전 이용자 집계 기준, 등록 특허, 판매 정보와 FAQ를 확인하세요.

HTML과 CSS로만 동작합니다. 배너는 수동으로 선택하며 제품 설명과 FAQ는 기본 펼침 기능을 사용합니다. 자체 결제와 주문 처리 기능은 없습니다.
