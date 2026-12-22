# STRUCTURE — cdemaison-sample (씨더메종 C DE MAISON)

배포 예정: https://cdemaison-sample.lgt3232.workers.dev/ · 방향 A 「Heart Sticker」 + 로고 세 조각

## 파일
| 파일 | 역할 | 배포 |
|---|---|---|
| index.html | 단일 페이지(빌드 결과 · 직접 고치지 말 것) | ✅ |
| cm-hero.webp | 히어로 1000×1250 | ✅ |
| cm-{lettering,photobrownie,flower,goblet,fruit,ribbon,shape,figure,bowl,goldbar,basque,roll,mirror,dessert}.webp | 케이크 14종 880×1100 | ✅ |
| cm-ssurround-v01.woff2 · cm-pretendard-v01.woff2 | 제목 카페24 써라운드 · 본문 Pretendard 400–700 서브셋 | ✅ |
| og-cm.jpg · favicon-cm.png | 공유 이미지 · 파비콘 | ✅ |
| wrangler.toml · .assetsignore | 설정 | 설정 |
| _old/_src_v01.html · build.py | 템플릿 + 케이크 16종 데이터 + 폰트 서브셋 | ❌ |
| _old/build_img.py · logo.json · build_og.py | 사진 자르기 · 로고 벡터(C / DE / MAISON) · og | ❌ |
| img/ | 사장님 원본 118장(손님 사진 · 이름 포함 → 레포에 올리지 말 것) · _원문.md | ❌ |

## 페이지
헤더 → 히어로(로고 세 조각이 모임) → #cakes(하트 4묶음 → 이름 4개 → 한 번에 하나 · 이전/다음 · 각 케이크 → 똑톡 주문서) → #story(C / DE / MAISON 강조) → #pickup(주문 3단계 · 픽업 시간 · 주의) → #visit → 푸터 → 휴대폰 하단 바

## 규칙
- 색: cream #F6EFDF · pink #F3879E(둘 다 로고 실측) · ink #4A2A31 · soft #75565C · line #F3C3CC. 핑크는 로고 · 하트 · 버튼에만, 글자는 ink.
- 그림자 · 그라데이션 · 하트 외 장식 금지. 모서리는 모두 직각(하트 제외).
- 고치기: `_old/` 수정 → `python3 _old/build.py` (글자가 바뀌면 폰트도 같이 다시 만들어짐).
